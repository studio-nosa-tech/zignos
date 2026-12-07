# Project Z-Anchor — 純粋関数型 ZIGNOS 設計(検討中)

この設計構想を **Project Z-Anchor** と呼ぶ。

ステータス: **計画段階**(2026-12-07)。実装は未着手。レシピ言語と設定言語は未決定。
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

ビルドを関数として扱う。

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

同じ入力に対して同じ出力を返すことが「純粋性」、出力をハッシュで識別することが
「不変ストア」、出力の集合を世代として切り替えることが「アトミックな更新」になる。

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

| コンポーネント | 役割 |
|---|---|
| ZIGNOS SYSTEM | OS 全体の宣言的設定 |
| ZPKG | パッケージ管理のフロントエンド |
| ZIGNOS MENU | パッケージ定義・レシピ管理 |
| ZIGNOS BUILD | サンドボックスビルド |
| ZIGNOS SOLVER | 依存関係解決・ビルドグラフ生成 |
| ZIGNOS STORE | 不変パッケージの保存(コンテンツアドレス) |
| ZIGNOS GENERATIONS | システム世代管理 |
| ZIGNOS LINUX SYSTEM | カーネル・init・サービス・アプリケーション |

### ZIGNOS SOLVER を独立させる理由

現在の zpkg はパッケージの取得とインストールを中心にしている。
Project Z-Anchor では、**依存関係の解決とビルドグラフの生成を独立した
コンポーネント**(ZIGNOS SOLVER)にする。

- ソルバは「何を、どの順で、どの入力でビルドするか」だけを決める
- ZPKG はその結果を受けて取得・導入・問い合わせを担当する
- これにより ZPKG 自体を比較的小さく保てる
- ソルバは UI を持たず、CLI とライブラリの両方から使える

既存の SAT リゾルバ(`internal/sat`)は ZIGNOS SOLVER の土台として再利用する。

---

## 4. パッケージを関数として定義する

パッケージの定義は、命令型のシェルスクリプトを中心にするのではなく、
**宣言型のレシピ**にする。zlib を例にすると、概念的には次の構造になる。

```yaml
name: zlib
version: "1.3.2"

source:
  url: "https://example.org/zlib-1.3.2.tar.gz"
  hash: "sha256:SOURCE_HASH"

build:
  system: cmake          # cmake / meson / autotools / custom
  compiler: gcc
  configure:
    - "-DCMAKE_BUILD_TYPE=Release"
    - "-DBUILD_SHARED_LIBS=ON"

dependencies:
  build: []              # ビルド時のみ必要
  host: []               # ビルド対象環境で実行するツール
  runtime: []            # 実行時に必要

outputs:
  - bin
  - lib
  - dev
  - doc

environment:
  network: false
  writable_paths:
    - build
```

- `build.system` が標準的なビルドシステム(cmake / meson / autotools)を選ぶ
- `build.configure` はビルドフラグ。USE 相当はここに展開した形で固定する
- `outputs` は分割出力(bin / lib / dev / doc)。実行時に不要な dev/doc を
  世代に入れないために使う
- `environment` はサンドボックスの宣言。`network: false` が既定で、
  固定出力(ダウンロード)だけがネットワークを許される
- 例外的な処理が必要なパッケージは `build.system: custom` とし、
  隔離されたスクリプトを併記する(逃げ道は残すが、中心は宣言型)

---

## 5. レシピ言語の候補

レシピをどの言語で書くかは未決定。候補は大きく 4 つ。

| 言語 | 長所 | 短所 |
|---|---|---|
| Guile Scheme | Lisp 系、マクロ、関数型設計 | 学習コスト |
| Nix Language | Nix の実績がある | Nix との設計類似性 |
| Dhall | 型付き・設定向き・安全性 | 複雑な処理には不向き |
| 独自 DSL | ZIGNOS に最適化できる | 開発コストが高い |

システム構成は計画では `/etc/zignos/system.scm` を想定している(Scheme 風)。
レシピ言語と設定言語は同じ言語に寄せる選択肢もあるが、決定はしていない。

