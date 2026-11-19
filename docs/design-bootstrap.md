# ZIGNOS のブートストラップ設計(seed 方式・ローリングリリース)

ZIGNOS は当初 LFS 13.1-systemd の手順をなぞる cross bootstrap で生まれた。しかし
ディストリビューションとして自立するには「LFS の本を読んで構築する」以外の入口が
要る。ここでは **seed(種)** を中心にした二層構造を定義する。

## リリースモデル: ローリングリリース

ZIGNOS は**ローリングリリース**を狙う。固定版(numbered release)は作らない。

- **レシピツリー(zignos-recipes)の各チャンネルの HEAD が「現在のリリース」**。
  パッケージの version 更新と recipe revision(`-rN`)の増加がそのままリリースになる
- **チャンネル**: `stable`(既定・stage3/イメージ同梱)/ `testing`(次期 stable の
  検証)/ `unstable`(開発中)。`/etc/zpkg/make.conf` の `CHANNEL=` で選ぶ。
  変更は unstable → testing → stable の順に昇格させる。詳細は
  [channels.md](channels.md)
- revision は binpkg のキャッシュキーに含まれるので、同じ版数の再ビルド(パッチ
  当て・フラグ変更)も配信できる
- **更新経路は2つ**:
  - インストール済みシステム: `zpkg upgrade`(world が対象)。変更一覧・依存差分・
    破壊的変更の警告を表示し、全ビルド成功後にインストールする。ダウングレードは
    `--allow-downgrade` と確認、孤立依存は `--prune`、完了後に整合性チェック
  - ビルドホスト・seed・レスキュー: `build-system.sh <root>` — **base.list** を
    全量適用する。`CHANNEL` でチャンネルを選ぶ。zpkg は導入済みをスキップするので
    冪等で、何度でも走らせてよい
- **運用ルール: レシピの内容(パッチ・configure フラグ・同梱ファイル)を変えたら
  revision(`-rN`)を上げる。** binpkg のキャッシュキーに revision が含まれるので
  古いビルドが再利用されず、`upgrade` が確実に新しい内容を配信する
  (実証: M16 の man-pages crypt 競合修正)。同じ version+revision のまま
  チャンネル間で内容だけ変えるとキャッシュが衝突するため、これも禁止
- **スナップショット**: レシピツリーの git タグが「その時点のリリース状態」。
  seed tarball(`make-seed.sh`)はスナップショットのバイナリ配布形態
- `base.list`(zignos-build)が「ベースシステムとは何か」の唯一の定義。
  stage2 の bootstrap も seed の更新も、最終的には同じリストから動く

## 二層構造

| 層 | 対象 | 内容 |
|---|---|---|
| **cross bootstrap**(メンテナ専用) | 最初の1台を作る人 | `bootstrap.sh` の stage0/1/2。LFS 13.1 を参考にした cross ツールチェーン → chroot → zpkg による最終システム構築。**seed を作るためだけに存在する** |
| **stage3**(利用者・開発者) | 2台目以降の実機 | `make-stage3.sh` が **base.list の依存クロージャ − linux/grub**(54 パッケージ)を tar.xz で作る。ディスクへ展開して chroot し、`zpkg install linux grub` で完成させる(Gentoo/Exherbo 流。[stage3.md](stage3.md)) |
| **seed 方式**(開発者) | 既存システムの複製 | `make-seed.sh` が現在のシステムから tar.gz を作り、展開して `zignos-enter.sh` で入る。以降のパッケージは zpkg が管理する |

利用者も開発者も LFS の手順を知る必要はない。**stage3 が Gentoo の stage3 に相当する
配布形態**で、seed はカーネルや設定込みの「フルシステムのスナップショット」として
開発・複製用に残している。

## seed の作り方・使い方

