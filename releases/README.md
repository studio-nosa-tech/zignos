# releases/

このディレクトリは、公開したリリースの機械可読マニフェスト
`<release>.json` を保存する。ファイルは `zignos-build` の
`publish-release.sh` が検証して配置するもので、手で編集しない。

- スキーマと生成方法: [docs/release-manifest.md](../docs/release-manifest.md)
- リリースノート: [docs/releases/](../docs/releases/)
- サイトの公開 URL: `/releases.json`(最新)、`/releases/current/`

```sh
# zignos-build で stage3 をビルドした後
./publish-release.sh /var/tmp/zignos-stage3-<date>-r<rev>-x86_64.tar.xz.release.json
```

同じバイト列がサイトの `src/data/release.json` にも配置される。
