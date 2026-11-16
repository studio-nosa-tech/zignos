# zpkg 設計(パッケージマネージャ)

ステータス: v0 設計(実装と合わせて更新する)

## 目標

- ソースベースのパッケージマネージャ。KISS Linux の `kiss` を最小構成の参考にする
- 最初は数百行〜1500 行程度のシンプルな実装。長期的に Gentoo Portage / Exherbo Paludis 相当へ進化させる
- **Go で書く**: 単一静的バイナリとして chroot 内でも動かせる。将来の USE フラグ・ソルバー拡張も同じコードベースで行う

## 非目標(v0 時点)

- USE フラグ / slots / バイナリリポジトリ + 署名 / world rebuild / 本格的依存解決ソルバー
- すべて「その後: zpkg v1 方向」に繰り延べ(zignos/docs/roadmap.md 参照)

## 全体像

```
レシピリポジトリ(ZPKG_REPOS, 先頭一致で検索)
   ↓ recipe.Load
依存解決(internal/dep, トポロジカルソート)
   ↓
fetch → checksum 検証 → extract(internal/source)
   ↓
build スクリプト実行 → destroot(internal/build)
   ↓
マニフェスト作成(internal/manifest)
   ↓
install(競合検出 + DB 記録) / remove(internal/install, internal/pkgdb)
```

パッケージ DB: `$ZPKG_DB`(既定 `$ZPKG_ROOT/var/lib/zpkg`)
キャッシュ: `$ZPKG_CACHE`(既定 `$ZPKG_ROOT/var/cache/zpkg`)

## レシピ形式(ディレクトリ型・KISS 式)

```
recipes/core/<pkg>/
├── version     # 1 行。必須
├── sources     # 1 行 1 URL。省略可(ソースなしパッケージ)
├── checksums   # 1 行 1 個の sha256。sources と同じ順・同数
├── depends     # 1 行 1 パッケージ名。省略可
└── build       # shell スクリプト。必須
```

パースルール: 空行と `#` 始まりの行は無視。`sources` と `checksums` は**行の順序で対応**する。`.patch` / `.diff` の sources は展開されず `$ZPKG_SRC` に配置される(build スクリプトで `patch -Np1 -i` に使う)。tarball 以外の展開は行われない。URL に `#ファイル名` の fragment を付けるとキャッシュファイル名を指定できる(GitHub のタグ tarball のような basename が貧弱な URL 向け。fragment はサーバには送信されない)。

## build スクリプト契約

`build` は**恒久的に shell**(Portage の ebuild、Arch の PKGBUILD と同じ発想)。書き換え対象は zpkg コアのみで、レシピの build スクリプト契約は温存する。

実行環境:

| 変数 | 内容 |
|---|---|
| `ZPKG_NAME` | パッケージ名 |
| `ZPKG_VERSION` | バージョン |
| `ZPKG_ROOT` | ターゲットルート |
| `ZPKG_CACHE` | ソースキャッシュディレクトリ(追加ソースの参照に使える) |
| `ZPKG_DESTROOT` | ビルド成果物のインストール先(staging root) |
| `ZPKG_SRC` | 展開済みソースディレクトリ(カレントディレクトリでもある) |
| `ZPKG_WORKDIR` | パッケージの作業ディレクトリ |

規約:

- ビルドスクリプトは `make DESTDIR="$ZPKG_DESTROOT" install` のように **destroot に成果物を置く**こと。zpkg は destroot をマニフェスト化してからインストールする
- 直接 `$ZPKG_ROOT` に書くのは禁止(マニフェストが取れないため)
- 実行は `bash <recipe>/build`、カレントディレクトリ = ソース展開先

## パッケージ DB 形式

```
$ZPKG_DB/<name>/
├── version     # インストール済みバージョン
└── manifest    # ファイル一覧
```

manifest の 1 行形式(空白区切り。v0 はパスに空白を含めない):

```
file <sha256> <path>
dir  <path>
link <target> <path>
```

`<path>` はルート(`$ZPKG_ROOT`)からの相対パス。

## 依存解決(v0)

- `depends` ファイルの宣言に従い DFS でトポロジカルソート(依存が先、循環はエラー)
- ソルバーなし。バージョン制約なし(名前のみ)
- 既にインストール済みのパッケージは build/install の対象からスキップ

## パッケージリポジトリ(zignos-recipes)

専用の git リポジトリ([zignos-recipes](https://github.com/studio-nosa-tech/zignos-recipes))をパッケージツリーとする(Gentoo の gentoo/gentoo リポジトリと同じ発想):

```
zignos-recipes/
├── core/     bootstrap 最小セット(LFS 相当)
├── main/     CLI 実用パッケージ
├── desktop/  GUI(M4 以降)
└── <カテゴリ>/<パッケージ>/{version, sources, checksums, depends, build}
```

zpkg はカテゴリディレクトリを `ZPKG_REPOS` に指定して使う。複数リポジトリ(overlay、例: 個人用フォーク)は `ZPKG_REPOS` の複数指定で自然にサポート(先頭優先)。

インストール済みシステムでは **レシピツリーを `/usr/share/zignos/recipes/{core,main,desktop}` に同梱**し、`ZPKG_REPOS` 未設定時はこの3カテゴリを自動で検索する(gentoo の `/var/db/repos` 相当)。したがってビルド済みイメージでも `zpkg search` / `zpkg install <pkg>` がそのまま動く。`ZPKG_REPOS` を明示すれば上書きできる(開発時のソースツリー、overlay など)。

## bootstrap チェーン(M2)

分担方針: **転送用ツールチェーンの固定手順は bootstrap.sh(zignos-build)が LFS 13.1 に忠実に実行し、最終システムは zpkg レシピで組み立てる**。

- **stage0(host → `$LFS/tools`)**: LFS ch5 相当 — cross binutils/gcc pass1、kernel headers、cross glibc、libstdc++、temp tools。bootstrap.sh に直書きする(一過性の決まりきった手順で、レシピ化する価値が薄い)
- **stage1(chroot 準備)**: chroot へ移行、ディレクトリ構造と essential files を作成。ホストビルドの静的 zpkg バイナリ・レシピツリー・Go bootstrap 用の公式バイナリ tarball(`GOROOT_BOOTSTRAP` 用)を chroot に配置
- **stage2(chroot 内、zpkg が主役)**: linux-headers → glibc → binutils → gcc → make/bash/coreutils/tar/gzip/e2fsprogs/util-linux/… → go(バイナリ Go を bootstrap にソースビルド)→ zpkg を自家ホスト。以降のパッケージは chroot 内の zpkg がレシピから構築する
- stage レシピ(pass1/pass2)は作らない: cross ビルドは stage0 に閉じ、zpkg のレシピ形式は「最終システムのパッケージ」に専念する(v0 は stage/cross の概念を持たない)

## ソース取得と検証

- fetch は Go の `net/http`(https/http のみ、キャッシュ優先)
- チェックサムは sha256(`crypto/sha256`)。sources と checksums のインデックス対応で検証
- 展開は外部 `tar -xf` に委譲(gz/bz2/xz など形式ごとの差分を tar に任せる)。Windows 開発ホストでは `--force-local` とスラッシュ形式パスを付与(`GOOS=windows` のみ。Linux ターゲットでは不要)

## install / remove の動作

- **install**: destroot のマニフェストを生成 → 既存のインストール済みパッケージとの**所有権競合検出** → ファイルコピー → DB 記録
- **remove**: マニフェストと実ファイルの整合確認(改変されていたら中断。`ZPKG_FORCE=1` で強制)→ ファイル削除 → 空ディレクトリ掃除 → DB から削除