---

## 6. 依存関係の 3 分類とプラットフォーム

依存関係は用途で 3 種類に分ける。これは必須に近い設計とする。

| 種類 | 用途 | 例 |
|---|---|---|
| Build | ビルド時のみ必要 | CMake、Ninja |
| Host | ビルド対象環境で実行するツール(コード生成など) | コード生成ツール |
| Runtime | 実行時に必要 | zlib、OpenSSL |

さらにクロスコンパイルを考慮し、**Build Platform / Host Platform / Target Platform**
を区別する。これにより「コンパイラをビルドするコンパイラ」「コンパイラが
生成するコードの実行環境」を明確にできる。GNU Mes や Autoconf 系の
パッケージを扱う際に重要になる。

派生(derivation)には次の形で記録する。

```yaml
platforms:
  build: x86_64-linux      # ビルドを実行する環境
  host: x86_64-linux       # ビルド対象の環境
  target: x86_64-linux     # 生成コードの実行環境
dependencies:
  build: [...]
  host: [...]
  runtime: [...]
```

---

## 7. ZIGNOS STORE(不変パッケージストア)

通常の Linux ではパッケージを `/usr/bin` や `/usr/lib` に直接インストールする。
ZIGNOS Functional では、パッケージを個別のディレクトリに保存し、
**原則として一度生成したものを変更しない**。

### 7.1 レイアウト

```
/
├── boot/
│   └── zignos/
├── zignos/
│   ├── store/
│   │   ├── <hash>-glibc-2.x/
│   │   ├── <hash>-gcc-15.x/
│   │   ├── <hash>-zlib-1.x/
│   │   └── <hash>-mesa-xx/
│   ├── profiles/
│   │   ├── system/
│   │   ├── user/
│   │   └── generations/
│   ├── sources/
│   ├── build/
│   └── gc-roots/
├── etc/
│   └── zignos/
│       └── system.scm
├── home/
├── run/
└── var/
    ├── log/
    └── lib/
```

```
/zignos/store/
├── 8f2a…-glibc-2.x
├── 4b1c…-gcc-15.x
├── 7d3e…-zlib-1.x
└── 9a2f…-mesa-xx
```

`/etc` は世代から生成し、手編集しない。可変状態(machine-id、SSH ホスト鍵、
データベース)は `/var/lib` に置く。

### 7.2 ハッシュの計算方法

単純にソースコードの SHA-256 を使うだけでは不十分。同じ zlib のソースでも
コンパイラが違えば出力は変わる可能性がある。次の情報を入力にする。

```
H = Hash(Source, Recipe, Dependencies, Toolchain, BuildFlags, Platform)
```

このハッシュで出力先を決める。厳密には、**Derivation ID** と **Output Hash** を
分けて管理する。

- **Derivation ID**: 何を使ってビルドするかを識別する(入力のハッシュ)
- **Output Hash**: 実際に生成された成果物を識別する(内容のハッシュ)

2 つを分けることで、「異なる環境で同じビルド入力から同じ成果物が得られたか」を
検証できる。ストアパスは **Output Hash** から決める(コンテンツアドレス)。

### 7.3 不変性と GC

- 登録時に読み取り専用にする(`chmod -R a-w`、可能なら ro マウント)
- 削除は `zignos gc` のみ。profiles / generations / gc-roots から到達可能な
  ストアパスは残す
- 参照カウントは持たない(到達可能性で決める)

---

## 8. 既存パッケージを変更しない

Mesa をアップデートする場合を考える。

従来の方式では、既存の Mesa を置き換える。ZIGNOS Functional では次の流れにする。

1. 新しい Mesa をビルドする
2. 新しいストアに配置する
3. 新しいシステム世代を構築する
4. システムプロファイルを切り替える

旧 Mesa は古い世代が参照している限り残る。

**メリット**

- 更新失敗時の復旧が容易
- パッケージの破損を防ぎやすい
- 複数バージョンの共存が可能
- 依存関係の衝突を減らせる

---

## 9. 依存関係グラフ(ZIGNOS SOLVER の中核)

