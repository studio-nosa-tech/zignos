# パッケージ署名と検証

ZIGNOS は binpkg リポジトリの index とレシピツリーを **Ed25519 の detached
signature** で検証する。GPG や外部ライブラリには依存せず、`zpkg` の単一
バイナリで鍵生成・署名・検証を行う。

## 何を守るか

| 対象 | 署名されるもの | 守るもの |
|---|---|---|
| binpkg リポジトリ | `index.json` の実バイト列 | パッケージ本体・manifest・バージョン情報の改ざん |
| レシピツリー | `recipes.manifest`(全ファイルの sha256/size/mode) | レシピ・ビルドスクリプト・同梱パッチの改ざん |
| ロールバック | `generation` と最終受理状態 | 古い署名済み index/manifest への差し替え |
| 期限 | `expires` | 長期間放置された署名の再利用 |

レシピの `checksums` は manifest に含まれるため、レシピツリーの署名から
ソース tarball の sha256 まで検証が連鎖する。

## 鍵の生成と管理

```sh
zpkg key generate --private ~/zignos-signing.key --public ~/zignos-signing.pub
zpkg key import zignos-signing.pub
zpkg key list
```

- key ID は Ed25519 公開鍵 32 バイトの SHA-256(64 hex)
- 信頼する鍵は `$ZPKG_ROOT/etc/zpkg/trusted.d/*.pub`
- TOFU はしない。fingerprint を別経路で確認してから import する
- 秘密鍵はリポジトリやレシピツリーの中に置かない(`mkindex` / `sign-recipes` が拒否)
- 鍵のローテーションは「新鍵を import → 新鍵で署名 → 旧鍵を remove」の順で行う

## binpkg リポジトリ

```text
binrepo/
├── index.json
├── index.json.sig
├── keys/<keyid>.pub
└── packages/
    ├── gcc.pkg.tar.gz
    ├── gcc.manifest
    └── gcc.meta.json
```

```sh
zpkg mkindex --key ~/zignos-signing.key \
  --generation 42 --expires 90d /srv/binrepo
```

`index.json` は schema 2 で `generation` / `expires` / `keyid` を持ち、
各エントリの `sha256` と `manifest_sha256` がパッケージ本体と file list を
拘束する。`--key` は `index.json.sig` と `keys/<keyid>.pub` も出力する。

## レシピツリー

```sh
zpkg sign-recipes --key ~/zignos-signing.key \
  --generation 42 --expires 90d /path/to/zignos-recipes
```

`.git` と署名自身を除く全 regular file の `path` / `sha256` / `size` / `mode` を
`recipes.manifest` に列挙し、その実バイト列に署名する。`zpkg sync` は
ステージングツリーの署名・全ファイル・manifest にない余計なファイルを検証してから
置換する。ディレクトリ / レシピ tarball / stage3 tarball のどれでも同じ検証になる。

チャンネルツリー(`stable/` / `testing/` / `unstable/`)では、**ツリー全体**を
1つの `recipes.manifest` で署名する。配布用レシピ tarball は全チャンネルを
含むため、1回の sync で全チャンネルが検証される。stage3 は stable サブツリー
だけを同梱するため、そのサブツリー単体には manifest がなく、現行どおり
未署名として扱われる。

## ロールバックと期限

最後に受理した generation と SHA-256 は `$ZPKG_DB/.security.json` に保存される。

- 新しい generation が保存値より小さい → ロールバックとして拒否
- 同じ generation で内容が違う → 同一世代のすり替えとして拒否
- `expires` を過ぎている → 拒否

`--allow-unsigned` / `ZPKG_ALLOW_UNSIGNED=1` は署名が**存在しない**場合だけ
許可する。壊れた署名を受け入れる抜け道ではない。`ZPKG_ALLOW_EXPIRED=1` は
期限だけを許可し、署名とロールバック検証は残る。

```ini
# /etc/zpkg/security.conf
TRUSTED_KEYS=/etc/zpkg/trusted.d
ALLOW_UNSIGNED=0
ALLOW_EXPIRED=0
```

## 現在の配布物

署名の仕組みは実装済みだが、公式署名鍵はまだ運用を開始していない。現行の
stage3 / レシピ tarball は未署名のため、`zpkg sync` には `--allow-unsigned` が
必要。公式鍵の生成・公開後は `zpkg key import` で信頼してから、`--allow-unsigned`
なしで運用する。

## 限界

- 秘密鍵の漏洩や root 権限の奪取は防げない
- 鍵失効リスト(CRL)は未対応。鍵のローテーションで運用する
- 初回の信頼は fingerprint の out-of-band 確認に依存する
- Secure Boot(GRUB/kernel の署名)は別問題で未対応
- GPG/OpenPGP は未対応。署名 envelope の `algorithm` を拡張して将来追加する
