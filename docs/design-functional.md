# Project Z-Anchor — 純粋関数型 ZIGNOS 設計(検討中)

この設計構想を **Project Z-Anchor** と呼ぶ。

ステータス: **計画段階**(2026-12-07)。実装は未着手。設定言語は未決定。
この文書は「決めたこと」と「決めていないこと」を分けて記録する。

対象読者: ZIGNOS のブートストラップ・zpkg・レシピを触る開発者。

---

## 1. 目的

ZIGNOS を「パッケージを /usr に書き込むディストリ」から、
**入力からシステム全体を再構成できるディストリ**へ移行する。

- 同じ入力からは同じ結果が得られる
- 結果はハッシュで識別され、不変のストアに置かれる
- システムは世代として丸ごと切り替わり、以前の世代へ戻せる
- 依存は「暗黙の /usr」ではなく、明示的な入力として宣言される

既存の ZIGNOS(レシピ、SAT リゾルバ、bubblewrap サンドボックス、binpkg キャッシュ)
は捨てずに土台として使う。現行リリース(2026.12.06)は移行完了まで維持する。

### 非目標

- systemd への移行(OpenRC + elogind を維持)
- Nix / Guix との互換(考え方は借りるが、形式は ZIGNOS 独自)
- マルチユーザーのプロファイル管理(`nix-env` 相当)は初期段階では扱わない
- バイナリのみのパッケージ配布(ソースビルドが原則。キャッシュは最適化)

---

## 2. 基本設計思想

| 原則 | 設計 |
|---|---|
| ビルド | 原則としてソースからビルド |
| 純粋性 | ビルドは宣言された入力のみに依存 |
| 再現性 | 同一入力から同一成果物を目指す |
| パッケージ | 不変・ハッシュベース |
| 依存関係 | 完全に明示 |
| システム管理 | 宣言的 |
| 更新 | 世代単位でアトミックに切り替え |
| ロールバック | 旧世代を保持 |
| ビルド環境 | サンドボックスで隔離 |

とくに重要なのは、ビルドを関数として扱うこと。

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

この関数が同じ入力に対して同じ出力を返すことが「純粋性」であり、
出力をハッシュで識別することが「不変ストア」であり、出力の集合を
世代として切り替えることが「アトミックな更新」になる。

---

## 3. アーキテクチャ

```
ZIGNOS SYSTEM           Declarative Operating System Configuration
        │
        ├── ZPKG          Functional Package Manager
        ├── ZIGNOS MENU   Package Definitions & Repository
        ├── ZIGNOS BUILD  Build Execution Engine
        └── ZIGNOS SOLVER Dependency & Build Graph
        │
        ▼
ZIGNOS STORE            Content-addressed Immutable Package Store
        │
        ▼
ZIGNOS GENERATIONS      System Profiles / Atomic Switching / Rollback
        │
        ▼
ZIGNOS LINUX SYSTEM     Kernel / Init / Services / Applications
```

### コンポーネントと役割

| コンポーネント | 役割 |
|---|---|
| ZPKG | パッケージ管理のフロントエンド |
| ZIGNOS MENU | パッケージ定義・レシピ管理 |
| ZIGNOS BUILD | サンドボックスビルド |
| ZIGNOS SOLVER | 依存関係解決・ビルドグラフ生成 |
| ZIGNOS STORE | 不変パッケージの保存(コンテンツアドレス) |
| ZIGNOS GENERATIONS | システム世代管理 |
| ZIGNOS SYSTEM | OS 全体の宣言的設定 |
| ZIGNOS LINUX SYSTEM | カーネル・init・サービス・アプリケーション |

### ZIGNOS SOLVER を独立させる理由

現在の zpkg はパッケージの取得とインストールを中心にしている。
Project Z-Anchor では、**依存関係の解決とビルドグラフの生成を独立した
コンポーネント**(ZIGNOS SOLVER)にする。

