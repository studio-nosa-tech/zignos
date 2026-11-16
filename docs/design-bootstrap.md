# ZIGNOS のブートストラップ設計(seed 方式)

ZIGNOS は当初 LFS 13.1-systemd の手順をなぞる cross bootstrap で生まれた。しかし
ディストリビューションとして自立するには「LFS の本を読んで構築する」以外の入口が
要る。ここでは **seed(種)** を中心にした二層構造を定義する。

## 二層構造

| 層 | 対象 | 内容 |
|---|---|---|
| **cross bootstrap**(メンテナ専用) | 最初の1台を作る人 | `bootstrap.sh` の stage0/1/2。LFS 13.1 を参考にした cross ツールチェーン → chroot → zpkg による最終システム構築。**seed を作るためだけに存在する** |
| **seed 方式**(利用者・開発者) | 2台目以降 | `make-seed.sh` が現在のシステムから tar.gz を作り、展開して `zignos-enter.sh` で入る。以降のパッケージは zpkg が管理する |

利用者も開発者も LFS の手順を知る必要はない。seed は「ZIGNOS の stage3」に相当する。

## seed の作り方・使い方

```sh
# 既存 ZIGNOS(または $LFS ツリー)から種を作る
./make-seed.sh                     # -> zignos-seed-YYYYMMDD-x86_64.tar.gz

# 展開して入る(ディレクトリでも、マウントしたディスクでもよい)
mkdir -p /target && tar -xzf zignos-seed-*.tar.gz -C /target
./zignos-enter.sh /target          # /dev,/proc,/sys,/run を mount して chroot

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

## 残っている作業

- [ ] `base.list` の一本化 — 現在「ベースシステム」は `stage2.sh` のリストと
      手動インストール(openrc/shadow/openssh/…/doas)に分散している。1ファイルに
      まとめ、cross bootstrap も seed 更新も同じリストを使う
- [ ] seed からの world rebuild 手順(zpkg に world の概念を入れる)
- [ ] cross bootstrap の完全独立化 — LFS 手順をなぞらない自前の最小ツールチェーン
      (musl/glibc の選択を含む)。それまではメンテナ用経路として温存する
- [ ] seed の配布(現状は Private リポジトリ。公開時にどこへ置くか)
