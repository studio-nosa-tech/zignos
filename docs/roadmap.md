# ZIGNOS ロードマップ

マイルストーンごとに完了条件を明記する。進捗はこのファイルのチェックボックスで管理する。

| # | マイルストーン | 状態 | 目安 |
|---|---|---|---|
| M0 | リポジトリ骨格 + 設計ドキュメント | 完了 | - |
| M1 | zpkg v0 完成 | 完了(2026-11-15) | 2–3 週 |
| M2 | ベースシステム全レシピ化 + 自動 bootstrap | 未着手 | 2–3 週 |
| M3 | 起動イメージ(kernel + init + rootfs) | 未着手 | 1 週 |
| M4 | 実用化(installer・パッケージ拡充・公開) | 未着手 | 継続 |

## M0: リポジトリ骨格(完了条件)

- [x] `studio-nosa-tech` 配下に 4 リポジトリを作成済み(`zignos` / `zpkg` / `zignos-recipes` / `zignos-build`)
- [x] 各リポジトリに骨格ファイルと設計ドキュメントを初回コミット済み
- [x] zpkg が Go モジュールとして `go build` できる

## M1: zpkg v0(完了条件)

v0 のコマンド: `zpkg build|install|remove|list|search|depends`

- [x] 依存のトポロジカルソート(循環検出含む)
- [x] ソース取得(キャッシュ付き)+ sha256 チェックサム検証(実ダウンロード + 改変検知も確認)
- [x] destroot へのビルド(`build` スクリプト実行契約の実装)
- [x] マニフェスト記録 + 競合検出 + install / remove(競合は hello-conflict フィクスチャで実証)
- [x] テストレシピ(hello / hello2 / dl-test)の install → remove が通る(2026-11-15、Windows Git Bash e2e。VM では同手順 — zpkg/README.md のクイックスタート)
- [x] `go vet` / `shellcheck`(全 15 スクリプト)クリーン

## M2: ベースシステム全レシピ化(完了条件)

LFS 13.1 の手順をレシピ化し、自動 bootstrap を完成させる。

- [ ] cross toolchain 段階(binutils pass1 / gcc pass1 / glibc)をレシピ化
- [ ] temp chroot で native 再構築(binutils pass2 / gcc pass2 / glibc 再構築)
- [ ] chroot 内で Go をソースビルド → zpkg を自家ホスト
- [ ] ベースシステム(busybox, coreutils, tar, gzip, e2fsprogs, …)を zpkg で組み立てる
- [ ] bootstrap 全体が `zignos-build/bootstrap.sh` 一発で通る

## M3: 起動イメージ(完了条件)

- [ ] Linux kernel レシピ + 最小設定
- [ ] init システム決定(busybox init / OpenRC / systemd — `design-system.md` の論点で決める)
- [ ] rootfs イメージ生成 + QEMU で起動してシェルが打てる

## M4: 実用化(継続)

- [ ] installer(ディスクパーティション + rootfs 展開 + ブートローダ)
- [ ] BLFS 相当のパッケージ追加(ネットワーク・ユーティリティ → GUI 方向)
- [ ] ビルド済み tarball キャッシュ(Portage の buildpkg 相当)
- [ ] リポジトリの公開方法(その時点で Private → Public 判断)

## その後: zpkg v1 方向

同一 Go コードベースで段階拡張:

- USE フラグ(ビルド時オプション)
- slots(同名複数バージョン共存)
- 本格的依存解決ソルバー
- 署名付きリポジトリ・world rebuild
