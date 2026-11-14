# ZIGNOS

> Beyond the Limits.

独自系 Linux ディストリビューション。ゼロからビルドし、ソースベースのパッケージ管理を持つ実用ディストリを目指します。

## 目標

- **ゼロから**: LFS 方式の cross → temp chroot → native bootstrap を最初からレシピ化して自動化する
- **ソースベース**: 全パッケージをソースからビルド。将来的に Gentoo Portage / Exherbo Paludis 相当の本格的なパッケージシステムへ進化させる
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
- [env.md](docs/env.md) — 開発環境構築ガイド(Linux VM)

## ステータス

- **M0**: リポジトリ骨格 — 進行中
