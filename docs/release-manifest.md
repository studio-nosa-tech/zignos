# リリースマニフェスト(release.json)

ZIGNOS は stage3 をビルドするたびに、機械可読なリリースマニフェスト
`release.json` を生成する。ウェブサイト・ダウンロードページ・リリースノート・
インストールガイドは、この同じファイルからパッケージ数・サイズ・SHA-256・
バージョンを取得する。

## 配置

| 場所 | 用途 |
|---|---|
| `releases/<release>.json` | このリポジトリのアーカイブ |
| サイトの `src/data/release.json` | サイトのビルド入力 |
| `/releases.json` | 公開 URL |
| `<stage3>.tar.xz.release.json` | ビルド時の sidecar |

## スキーマ(schema 1)

```json
{
  "schema": 1,
  "release": "2026.11.19-alpha",
  "channel": "stable",
  "availability": "coming-soon",
  "generated": "2026-11-19T03:19:08Z",
  "build_date": "2026-11-19",
  "stage3": {
    "revision": "r12",
    "filename": "zignos-stage3-20261119-r12-x86_64.tar.xz",
    "size": 1023609792,
    "size_mib": 977,
    "sha256": "785b2222...",
    "package_count": 54,
    "packages": [
      {"name": "glibc", "version": "2.44", "revision": 0, "slot": "0", "category": "core"}
    ]
  },
  "zpkg": {"version": "0.2.0"},
  "kernel": {"package": "linux", "version": "7.1.8", "revision": 4, "in_stage3": false},
  "bootloader": {"package": "grub", "version": "2.14", "revision": 2, "in_stage3": false},
  "base": {"top_level": 37, "closure": 64},
  "recipes": {
    "filename": "zignos-recipes-20261119-r12.tar.xz",
    "size": 699180,
    "sha256": "78755800...",
    "per_channel": 162,
    "total": 486,
    "channels": {
      "stable": {"core": 76, "main": 86, "desktop": 0},
      "testing": {"core": 76, "main": 86, "desktop": 0},
      "unstable": {"core": 76, "main": 86, "desktop": 0}
    }
  },
  "boot": {"bios": "not-tested", "uefi": "not-tested", "hardware": "not-tested", "checked": null},
  "source": {
    "zignos": {"commit": "...", "dirty": false},
    "zpkg": {"commit": "...", "dirty": false},
    "recipes": {"commit": "...", "dirty": false},
    "build": {"commit": "...", "dirty": false}
  },
  "artifacts": [
    {"name": "stage3", "filename": "...", "size": 1023609792, "sha256": "..."},
    {"name": "recipes", "filename": "...", "size": 699180, "sha256": "..."},
    {"name": "zpkg", "filename": "zpkg-0.2.0-x86_64", "size": 11651815, "sha256": "..."}
  ]
}
```

- `stage3.packages` は stage3 の `/var/lib/zpkg` から生成する。schema 2 以前の
  `version` のみのレコードは revision/slot を補い、category は同梱レシピから解決する
- `base.closure` は `base.list` の全トップレベル(linux/grub を含む)を
  `zpkg depends` に渡したときのパッケージ数。依存と makedepends を含む
- `boot` は `qemu-test.sh` の `record-boot` が書く結果ファイルからマージする。
  結果が無ければ全項目 `not-tested`

## 生成

`zignos-build/release-manifest.py` が生成する。stage3 ビルドでは
`make-stage3.sh` が自動で呼び出す。

```sh
python3 release-manifest.py generate \
  --release 2026.11.19-alpha --revision r12 --channel stable \
  --stage3 /var/tmp/zignos-stage3-20261119-r12-x86_64.tar.xz \
  --db-root /var/tmp/stage3-db/var/lib/zpkg \
  --recipes /mnt/sources/zignos-recipes \
  --base-list base.list --base-closure 64 \
  --boot-tests /var/tmp/zignos-boot-tests.json \
  --artifact recipes=/var/tmp/zignos-recipes-20261119-r12.tar.xz \
  --artifact zpkg=/var/tmp/zpkg-0.2.0-x86_64 \
  --commit zignos=<sha> --commit zpkg=<sha> \
  --commit recipes=<sha> --commit build=<sha> \
  --out /var/tmp/<stage3>.release.json
```

検証:

```sh
python3 release-manifest.py validate release.json
```

schema、必須文字列、stage3 のサイズと SHA-256、`package_count` と
`packages` 件数の一致、配布物の SHA-256 の長さを検証する。

## 公開

```sh
# manifest を検証し、releases/ とサイトの src/data/ に配置
./publish-release.sh /var/tmp/<stage3>.release.json
```

`publish-release.sh` は検証に失敗した manifest を配置しない。

## サイトでの参照

Markdown では `{{...}}` トークンを書くとビルド時に置換される。
fenced code block の中は置換しない。Astro のページは
`src/data/release.json` を直接 import する。

## 制限

- stage3 ビルド単位。ブータブルイメージ専用の manifest は未対応
- 起動検証は `qemu-test.sh check` を実行した場合だけ記録される
- 実機検証は `record-boot --mode hardware` で手動記録
- 配布物の自動アップロードと CI 連携は未対応
