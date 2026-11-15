# ZIGNOS システム設計(toolchain・init・カーネル方針)

ステータス: 方針メモ。M2/M3 の着手時に決定事項を確定させる。

## ツールチェーン方針

- LFS 13.1(2026-09 安定版)の手順を参照し、cross → temp chroot → native の 3 段階をレシピ化する
- バージョンはビルド時に LFS 13.1 の本の該当バージョンにピン留めする(書籍がバージョン整合の真の情報源)
- libc は **glibc** から開始(実用ディストリ目標・LFS 手順の流用が最も容易)。musl 系への移行は将来の検討事項

## init システム(決定: OpenRC 本命 / busybox init は M3 の起動検証用)

**2026-11-15 決定**(ユーザー方針: systemd は使わない — 重厚であるため):

- **本命: OpenRC**(M4 で導入)。依存順のサービス管理が実用的で、Gentoo 系の資産と素地が合い、将来の s6 併用(監督機能)も視野に取れる
- **M3: busybox init** で起動検証(busybox は既にインストール済みで追加レシピ不要。inittab + rc スクリプトは zignos-build/bootfiles/ 置き、M4 で initscripts レシピ化)
- **デバイス管理: mdev(busybox)から開始**。実用化段階で eudev(udev の systemd 非依存フォーク)と比較して決める
- LFS 13.x の systemd 専用手順には従わない(手順は ch5/ch6/ch7 の一時システム構築までを利用し、最終システム側は自前方針)

## ディレクトリ方針

- v0 は FHS 準拠ベースで開始(`/bin` `/usr` `/etc` …)。bootstrap で LFS 手順をなぞりやすい
- `/usr` merge(kiss 式の単一 `/usr`)への収束は、bootstrap が安定してから再検討する

## カーネル方針(M3)

- vanilla kernel(kernel.org)。LFS の本のバージョンに合わせる
- 最小設定から開始(QEMU で起動するターゲット用の config をリポジトリ管理する)
- initramfs の要否は M3 で判断(busybox init + ルート直マウントなら不要な見込み)

## リリース・チャネル(スケッチ)

- ソースベースなので「スナップショット」型リリースを想定: レシピツリーのタグ = ビルド可能な世界の状態
- バイナリキャッシュ(buildpkg 相当)導入後に連続性のあるチャネルを検討

## セキュリティ・品質(継続事項)

- ソースの sha256 検証は全パッケージ必須(レシピの checksums が空のまま正式ビルドは禁止)
- シェルスクリプトは shellcheck クリーンを維持
- bootstrap の再現性: `bootstrap.sh` は冪等に失敗を見せる(キャッシュ・中間成果物の隠蔽をしない)