- ソルバは「何を、どの順で、どの入力でビルドするか」だけを決める
- ZPKG はその結果を受けて取得・導入・問い合わせを担当する
- これにより ZPKG 自体を比較的小さく保てる
- ソルバは UI を持たず、CLI とライブラリの両方から使える
- ビルドグラフは宣言から再計算でき、ストアと照合して不足分だけを BUILD に渡す

既存の SAT リゾルバ(`internal/sat`)は ZIGNOS SOLVER の土台として再利用する。

---

## 4. ZIGNOS STORE(コンテンツアドレス)

### 4.1 レイアウト

```
/z/store/<hash>-<name>-<version>/     # パッケージ本体(読み取り専用)
/z/store/<hash>-<name>-<version>.drv.json   # 派生(入力の完全な記録)
/z/var/generations/<N>                # システム世代への symlink
/z/var/current -> generations/<N>
/z/var/gcroots/                       # GC ルート
/z/var/cache/                         # バイナリキャッシュ(任意)
```

`/etc` は `/run/current-system/etc` への symlink とし、手編集しない。
可変状態(machine-id、SSH ホスト鍵、データベース)は `/var/lib` に置く。

### 4.2 パスの決め方

- **コンテンツアドレス**: 出力の内容のハッシュでストアパスを決める
- 同じ内容なら、入力が違っても同じパスになる(early cutoff が効く)
- 派生の記録(`.drv.json`)は入力側の情報を保持し、再ビルドと監査に使う
- 実装上は、ビルドグラフの計算に**入力アドレス方式**を併用する可能性がある
  (出力が確定する前に依存関係を並べる必要があるため)。計画としては
  コンテンツアドレスを目標とする

### 4.3 不変性と GC

- 登録時に `chmod -R a-w`。可能なら読み取り専用マウントも使う
- 削除は `zignos gc` のみ。世代・ユーザープロファイル・明示ルートから到達可能な
  ストアパスは残す
- 参照カウントは持たない(到達可能性で決める)

---

## 5. 派生とソルバ

### 5.1 派生(derivation)

JSON を正とする(人間が読め、差分が取れ、ハッシュ対象にしやすい)。

```json
{
  "name": "hello",
  "version": "2.12",
  "system": "x86_64-linux",
  "builder": "/z/store/<hash>-bash/bin/bash",
  "script": "/z/store/<hash>-build-hello.sh",
  "env": {
    "PATH": "/z/store/<hash>-coreutils/bin",
    "SOURCE_DATE_EPOCH": "1700000000",
    "LC_ALL": "C",
    "TZ": "UTC"
  },
  "inputs": {
    "src": { "fixedOutput": true, "url": "https://...", "sha256": "..." },
    "buildInputs": ["/z/store/<hash>-glibc", "/z/store/<hash>-gcc"],
    "nativeBuildInputs": ["/z/store/<hash>-pkgconf"]
  },
  "outputs": ["out"]
}
```

- `script` はレシピのビルドスクリプト。**中身もハッシュ対象**なので、1 文字変えれば
  別のストアパスになる
- `buildInputs` は対象システム向け、`nativeBuildInputs` はビルド実行環境向け
- レシピの `depends` / `makedepends` はこの 2 つに写像する。条件付き USE は
  評価後の値で固定する

### 5.2 ソルバの責務

1. 宣言(ZIGNOS SYSTEM)とパッケージ定義(ZIGNOS MENU)を読む
2. 依存関係を解決し、ビルドグラフを作る
3. 各ノードの入力を確定する(版・USE・環境)
4. ストアと照合し、既にあるものはスキップする
5. 不足分を ZIGNOS BUILD に渡す
6. 結果を ZPKG に返す(導入・問い合わせは ZPKG の責務)

ソルバは「何をビルドするか」を決めるが、「どうビルドするか」は BUILD、
「どう入れるか」は ZPKG、という分担にする。

### 5.3 固定出力(fixed-output)