すべてのパッケージを依存関係グラフとして表現する。たとえば簡単な
デスクトップ環境をビルドする場合:

```
ZIGNOS Desktop
├── GTK
│   └── GLib
├── Wayland
│   └── libdrm
│       └── libpciaccess
└── Mesa
    ├── libdrm
    └── LLVM
```

このグラフをもとに、ビルド順序を自動的に決定する。
さらに、**依存関係に変更がなければ既存のビルド結果を再利用できる**。

たとえば GTK のバージョンだけを変更した場合、変更されていない GLib や
libdrm などの成果物を再利用する。これはビルド時間を大幅に削減するために重要。

ソルバの責務:

1. 宣言(ZIGNOS SYSTEM)とパッケージ定義(ZIGNOS MENU)を読む
2. 依存関係を解決し、ビルドグラフを作る
3. 各ノードの入力を確定する(版・USE・プラットフォーム)
4. ストアと照合し、既にあるものはスキップする
5. 不足分を ZIGNOS BUILD に渡す
6. 結果を ZPKG に返す(導入・問い合わせは ZPKG の責務)

---

## 10. ZIGNOS BUILD(隔離)

派生 1 つを bubblewrap で実行する。

| 項目 | 内容 |
|---|---|
| namespace | `--unshare-all`(ネットワークは固定出力のみ `--share-net`) |
| ファイルシステム | 入力ストアパスを同じパスに read-only bind。それ以外は不可視 |
| 書き込み可能 | `$out` の親、`/build`、`/tmp`(すべて tmpfs) |
| `/proc` `/dev` | 最小限 |
| 環境 | レシピの `environment` のみ。`HOME=/homeless-shelter`、`umask 022` |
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

1. 同じ派生を 2 回ビルドして Output Hash が一致する
2. 別マシン(別ユーザー・別時刻)でも一致する
3. ネットワークなし・ホスト `/usr` 不可視で成功する

---

## 11. ZIGNOS SYSTEM(宣言)

### 11.1 形式

計画では `/etc/zignos/system.scm` を想定している(Scheme 風)。
宣言する内容は言語に依存しない。

- ホスト名、タイムゾーン、ロケール、キーマップ
- パッケージ集合(役割ごとのグループ)
- サービスと runlevel(OpenRC)
- ユーザー・グループ・SSH 鍵
- カーネルとブートローダー
- `/etc` に生成する設定(テンプレート + 値)
- 可変状態の置き場(`/var/lib` の宣言)

### 11.2 評価結果

1. **システム派生**: 全パッケージのストアパス + 生成された `/etc` + wrapper
2. **activation スクリプト**: 旧世代との差分から、サービスの停止・起動・再読み込み
3. **ブートエントリ**: GRUB の menuentry、カーネル、initramfs、`zignos.system=` 引数

---

## 12. ZIGNOS GENERATIONS

### 12.1 世代

```
/zignos/profiles/generations/1 -> /zignos/store/<hash>-system-neko
/zignos/profiles/generations/2 -> /zignos/store/<hash>-system-neko
/zignos/profiles/system -> generations/2
/run/current-system -> /zignos/profiles/system
/etc -> /run/current-system/etc
```

`zignos switch` は:

1. 新しいシステム派生をビルド(またはキャッシュから取得)
2. 世代番号を採番して symlink を作る
3. activation を実行(サービス差分、`/run/current-system` の切替)
4. 失敗したら 1 つ前の世代へ戻す
5. 成功したら GRUB エントリを追加

### 12.2 起動

- カーネルと initramfs もストアに置く
- GRUB は世代ごとに menuentry を持ち、`zignos.system=` でシステムを指定する
- initramfs は指定されたシステムの `/etc/fstab` と `/lib/modules` を使う
- 起動に失敗しても、前の世代のエントリから起動できる

### 12.3 ロールバック

- `zignos rollback`: 1 つ前の世代へ切り替え(activation 込み)
- ブートメニュー: 任意の世代を選択
- GC は「現在 + 直前 + 明示ルート」を残す(既定)

---