```sh
# 既存 ZIGNOS(または $ZIGNOS_ROOT ツリー)から種を作る
./make-seed.sh                     # -> zignos-seed-YYYYMMDD-x86_64.tar.gz

# 展開して入る(ディレクトリでも、マウントしたディスクでもよい)
mkdir -p /target && tar -xzf zignos-seed-*.tar.gz -C /target
./zignos-enter.sh /target          # /dev,/proc,/sys,/run を mount して chroot

# ベースを最新へ(ローリングの「アップデート」はこれ)
./build-system.sh /target

# 中では普通に zpkg
zpkg search vim
zpkg install vim
```

`make-seed.sh` は mount point のディレクトリだけを残し、`/sources`・
`/var/cache/zpkg`・`/tmp` などの内容を落とす。`zignos-enter.sh` は終了時に
vfs マウントを片付ける(**`exec chroot` しない** — トラップを残すため)。

注意: seed の展開先は tmpfs ではなく実ディスクにする(`/var/tmp` など)。
seed は 3〜5GB あり、`/tmp` が tmpfs だとメモリを食い尽くして展開が壊れる。

## バージョン方針(LFS からの独立)

- **レシピが唯一の真実**。パッケージの版・configure フラグ・パッチは ZIGNOS が決める。
  LFS の版数は cross bootstrap の初期ツールチェーンを作る時の参考にすぎない。
- systemd を使わない、PAM を使わない、mdev を使う、といった差分は既にレシピ側に
  閉じている。LFS の手順書をアップストリームとして追う必要はない。
- ツールチェーンの版(gcc/glibc/binutils)だけは seed の互換性に効くため、
  `zignos-release` と seed 名に記録する(将来 `zignos-seed-<date>-<arch>` に加えて
  `etc/zignos-toolchain` を同梱する)。

## base.list と build-system.sh

`zignos-build/base.list` はベースシステムのパッケージ一覧(カテゴリはコメントで
整理)。`build-system.sh <root>` はこのリストをルートへ適用する:

- レシピツリーはルート内の `/sources/zignos-recipes`(bootstrap 構成)を優先し、
  無ければ同梱の `/usr/share/zignos/recipes` を使う
- `zpkg install` は導入済みをスキップするので**冪等**。`-p` で事前確認もできる
- 実行中システムに対しては `build-system.sh /` で直接 zpkg を呼ぶ(chroot 二重化を
  避ける)。`zignos-enter.sh` の stale-mount ガードが危険な二重マウントを防ぐ
- レシピツリー更新後のローリング追従は、システムでは `zpkg upgrade`、
  ビルドホストと seed では `build-system.sh` — 役割はこの2本に整理
- 2026-11-18(M28)以降、base.list は **Gentoo @system 相当のトップレベルだけ**(32 個)。
  依存と makedepends は zpkg が自動で解決するため、実際のベースは閉包(**59 個**)に
  なる。stage3 の allowed セットも `zpkg depends` の閉包から計算する

## 残っている作業

- [x] `base.list` の一本化(2026-11-17: `zignos-build/base.list` + `build-system.sh`。
      bootstrap ツリーへの適用を確認 — 全パッケージ skip で一致を検証)
- [x] stage2 の最終システム構築を base.list 経由に寄せる(2026-11-17: stage2 フェーズ1 =
      bootstrap core(zpkg 自家ホストまで)+ フェーズ2 = base.list 全量適用。stage1 が
      zpkg 外に入れていた perl/python3/gettext/texinfo/mpdecimal/ninja は同版数のレシピで
      採用(adopt)し、`zpkg owner` で追跡可能に。base.list は 73 パッケージに拡充)
- [ ] seed からの world rebuild 手順(zpkg world は導入済み。`build-system.sh` との
      役割分担を明確化する)
- [x] cross bootstrap の完全独立化 — **/usr 配下は 2026-11-17 に完全 zpkg 管理**(linux-headers
      レシピ化で kernel headers も採用)。残る LFS 依存は stage0/1 の cross toolchain
      「構築手順」のみで、これは seed を作るメンテナ専用経路として温存する
- [x] `meson` のレシピ化(M17 で完了。openrc/kmod はシステムの meson + ninja でビルドする)
- [ ] seed の配布(現状は Private リポジトリ。公開時にどこへ置くか)
