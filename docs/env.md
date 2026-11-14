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