ダウンロードだけはネットワークを許可する。

- URL と SHA-256 を宣言し、取得後に検証する
- 出力のハッシュは内容から決める
- ミラーを変えても同じハッシュになる

---

## 6. ZIGNOS BUILD(隔離)

派生 1 つを bubblewrap で実行する。

| 項目 | 内容 |
|---|---|
| namespace | `--unshare-all`(ネットワークは固定出力のみ `--share-net`) |
| ファイルシステム | 入力ストアパスを同じパスに read-only bind。それ以外は不可視 |
| 書き込み可能 | `$out` の親、`/build`、`/tmp`(すべて tmpfs) |
| `/proc` `/dev` | 最小限 |
| 環境 | 派生の `env` のみ。`HOME=/homeless-shelter`、`umask 022` |
| ユーザー | `--unshare-user` で uid 0 に見せる(実際は非特権) |
| ネットワーク | 既定で遮断。固定出力のフェッチだけ別工程 |
| シグナル | `--die-with-parent` |

再現性のための強制:

- `SOURCE_DATE_EPOCH`(ソースの mtime から)
- `-ffile-prefix-map=/build/<hash>=/`(ビルドパスの混入防止)
- `ar` / `tar` の決定的モード、`gzip -n`
- ビルド ID の無効化または決定的化
- Python の `PYTHONHASHSEED=0`、`.pyc` の時刻固定

受け入れ条件(再現性):

1. 同じ派生を 2 回ビルドしてストアパスと内容が一致する
2. 別マシン(別ユーザー・別時刻)でも一致する
3. ネットワークなし・ホスト `/usr` 不可視で成功する

---

## 7. ZIGNOS SYSTEM(宣言)

### 7.1 言語は未決定

3 案を比較中。**この節は決定ではない。**

| 案 | 長所 | 短所 |
|---|---|---|
| TOML + モジュール | 学習コストが低い。差分とレビューが容易 | 抽象化・関数合成が弱い |
| Scheme (Guix 風) | 純粋関数型として一貫。合成・抽象化が強い | 利用者に Scheme を要求する |
| Nix 互換 DSL | 既存の知見・ツールを流用しやすい | Nix との差別化が薄れる |

決定時に見る軸: 説明可能性、モジュール合成、既存レシピとの接続、実装コスト。

### 7.2 宣言する内容

- ホスト名、タイムゾーン、ロケール、キーマップ
- パッケージ集合(役割ごとのグループ)
- サービスと runlevel(OpenRC)
- ユーザー・グループ・SSH 鍵
- カーネルとブートローダー
- `/etc` に生成する設定(テンプレート + 値)
- 可変状態の置き場(`/var/lib` の宣言)

### 7.3 評価結果

1. **システム派生**: 全パッケージのストアパス + 生成された `/etc` + wrapper
2. **activation スクリプト**: 旧世代との差分から、サービスの停止・起動・再読み込み
3. **ブートエントリ**: GRUB の menuentry、カーネル、initramfs、`zignos.system=` 引数

---

## 8. ZIGNOS GENERATIONS

### 8.1 世代

```
/z/var/generations/1 -> /z/store/<hash>-system-neko
/z/var/generations/2 -> /z/store/<hash>-system-neko
/z/var/current -> generations/2
/run/current-system -> /z/var/current
/etc -> /run/current-system/etc
```

`zignos switch` は:

1. 新しいシステム派生をビルド(またはキャッシュから取得)
2. 世代番号を採番して symlink を作る
3. activation を実行(サービス差分、`/run/current-system` の切替)
4. 失敗したら 1 つ前の世代へ戻す
5. 成功したら GRUB エントリを追加

### 8.2 起動

- カーネルと initramfs もストアに置く
- GRUB は世代ごとに menuentry を持ち、`zignos.system=/z/store/<hash>-system` を渡す
- initramfs は指定されたシステムの `/etc/fstab` と `/lib/modules` を使う
- 起動に失敗しても、前の世代のエントリから起動できる