## 13. 互換性レイヤー

上流ソフトは FHS と環境変数前提で書かれている。ここが実装量の大部分を占める。

### 13.1 ELF

- `patchelf` で RPATH をストアの `lib` に固定
- PT_INTERP をストアの `ld-linux` に書き換え
- shebang をストアの interpreter に書き換え(長さ超過は wrapper で回避)
- `ld.so.cache` は使わない(ストアパスで解決)

### 13.2 環境変数でモジュールを探すソフト

ラッパーで固定する。

- Qt: `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, `QML_IMPORT_PATH`
- GIO/GLib: `GIO_MODULE_DIR`, `GI_TYPELIB_PATH`, `XDG_DATA_DIRS`
- GDK-Pixbuf / Pango / GTK: ローダーと immodules のキャッシュ
- KDE: `XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`

### 13.3 /etc

- 生成する: passwd / group / shadow(ロック)、nsswitch、PAM、SSL 証明書、
  dconf、フォント、locale、vconsole、hostname、hosts、fstab
- 可変のまま残す: machine-id、SSH ホスト鍵、NetworkManager 接続、ユーザーのホーム
- 生成物は読み取り専用。変更は宣言に書いて `zignos switch` で反映する

### 13.4 OpenRC

- サービス定義はストア内。`/etc/init.d` は世代の symlink 群
- runlevel は宣言から生成。`rc-update` の代わりに構成を編集する
- 停止・起動の順序は activation が旧世代との差分から計算する

### 13.5 カーネルとファームウェア

- カーネル・モジュール・ファームウェアをストアに置く
- `/lib/modules` と `/lib/firmware` は世代への symlink
- `depmod` はビルド時に実行し、結果もストアに入れる

### 13.6 FHS サンドボックス(例外)

プロプライエタリや FHS 前提のバイナリ向けに、`/usr` 相当の symlink ファームを
持つサンドボックスを提供する。ストアの外側の明示的な例外とし、
通常のパッケージには使わない。

### 13.7 Flatpak

Flatpak は自前のランタイムを持つためストアの外で完結する。現状のまま維持する。

---

## 14. 既存資産の再利用

| 資産 | 使い方 |
|---|---|
| ZPKG(現行) | フロントエンドとして縮小。取得・導入・問い合わせを担当 |
| SAT リゾルバ(`internal/sat`) | ZIGNOS SOLVER の土台として独立 |
| レシピ(`build` スクリプト) | 宣言型レシピへ移行。当面は custom ビルドとして包む |
| bubblewrap サンドボックス | ZIGNOS BUILD として拡張 |
| binpkg キャッシュ | ZIGNOS STORE のバイナリキャッシュに読み替え |
| チャンネル(stable/testing/unstable) | 版の選択方針として維持 |
| 署名 | ストアパスとキャッシュに対する署名に拡張 |

---

## 15. 移行計画

| 段階 | 内容 | 受け入れ条件 | 目安 |
|---|---|---|---|
| M0 | コンポーネント分割とレシピ形式の設計確定 | ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS の境界と API、レシピ YAML のスキーマ | 2〜3 週間 |
| M1 | ストア + ハッシュ + サンドボックスの PoC | `hello` と `bash` を 2 回ビルドして同一 Output Hash。ネットなし・`/usr` 不可視 | 2〜3 週間 |
| M2 | ソルバの独立 | 既存 SAT を ZIGNOS SOLVER として切り出し、依存グラフと再利用を出力できる | 3〜4 週間 |
| M3 | 宣言型レシピへの移行 | 代表 20 レシピを YAML 化。custom ビルドの逃げ道を検証 | 1 ヶ月 |
| M4 | ツールチェーンのブートストラップ | glibc / gcc / binutils / coreutils / make / pkgconf を空のストアから構築 | 1〜2 ヶ月 |
| M5 | 起動する最小システム | カーネル + OpenRC + eudev で QEMU 起動。世代切替とロールバック | 1〜2 ヶ月 |
| M6 | 宣言的サービスと /etc | dbus / elogind / polkit / NetworkManager。ユーザーと /etc の生成 | 1 ヶ月 |
| M7 | デスクトップ | Qt / KF6 / Plasma をラッパー付きでストア化。Live ISO を世代から生成 | 3〜6 ヶ月 |
| M8 | 全レシピ移行と運用機能 | 全レシピの YAML 化、バイナリキャッシュ、GC、署名 | 継続 |

M5 までで「動く純粋関数型 ZIGNOS」が見える。M7 が実用の山。

---

## 16. 未解決の課題

- **レシピ言語**(5 節)と**設定言語**。決定まで実装を進めない
- Derivation ID と Output Hash の**併用方法**(グラフ計算と early cutoff)
- ソルバと ZPKG の **API 境界**(どこまでソルバが版を決めるか)
- 標準ビルドシステムで表現できないパッケージの **custom ビルドの範囲**
- `/etc` の**マージ方針**(パッケージが置くファイルと宣言が生成するファイルの衝突)
- **ユーザープロファイル**を入れるか
- **リモートビルダー**とキャッシュの信頼モデル
- **GC の既定**(何世代残すか)
- 既存 zpkg DB からの**移行ツール**
- ライセンス・配布形態(ソースのみか、キャッシュも配布するか)

---

## 17. リスク

| リスク | 影響 | 対策 |
|---|---|---|
| 再現性の確保が難しいパッケージ | Output Hash が安定しない | 早期に再現性チェックを CI 化 |
| ストアパス長と shebang 制限 | 一部スクリプトが動かない | wrapper、interpreter の間接化 |
| ディスク使用量 | 世代が増えると肥大 | GC、バイナリキャッシュ、ハードリンク |
| 宣言型レシピで表現できない上流 | 移行が止まる | `build.system: custom` の逃げ道 |
| OpenRC の activation が複雑 | 切替失敗・サービス停止 | 差分ベースの activation と自動ロールバック |
| FHS 前提のデスクトップソフト | 起動しないものが出る | wrapper 自動生成、FHS サンドボックス |
| 移行期間の二重管理 | 現行と新方式の混在 | 新方式は別コマンド・別ツリーで並行開発 |

---

## 18. 用語

| 用語 | 意味 |
|---|---|
| ストア | 不変の成果物を置く領域。`/zignos/store` |
| 派生 (derivation) | 1 回のビルドを記述したもの。入力と出力の定義 |
| Derivation ID | ビルド入力を識別するハッシュ |
| Output Hash | 生成物の内容を識別するハッシュ。ストアパスの元 |
| 固定出力 | 内容ハッシュで識別する派生。ダウンロードなど |
| ソルバ | 依存関係を解決し、ビルドグラフを生成するコンポーネント |
| 世代 (generation) | システム全体のスナップショット。番号で管理 |
| activation | 世代を切り替えるときに走る処理 |
| GC ルート | 削除してはいけないストアパスの根 |

---

## 付録: 決定の記録

| 日付 | 決定 | 状態 |
|---|---|---|
| 2026-12-07 | 9 原則を採用 | 決定 |
| 2026-12-07 | プロジェクト名を Project Z-Anchor とする | 決定 |
| 2026-12-07 | コンポーネントを SYSTEM / ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS / LINUX SYSTEM に分割 | 決定 |
| 2026-12-07 | ZIGNOS SOLVER を ZPKG から独立させる | 決定 |
| 2026-12-07 | パッケージは宣言型レシピで定義する | 決定 |
| 2026-12-07 | 依存を Build / Host / Runtime に分け、Build/Host/Target Platform を区別 | 決定 |
| 2026-12-07 | Derivation ID と Output Hash を分離し、ストアパスは Output Hash | 決定 |
| 2026-12-07 | ストアは `/zignos/store`、プロファイルは `/zignos/profiles` | 決定 |
| 2026-12-07 | システム構成は `/etc/zignos/system.scm`(Scheme 風) | 暫定 |
| — | レシピ言語(Guile / Nix / Dhall / 独自 DSL) | **未決定** |
| — | 設定言語 | **未決定** |
