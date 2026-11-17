# 開発環境構築ガイド(Linux VM)

Windows ホスト(D:\ZIGNOS)でリポジトリを管理し、**ビルドとテストは Linux VM 内**で行う。

## VM スペック目安

| 項目 | 推奨 |
|---|---|
| CPU | 4 コア以上 |
| RAM | 16 GB(8 GB でも M1 は可) |
| ディスク | 100 GB 以上(toolchain ビルドは一時的に数十 GB 必要) |
| 仮想化 | QEMU/KVM(Hyper-V)または VirtualBox |

## ビルドホストディストロ

Debian stable または Fedora の最新安定版を推奨。必要なパッケージ:

```bash
# Debian 系
sudo apt install build-essential gawk texinfo bison flex perl python3 \
  curl wget file tar gzip xz-utils bzip2 patch git shellcheck \
  qemu-system-x86 qemu-utils

# Fedora 系
sudo dnf install gcc gcc-c++ make gawk texinfo bison flex perl python3 \
  curl wget file tar gzip xz bzip2 patch git shellcheck \
  qemu-system-x86 qemu-img
```

## Go のインストール(zpkg 開発に必要)

```bash
# 例: 1.22 系(バージョンは go.mod に合わせる)
curl -LO https://go.dev/dl/go1.22.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin   # ~/.bashrc にも追記
```

## リポジトリの取得

Private リポジトリなので、VM 内でも `gh auth login` しておくと楽:

```bash
mkdir -p ~/zignos && cd ~/zignos
git clone git@github.com:studio-nosa-tech/zignos.git
git clone git@github.com:studio-nosa-tech/zpkg.git
git clone git@github.com:studio-nosa-tech/zignos-recipes.git
git clone git@github.com:studio-nosa-tech/zignos-build.git
```

## Windows ↔ VM のワークフロー

- 基本は **git で同期**(Windows 側で push → VM 側で pull)
- Windows 側で書いたスクリプトは **LF 固定**(`.gitattributes` 済み)。手動配置する場合は改行注意
- VM 側の実行結果やスクラップはコミットせず、必要な情報だけ docs に反映する

## 品質チェック(zpkg 開発ループ)

```bash
cd ~/zignos/zpkg
go build ./... && go vet ./... && go test ./...

# テストレシピでの動作確認
go build -o zpkg ./cmd/zpkg
ZPKG_ROOT=/tmp/zpkg-test ZPKG_REPOS=$PWD/testdata/repos/core ./zpkg install hello2
/tmp/zpkg-test/bin/hello2
```

## QEMU 起動テスト(M3 以降)

`zignos-build/qemu-test.sh` に骨格を用意する。基本形:

```bash
qemu-system-x86_64 -m 2G -smp 2 \
  -drive file=rootfs.img,format=raw \
  -nographic
```

## ビルド VM 運用メモ(実走行で学んだこと、2026-11-17)

build VM(suiren-zpkg)で自動化を回すときの実運用上の注意:

- **ビルドルートは `/mnt`**(変数 `ZIGNOS_ROOT`)。旧 `$LFS` / `/mnt/lfs` は廃止した。
  VM では 40GB の loop イメージ `/var/zignos.img` を `/mnt` にマウントしている
  (再起動後は `sudo mount -o loop /var/zignos.img /mnt`)
- **`/tmp` は tmpfs**。イメージ(12G)や seed(3〜5GB)は必ず `/var/tmp` 等の実
  ディスクへ。tmpfs が満杯になると展開が静かに壊れる(0 バイトのバイナリが出来る)
- **`git pull` はリポジトリ所有者(suiren)で実行**する。root で pull すると
  dubious ownership で失敗し、`set -e` 無しのスクリプトは古いレシピのまま
  ビルドを続けてしまう(M5 で実害あり)
- **sudo は `sudo -S -p ""` に stdin パイプ**。自動化は
  `sudo -S -p '' sh -c 'nohup ... & echo STARTED'` の形
- **root が書いたログファイルは root 専用になる**(`fs.protected_regular`)。
  root 実行ジョブのログを再利用する前に `rm` するか、root 専用パスを使う
- **QEMU の残留プロセスは `pkill -9 -f '[q]emu-system'`**(ブラケット記法。素の
  パターンは自分自身にマッチして自殺する)
- **TCG は時々 `IO-APIC + timer doesn't work!` パニック**を出す。同一イメージの
  再起動では再現しない — 起動テストは再試行前提
- **build VM に `/dev/kvm` は無い**(ネステッド仮想化が公開されていない)。KVM 高速化は
  実機持ち込みの課題
- **VM の時計がずれる**(サスペンド復帰後など)→ タイムスタンプが未来の警告が
  tar に出る。chrony 等の NTP で解消(レシピ追加候補)
- **ヘルパースクリプトで chroot する場合 `exec chroot` は禁止**。EXIT トラップが
  走らず /dev・/proc・/sys のマウントが残り、後続の `rm -rf` がホスト側の
  /dev を壊す(M16 で実害あり)。`zignos-enter.sh` は残存マウントを検出して
  アンマウント/中断するガードを持つ
- **監視 watcher は常に 1 本まで**。修正のたびに増やすと古いのが残る
- **chroot 内でカーネルをビルドするときは `/proc` をマウントしておく**。objtool が
  `/proc` を参照するため、無いと `read_stack_limit: fopen failed` で
  `fs/...` のビルドが落ちる(`mount -t proc proc /mnt/proc`、
  `/dev` と `/sys` も同様に)
- **make-image は `$ZIGNOS_ROOT/dev` をアンマウントしない**(M24 で修正)。`$ZIGNOS_ROOT/dev` が
  ホスト `/dev` の bind のとき `$ZIGNOS_ROOT/dev/pts` を外すとホストの devpts まで外れ、
  build VM の sshd が壊れる。tar の exclude で十分

## クイックスタート(VM 上でシステムを更新する)

```bash
# レシピツリーを最新に
cd ~/zignos/zignos-recipes && git pull

# bootstrap ツリー($ZIGNOS_ROOT)を base.list の最新へ(冪等)
sudo ./build-system.sh /mnt

# イメージを作り直して起動テスト
sudo ./make-image.sh && ./qemu-test.sh check
```

seed 方式(LFS 手順なし)の入口は [design-bootstrap.md](design-bootstrap.md)。