### 8.3 ロールバック

- `zignos rollback`: 1 つ前の世代へ切り替え(activation 込み)
- ブートメニュー: 任意の世代を選択
- GC は「現在 + 直前 + 明示ルート」を残す(既定)

---

## 9. 互換性レイヤー

上流ソフトは FHS と環境変数前提で書かれている。ここが実装量の大部分を占める。

### 9.1 ELF

- `patchelf` で RPATH をストアの `lib` に固定
- PT_INTERP をストアの `ld-linux` に書き換え
- shebang をストアの interpreter に書き換え(長さ超過は wrapper で回避)
- `ld.so.cache` は使わない(ストアパスで解決)

### 9.2 環境変数でモジュールを探すソフト

ラッパーで固定する。

- Qt: `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, `QML_IMPORT_PATH`
- GIO/GLib: `GIO_MODULE_DIR`, `GI_TYPELIB_PATH`, `XDG_DATA_DIRS`
- GDK-Pixbuf / Pango / GTK: ローダーと immodules のキャッシュ
- KDE: `XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`

ラッパーは世代のストアパスを埋め込むため、世代ごとに別物になる。

### 9.3 /etc

- 生成する: passwd / group / shadow(ロック)、nsswitch、PAM、SSL 証明書、
  dconf、フォント、locale、vconsole、hostname、hosts、fstab
- 可変のまま残す: machine-id、SSH ホスト鍵、NetworkManager 接続、ユーザーのホーム
- 生成物は読み取り専用。変更は宣言に書いて `zignos switch` で反映する

### 9.4 OpenRC

- サービス定義はストア内。`/etc/init.d` は世代の symlink 群
- runlevel は宣言から生成。`rc-update` の代わりに構成を編集する
- サービスの環境は世代の wrapper 経由で固定
- 停止・起動の順序は activation が旧世代との差分から計算する

### 9.5 カーネルとファームウェア

- カーネル・モジュール・ファームウェアをストアに置く
- `/lib/modules` と `/lib/firmware` は世代への symlink
- `depmod` はビルド時に実行し、結果もストアに入れる

### 9.6 FHS サンドボックス(例外)

プロプライエタリや FHS 前提のバイナリ向けに、`/usr` 相当の symlink ファームを
持つサンドボックスを提供する(`buildFHSEnv` 相当)。ストアの外側の明示的な
例外とし、通常のパッケージには使わない。

### 9.7 Flatpak

Flatpak は自前のランタイムを持つためストアの外で完結する。現状のまま維持する。

---

## 10. 既存資産の再利用

| 資産 | 使い方 |
|---|---|
| ZPKG(現行) | フロントエンドとして縮小。取得・導入・問い合わせを担当 |
| SAT リゾルバ(`internal/sat`) | ZIGNOS SOLVER の土台として独立 |
| レシピ(`build` スクリプト) | ZIGNOS MENU の定義として維持。`$out` と入力宣言を追加 |
| bubblewrap サンドボックス | ZIGNOS BUILD として拡張 |
| binpkg キャッシュ | ZIGNOS STORE のバイナリキャッシュに読み替え |
| チャンネル(stable/testing/unstable) | 版の選択方針として維持 |
| 署名 | ストアパスとキャッシュに対する署名に拡張 |

---

## 11. 移行計画

| 段階 | 内容 | 受け入れ条件 | 目安 |
|---|---|---|---|
| M0 | コンポーネント分割の設計確定 | ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS の境界と API | 1〜2 週間 |
| M1 | ストア + 派生ハッシュ + サンドボックスの PoC | `hello` と `bash` を 2 回ビルドして同一ストアパス。ネットなし・`/usr` 不可視 | 2〜3 週間 |
| M2 | ソルバの独立 | 既存 SAT を ZIGNOS SOLVER として切り出し、ビルドグラフを出力できる | 3〜4 週間 |
| M3 | ツールチェーンのブートストラップ | glibc / gcc / binutils / coreutils / make / pkgconf を空のストアから構築 | 1〜2 ヶ月 |
| M4 | 起動する最小システム | カーネル + OpenRC + eudev で QEMU 起動。世代切替とロールバック | 1〜2 ヶ月 |
| M5 | 宣言的サービスと /etc | dbus / elogind / polkit / NetworkManager。ユーザーと /etc の生成 | 1 ヶ月 |
| M6 | デスクトップ | Qt / KF6 / Plasma をラッパー付きでストア化。Live ISO を世代から生成 | 3〜6 ヶ月 |
| M7 | レシピ移行と運用機能 | 全レシピの入力宣言化、バイナリキャッシュ、GC、署名、コンテンツアドレス派生 | 継続 |

M4 までで「動く純粋関数型 ZIGNOS」が見える。M6 が実用の山。

---

## 12. 未解決の課題

- **設定言語**(7.1)。決定まで実装を進めない
- コンテンツアドレスと入力アドレスの**併用方法**(グラフ計算と early cutoff)
- ソルバと ZPKG の**API 境界**(どこまでソルバが版を決めるか)
- 派生の**クロスビルド**対応(`nativeBuildInputs` の分離)
- `/etc` の**マージ方針**(パッケージが置くファイルと宣言が生成するファイルの衝突)
- **ユーザープロファイル**を入れるか
- **リモートビルダー**とキャッシュの信頼モデル
- **GC の既定**(何世代残すか)
- 既存 zpkg DB からの**移行ツール**
- ライセンス・配布形態(ソースのみか、キャッシュも配布するか)

---

## 13. リスク

| リスク | 影響 | 対策 |
|---|---|---|
| 再現性の確保が難しいパッケージ | ハッシュが安定しない | 早期に再現性チェックを CI 化 |
| ストアパス長と shebang 制限 | 一部スクリプトが動かない | `/z/store` の短縮、wrapper |
| ディスク使用量 | 世代が増えると肥大 | GC、バイナリキャッシュ、ハードリンク |
| OpenRC の activation が複雑 | 切替失敗・サービス停止 | 差分ベースの activation と自動ロールバック |
| FHS 前提のデスクトップソフト | 起動しないものが出る | wrapper 自動生成、FHS サンドボックス |
| 移行期間の二重管理 | 現行と新方式の混在 | 新方式は別コマンド・別ツリーで並行開発 |

---

## 14. 用語

| 用語 | 意味 |
|---|---|
| ストア | 不変の成果物を置く領域。`/z/store` |
| 派生 (derivation) | 1 回のビルドを記述したもの。入力と出力の定義 |
| 固定出力 | 内容ハッシュで識別する派生。ダウンロードなど |
| ソルバ | 依存関係を解決し、ビルドグラフを生成するコンポーネント |
| 世代 (generation) | システム全体のスナップショット。番号で管理 |
| activation | 世代を切り替えるときに走る処理 |
| GC ルート | 削除してはいけないストアパスの根 |
| substitute | ストアパスの代替物(バイナリキャッシュ) |

---

## 付録: 決定の記録

| 日付 | 決定 | 状態 |
|---|---|---|
| 2026-12-07 | 5 原則(P1–P5)を採用 | 決定 |
| 2026-12-07 | プロジェクト名を Project Z-Anchor とする | 決定 |
| 2026-12-07 | コンポーネントを SYSTEM / ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS / LINUX SYSTEM に分割 | 決定 |
| 2026-12-07 | ZIGNOS SOLVER を ZPKG から独立させる | 決定 |
| 2026-12-07 | ストアはコンテンツアドレスを目標 | 決定 |
| 2026-12-07 | ストア接頭辞は `/z/store` | 暫定 |
| — | 設定言語 | **未決定** |
| — | コンテンツアドレス/入力アドレスの併用方法 | 未決定 |
