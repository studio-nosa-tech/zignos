# ZIGNOS

> Beyond the Limits.

独自系 Linux ディストリビューション。ゼロからビルドし、ソースベースのパッケージ管理を持つ実用ディストリを目指します。

## 目標

- **ゼロから**: LFS 方式の cross → temp chroot → native bootstrap を最初からレシピ化して自動化する
- **ソースベース**: 全パッケージをソースからビルド。Gentoo Portage / Exherbo Paludis 相当の本格的なパッケージシステム(zpkg)を独自に持つ
- **ローリングリリース**: 固定版は作らない。レシピツリーの HEAD が常に現在のリリースで、`zpkg upgrade` と `build-system.sh`(base.list)で追従する(設計: [design-bootstrap.md](docs/design-bootstrap.md))
- **実用**: まず QEMU で起動するシステムを作り、その後 installer と実用パッケージを整備する

## リポジトリ構成(studio-nosa-tech org 配下・すべて Private)

| リポジトリ | 内容 |
|---|---|
| [zignos](https://github.com/studio-nosa-tech/zignos) | プロジェクトトップ(このリポジトリ): ロードマップ・設計ドキュメント |
| [zpkg](https://github.com/studio-nosa-tech/zpkg) | パッケージマネージャ本体(Go) |
| [zignos-recipes](https://github.com/studio-nosa-tech/zignos-recipes) | レシピツリー(`core/`、`main/`) |
| [zignos-build](https://github.com/studio-nosa-tech/zignos-build) | bootstrap・イメージ作成・QEMU 起動テストのスクリプト群 |

## ドキュメント

- [roadmap.md](docs/roadmap.md) — マイルストーン(M0–M4)と完了条件
- [design-pkg.md](docs/design-pkg.md) — zpkg(パッケージマネージャ)設計
- [design-system.md](docs/design-system.md) — システム設計(toolchain・init・カーネル方針)
- [design-bootstrap.md](docs/design-bootstrap.md) — ブートストラップ設計(seed 方式・ローリングリリース)
- [env.md](docs/env.md) — 開発環境構築ガイド(Linux VM)

## ステータス(詳細は [roadmap.md](docs/roadmap.md))

- **M0–M4b**: bootstrap 自動化・zpkg 自家ホスト・QEMU 起動・OpenRC・GRUB イメージ・installer 自己インストール — 完走
- **M5–M8**: dhcpcd + SSH(ホストからログイン実証)・doas デフォルト + sudo は main・常用ツール(vim/git/curl/iproute2 等)・seed 方式 — 完走
- **M9–M12**: zpkg の進化(DB schema 2・world/upgrade・USE フラグ・package.use/IUSE・フック・トランザクション/ロールバック) — 完走
- **次**: LFS 依存の完全脱却(stage2 の base.list 化・linux-headers レシピ化)・slots 共存・binpkg 配布
