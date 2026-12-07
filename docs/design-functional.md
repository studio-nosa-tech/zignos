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
  system: cmake          # cmake / meson / autotools / cargo / custom
  purity: strict         # strict (Level 1/2) / relaxed (Level 3)
  compiler: gcc
  configure:
    - "-DCMAKE_BUILD_TYPE=Release"
    - "-DBUILD_SHARED_LIBS=ON"

platforms:
  build: x86_64-linux    # ビルドを実行するマシン
  host: x86_64-linux     # 生成物が動作するマシン
  target: x86_64-linux   # コード生成の対象(ツールチェーンのみ)

dependencies:
  build: []              # ビルドマシン上で実行するツール
  host: []               # 生成物の動作環境に必要な依存
  target: []             # コード生成の対象環境(ツールチェーンのみ)
  runtime: []            # 実行時に必要な依存

outputs:
  runtime:
    paths:
      - lib/libz.so*
  development:
    paths:
      - include/**
      - lib/pkgconfig/**
      - lib/cmake/**
  static:
    paths:
      - lib/libz.a
  documentation:
    paths:
      - share/doc/**

environment:
  network: false
  writable_paths:
    - build
```

- `build.system` が標準的なビルドシステムを選ぶ
- `build.configure` はビルドフラグ。USE 相当はここに展開した形で固定する
- `outputs` は分割出力(bin / lib / dev / doc)
- `environment` はサンドボックスの宣言。`network: false` が既定
- 例外的な処理が必要なパッケージは `build.system: custom` とし、
  隔離されたスクリプトを併記する(逃げ道は残すが、中心は宣言型)
- 純粋性のレベルは 4.1 で定義する

### 4.1 ビルドの純粋性レベル(P0-3)

custom ビルドを認めることと、任意のスクリプトを野放しにすることは別である。
任意のシェルスクリプトを許すと、次のような非決定的な処理が成果物に入り、
宣言的なビルドモデルが壊れる。

```sh
date > build-time.txt
uname -a > build-host.txt
env > environment.txt
curl https://example.com/latest.tar.gz
```

ネットワークを無効にするだけでは不十分。そこで custom ビルドを 3 つの
レベルに分ける。

| レベル | 名称 | 内容 |
|---|---|---|
| Level 1 | Declarative | CMake、Meson、Autotools などの標準バックエンドを利用する(標準) |
| Level 2 | Restricted Custom | 任意スクリプトを使えるが、入力・出力・環境・ネットワークを厳格に制限する(許可) |
| Level 3 | Impure | 非決定的な操作を許可する(非推奨)。成果物は通常の純粋ビルドキャッシュに登録できない |

- Level 2 の制限: 入力は宣言されたストアパスのみ、ネットワークなし、環境変数は
  明示されたもののみ、出力は専用領域、時刻は固定、ホストの `/usr` `/etc`
  `/proc` `/sys` は不可視。ホストのカーネル情報や環境に依存する処理が必要なら
  Level 3 とする
- Level 3 の成果物はローカル専用とし、純粋なキャッシュや第三者への配布に使わない。
  ストアのメタデータに impure と記録する
- レシピには `purity: strict` / `purity: relaxed` のような区分を設け、
  ビルドレベルと対応させる
- 重要なのは、**純粋でないビルドを純粋なビルドとして扱わない**こと

### 4.2 出力の定義(P1-1)

`outputs` を名前だけのリストにすると、どのファイルがどの出力に属するか決まらない。
zlib なら `libz.so` / `libz.so.1`(共有)、`libz.a`(静的)、ヘッダー、pkg-config、
CMake 設定、ドキュメントがある。実行ファイルと共有ライブラリが同じ出力に入る
パッケージもある。

そこで outputs を**独立した成果物**として、パスで定義する。

```yaml
outputs:
  runtime:
    paths:
      - lib/libz.so*
  development:
    paths:
      - include/**
      - lib/pkgconfig/**
      - lib/cmake/**
  static:
    paths:
      - lib/libz.a
  documentation:
    paths:
      - share/doc/**
```

各出力は**それぞれ依存関係を持つ**。パッケージ単位の依存だけでなく、出力単位の
依存(runtime 出力は runtime 依存だけを引き、development 出力は開発用の依存を引く)
が必要になる。実行時に必要なファイルがどの出力に属するかを、依存関係から追跡
できるようにする。

### 4.3 パッケージバリアント(P1-3)

USE フラグ相当の機能をパッケージ名の組合せで表すと、レシピが複雑になる。
Mesa の Vulkan / OpenGL / LLVM / GPU ドライバのように、同じパッケージでも構成が
変わるものを、**パッケージバリアント**として第一級の概念にする。

```yaml
options:
  vulkan:
    default: true
  llvm:
    default: true
  gallium:
    default: true
```

- オプションの値も **Derivation ID に含める**。同じ Mesa でもオプション構成が
  違えば別の Derivation になる
- 条件付き依存は評価後のオプション値で確定する
- 既存の CDCL SAT をそのまま使えるかは検証が必要。SAT が解けることと、
  ソースビルドに必要なすべての依存情報を表現できることは別問題

### 4.4 レシピタイプの互換性(P1-5)

現行 zpkg の設計では build スクリプトを恒久的に Shell とする方針。Z-Anchor は
宣言型レシピを導入するため、そのままでは両立しない。両者はビルドの責任範囲が違う。

```
Recipe (legacy):   build (Shell) → Configure / Compile / Install
Recipe (Z-Anchor): Declarative Definition → Derivation → Build Plan → Executor
```

既存レシピを一気に廃止せず、次の 3 種類を並行サポートする。

| レシピタイプ | 用途 |
|---|---|
| Legacy Recipe | 現行 Shell レシピ |
| Declarative Recipe | Z-Anchor 標準 |
| Restricted Custom Recipe | 特殊なビルド処理 |

Legacy Recipe は **Z-Anchor の純粋ビルド保証の対象外**とする。移行期間を設け、
パッケージごとに宣言型レシピへ移行する。重要なのは、既存の Shell レシピを
新方式の純粋性が保証されているかのように扱わないこと。Legacy は Legacy として
明示する。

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

## 6. プラットフォームと依存関係

ここは**プラットフォームの役割**と**依存関係の種類**を分けて扱う。以前の文書は
Build / Host / Runtime という依存の分類と、Build / Host / Target という
プラットフォームの区別を混同していた。設計レビュー(2026-12-07)の P0-2 で
指摘された点を修正する。

### 6.1 プラットフォームの役割

GNU Autoconf で使われる 3 つの概念を採用する。

| 用語 | 意味 |
|---|---|
| Build | ビルドを実行するマシン |
| Host | 生成されたプログラムが動作するマシン |
| Target | 生成されたプログラムがコードを生成する対象(コンパイラなど) |

例えば AMD64 Linux 上で ARM64 向けの**クロスコンパイラ**をビルドする場合:

- Build: x86_64-linux
- Host: x86_64-linux
- Target: aarch64-linux

一方、AMD64 Linux 上で ARM64 向けの**アプリケーション**をクロスコンパイルする場合:

- Build: x86_64-linux
- Host: aarch64-linux
- Target: 通常は関係しない

この区別をしないと、クロスコンパイル時の依存関係を正しく解決できない。

### 6.2 依存関係の 4 種類

依存関係は次の 4 種類に分ける。

| 依存タイプ | 説明 |
|---|---|
| Build Dependency | ビルドマシン上で実行するツール |
| Host Dependency | 生成物の動作環境に必要な依存 |
| Target Dependency | コンパイラなどが生成するコードの対象環境に必要な依存 |
| Runtime Dependency | 実行時に必要な依存 |

ただし Target Dependency は、コンパイラやツールチェーンなど **Target を持つ
パッケージでのみ**使う。

**重要**: Build / Host / Target は依存関係の種類ではなく、プラットフォームの
役割である。内部データモデルでは、プラットフォームを別のフィールドとして表現し、
各依存を種類(build / host / target / runtime)でタグ付けする。

```yaml
platforms:
  build: x86_64-linux
  host: aarch64-linux
  target: aarch64-linux     # ツールチェーンのみ

dependencies:
  build: [cmake, ninja]     # ビルドマシンで実行
  host: [glibc, zlib]       # host 向けにリンク
  target: []                # Target を持つパッケージのみ
  runtime: [zlib]           # 実行時に必要
```

### 6.3 依存関係の分類と循環(P1-4)

ソースベース Linux では循環依存が珍しくない。A が B をビルドに必要とし、B が A を
ビルドに必要とする場合、単純なトポロジカルソートは成立しない。現行 zpkg は循環
候補を禁止して別解を探すが、Z-Anchor の依存グラフで同じ方針を採用できるかは
別途検討が必要。

依存関係を次のように分類する。

- 通常依存
- ブートストラップ依存(一時的な Bootstrap 出力で解く)
- 循環依存
- 任意依存(オプションで有効になる)
- 実行時のみの依存

循環が発生した場合に、どのパッケージを一時的な Bootstrap 出力で解決するかを
定義する。Bootstrap 出力は通常のストア成果物とは区別し、純粋キャッシュには
登録しない。

### 6.4 ABI プロファイル(P1-2)

ソースベースでは ABI 管理が重要になる。glibc と musl、GCC と Clang、C++ ABI、
CPU アーキテクチャ、命令セット、32/64bit、shared/static、LTO、PIE、hardening
設定でパッケージの互換性が変わる。ZIGNOS は libc の選択肢を目指す可能性がある
ため、ABI は必須の概念になる。

システムの ABI プロファイルを定義する。

```yaml
abi:
  architecture: x86_64
  libc: glibc
  libc_version: "2.x"
  compiler_abi: gcc
  cxx_abi: libstdc++
  endianness: little
```

ただし、バージョン文字列だけでは不十分。実際の ABI 互換性とビルド構成を管理する
ための **ABI 識別子**を用意し、Derivation ID に含める。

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

`/etc` は世代から生成し、手編集しない。可変状態(machine-id、SSH ホスト鍵、
データベース)は `/var/lib` に置く。

### 7.2 ハッシュの計算方法

単純にソースコードの SHA-256 を使うだけでは不十分。同じ zlib のソースでも
コンパイラが違えば出力は変わる可能性がある。ハッシュを 4 つに分ける。

| ID | 対象 |
|---|---|
| Source Hash | ソースアーカイブ・パッチ |
| Recipe Hash | レシピと評価結果(USE・条件を評価した後) |
| Derivation ID | すべてのビルド入力の識別 |
| Output Hash | 実際の成果物の内容 |

`Derivation ID` は次を入力にする。

```
Derivation ID = Hash(
    Source Hash,
    Recipe Hash,
    Dependencies,        # 依存の Derivation ID / Output Hash
    Toolchain,           # コンパイラ・リンカ・libc のストアパス
    BuildFlags,          # 評価後の configure 引数
    Platforms,           # build / host / target
    Options,             # パッケージバリアント(USE 相当)
    ABI,                 # ABI プロファイルと ABI 識別子
    Env,                 # 明示された環境変数
    Evaluator            # レシピ評価器のバージョン
)
```

#### ハッシュ対象の境界

**出力に影響しうるものはすべて入力に含める。出力に影響してはいけないものは
固定する。** これが境界の規則になる。

含めるもの:

- コンパイラ・リンカ・libc の**ストアパス**(バージョン文字列ではない)。
  同じ GCC 15 でもビルド構成が違えば出力は変わるため、ツールチェーンの
  Output Hash を入力にする
- 依存パッケージの Output Hash(推移的クロージャではなく直接入力)
- 評価後のビルドフラグ、環境変数、プラットフォーム
- レシピ評価器のバージョン

固定するもの(出力に影響させない):

- 並列ビルド数(`-j`)、壁時計時刻、ホスト名、ロケール、TZ
- ファイルシステムの挙動、umask
- CPU の機能(`-march=native` は禁止。必要なら明示的な入力にする)

#### 循環参照と登録

Output Hash からストアパスを決める場合、出力に自分の最終ストアパスが埋め込まれると
循環する。

1. Output Hash を計算する
2. Output Hash からストアパスを決める
3. そのパスでビルドする
4. 成果物が変わる
5. Output Hash が変わる

これを避けるため、**ビルドは最終ストアパスを使わず、一時的な作業領域**
(`/zignos/build/<derivation-id>/`)で行う。出力を正規化(ビルドパスの除去、
`SOURCE_DATE_EPOCH` の固定、決定的なメタデータ)し、Output Hash を計算してから
ストアへ登録する。

自分自身のパスを埋め込む必要がある成果物は、プレースホルダを使ってビルドし、
登録時に最終パスへ書き換える。ハッシュは正規化された形に対して計算する。

**Output Hash はビルド前には確定しない。Derivation ID と Output Hash を
混同しないこと。** 同じパッケージでもオプション構成や ABI が違えば別の
Derivation になる。 Derivation ID はビルドグラフ・キャッシュ照合・証明書に、
Output Hash はストアパスと内容の検証に使う。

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

## 10. キャッシュ戦略

ソースベースであることと、毎回ソースからビルドすることは別である。

```
ZPKG
  │
  ▼
ZIGNOS SOLVER
  │
  ▼
Derivation ID
  │
  ▼
Local Cache
  ├── Found  → Verify → Use
  └── Missing
        │
        ▼
   Remote Cache
        ├── Found  → Verify → Use
        └── Missing
              │
              ▼
        Source Build
              │
              ▼
        Output Hash
              │
              ▼
           Store
```

標準方針:

- ソースビルドを基本とする
- 信頼できるキャッシュがあれば利用可能
- キャッシュを無効化して完全なソースビルドも可能
- キャッシュの成果物は必ず検証する
- **デフォルトは現行と同じでキャッシュは無効**
- 第三者がビルドした成果物は署名とビルド証明書(attestation)を確認する

キャッシュの検証は Output Hash の再計算で行う。Derivation ID が一致しても
成果物が一致するとは限らないため、内容の検証を省略しない。

---

## 11. ZIGNOS BUILD(隔離と構造)

現在のシェルスクリプト中心の構成から、隔離されたビルド環境を作る
エンジンへ発展させる。

### 11.1 サンドボックス

ビルド中にホスト OS を勝手に参照できないようにする。

| 項目 | 方針 |
|---|---|
| ネットワーク | 原則無効 |
| ホストの /usr | アクセス禁止 |
| ホストの /etc | アクセス禁止 |
| ソース | 読み取り専用 |
| ビルド領域 | 書き込み可能 |
| 出力領域 | 専用領域 |
| 環境変数 | 明示的に定義 |
| 時刻 | 固定可能な仕組みを用意 |
| 並列ビルド | 依存関係に基づいて管理 |

ビルドは最終ストアパスではなく一時領域(`/zignos/build/<derivation-id>/`)で行う。
出力を正規化・検証して Output Hash を計算し、ストアへ登録する(7.2 参照)。

サンドボックスは純粋性レベル(4.1)に応じて強制力を変える。Level 1/2 は宣言入力
のみ・ネット遮断・時刻固定を強制し、Level 3 は明示的に緩める代わりに成果物を
純粋キャッシュへ登録しない。

Linux なら namespaces、mount namespace、seccomp、cgroups などを組み合わせて
実装できる。ただし、namespaces だけで完全なセキュリティ境界になるわけではない。
信頼できないレシピを扱う場合は、追加の隔離や権限分離も必要になる。

### 11.2 構造

```
zignos-build/
├── engine/
│   ├── scheduler/
│   ├── sandbox/
│   ├── executor/
│   └── reproducibility/
├── backends/
│   ├── meson/
│   ├── cmake/
│   ├── autotools/
│   ├── cargo/
│   └── custom/
├── toolchains/
└── tests/
```

CMake や Meson などを個別に実装する必要はない。ZIGNOS BUILD は、それらの
ビルドシステムを**制御する側**に徹する。重要なのは、各ビルドシステムの内部処理を
信用するのではなく、実行環境と入力を ZIGNOS 側で管理すること。

### 11.3 Build Root(P1-6)

現行サンドボックスはインストール済みシステムを読み取り専用で見せる。安全性には
役立つが、宣言していない依存(例: ホストの OpenSSL)を偶然参照できてしまうため、
完全な依存分離にはならない。Z-Anchor のビルド環境には**専用の Build Root** を作る。

```
Build Root
├── bin/      sh, gcc, make, cmake
├── lib/      declared dependencies
├── include/  declared headers
├── source/   read-only
├── build/    writable
└── output/   dedicated output
```

この Build Root に入るものは、SOLVER が決定した依存関係のみ。これで初めて、
宣言された依存関係だけでビルドできるようになる。

### 11.4 現行サンドボックスとの差分(P1-6)

| 現行仕様 | Z-Anchor で必要な仕様 |
|---|---|
| インストール済みシステム全体を参照 | 宣言された依存だけを参照 |
| ネットワーク既定許可 | ネットワーク既定拒否 |
| bwrap が使えない場合に直接実行可能 | Strict モードでは必ず失敗 |
| リソース制限未実装 | CPU・メモリ・ディスク制限 |
| 一部フックは隔離対象外 | フックも管理されたビルド/導入工程に分離 |

### 11.5 再現性検証の 3 レベル(P1-7)

現行の `--repro-check` は同一マシンで 2 回ビルドし、Manifest を比較する。
Manifest 一致とアーカイブのバイト一致を区別している点は正しい設計判断だが、
Z-Anchor の目標である「複数の独立した環境でビルドし、成果物の一致を検証する」
とは別の段階。

同一マシンでの 2 回ビルドは、同じコンパイラの不具合、同じホストカーネル、
同じ CPU、同じビルドツール、同じシステムライブラリという環境由来の問題を
共有する。また Manifest 比較だけでは所有者、権限、xattr、ACL、ハードリンク、
ファイルケイパビリティなど、すべての成果物属性を検証できるとは限らない。

検証を 3 段階に分ける。

| レベル | 内容 |
|---|---|
| Level 1 Local Rebuild | 同一環境で 2 回ビルドし、差分を検出する(基本) |
| Level 2 Independent Rebuild | 別のマシン・別のビルド環境で同じ Derivation を実行する(重要) |
| Level 3 Bootstrap Verification | コンパイラやツールチェーンの自己ビルド過程を独立して検証する(長期目標) |

比較対象を明確にする。

- 正規化済みファイルツリーのハッシュ
- ファイルの内容
- パーミッション
- 所有者・グループ
- シンボリックリンク
- ハードリンク
- xattr・ケイパビリティ
- アーカイブ形式を含めた成果物のハッシュ

これらをどこまで一致条件にするかを決める。「再現可能ビルド」という言葉を使うなら、
何が一致すれば成功なのかを明文化する必要がある。

---

## 12. ZIGNOS SYSTEM(宣言的システム管理)

OS 全体を設定ファイルで定義する。概念的な例:

```scheme
(operating-system
  (host-name "zignos-machine")

  (kernel
    (package "linux")
    (version "6.x"))

  (bootloader
    (type "grub"))

  (init
    (type "openrc"))

  (users
    (user
      (name "suiren")
      (groups '("wheel" "video" "audio"))))

  (packages
    '("zsh"
      "git"
      "vim"
      "mesa"
      "firefox"))

  (services
    '("sshd"
      "network-manager"
      "dbus")))
```

これは構想を示す疑似コードであり、Guile や ZIGNOS の実装仕様ではない。
計画資料の例では `init` が systemd になっているが、ZIGNOS は OpenRC を維持する。

この設定ファイルから ZIGNOS SYSTEM が必要なパッケージとサービスを解決し、
システム全体を生成する。

---

## 13. ZIGNOS GENERATIONS(世代管理)

例えば次のような構成。

```
Generation 1
  Kernel 6.x
  Mesa 24.x
  Firefox 140

Generation 2
  Kernel 6.x
  Mesa 25.x
  Firefox 140

Generation 3
  Kernel 6.x
  Mesa 25.x
  Firefox 145
```

更新後に問題が起きた場合:

```sh
sudo zpkg system rollback
```

で前の世代に戻せる。また、

```sh
sudo zpkg system switch 2
```

で特定の世代に切り替えられる。

実際にはカーネル、initramfs、ブートローダー設定も世代と対応させる必要がある。

### 13.4 原子的切り替えの仕様(P0-5)

`/zignos/profiles/system` の symlink 更新だけならユーザー空間の切り替えは比較的
簡単。しかしカーネルや initramfs、ブートローダーが絡むと話が変わる。例えば
新しいカーネルと initramfs を生成し、ブートローダー設定を更新している途中で
電源が落ちると、新しいカーネルと古いシステム設定が混在する。

最低限、次を仕様として定義する。

1. 世代マニフェストを先に完成させる(必要な全成果物とハッシュの一覧)
2. すべての成果物を検証する(Output Hash)
3. ブート可能な状態を確認する(カーネル・initramfs・モジュール・firmware の揃い)
4. ブートローダー設定を一時ファイルに生成する
5. 最後にアクティブ世代を切り替える
6. 失敗時は前の世代を維持する
7. 次回起動に失敗した場合の復旧方法を用意する(前世代エントリ、ESP バックアップ、
   Live からの復旧)

**ESP(EFI System Partition)は通常の Linux ストアと同じようには扱えない。**
ESP の更新はファイルシステムの原子性を前提にせず、バックアップと復旧可能な
手順を設計する。前世代のブートローダーエントリと EFI バイナリは、更新前に
バックアップを取る。

---

## 14. ZIGNOS MENU(パッケージ定義リポジトリ)

現在の ZIGNOS-RECIPES を発展させ、以前から候補に挙がっていた
**ZIGNOS MENU** を正式なパッケージ定義リポジトリにする。
単なるパッケージ一覧ではなく、OS のビルドに必要なすべての定義を管理する。

```
zignos-menu/
├── core/
│   ├── system/
│   ├── kernel/
│   └── toolchain/
├── libraries/
│   ├── glibc/
│   ├── zlib/
│   ├── openssl/
│   └── llvm/
├── development/
│   ├── gcc/
│   ├── cmake/
│   └── meson/
├── graphics/
│   ├── mesa/
│   └── vulkan-loader/
├── desktop/
│   ├── kde/
│   ├── gnome/
│   └── xfce/
├── applications/
├── services/
├── toolchains/
└── manifests/
    ├── minimal.scm
    ├── desktop.scm
    └── development.scm
```

`manifests/` は「この構成ならこの集合」という定義で、ZIGNOS SYSTEM の
出発点になる。

---

## 15. チャンネル(不変スナップショット)

stable / testing / unstable というチャンネルは維持する。ただし、チャンネルは
単なるバージョンの分類ではなく、**特定のレシピ集合を指す不変スナップショット**
にする。

| チャンネル | 用途 |
|---|---|
| stable | 検証済みレシピ |
| testing | 次期 stable 候補 |
| unstable | 開発中のレシピ |

チャンネルを更新するときは、Git コミットやマニフェストのハッシュを記録する。
これによって、過去の環境を同じレシピ集合から再構築できる。

---

## 16. ZPKG のコマンド設計

ユーザーから見た操作は、なるべくシンプルにする。内部は複雑な関数型
ビルドシステムでも、普段の操作は簡単であるべき。

| コマンド | 機能 |
|---|---|
| `zpkg build` | パッケージをビルド |
| `zpkg install` | パッケージをシステムに追加 |
| `zpkg remove` | パッケージを構成から除外 |
| `zpkg sync` | MENU の定義を取得 |
| `zpkg upgrade` | システム全体を更新 |
| `zpkg search` | パッケージ検索 |
| `zpkg info` | パッケージ情報 |
| `zpkg dependencies` | 依存関係表示 |
| `zpkg graph` | ビルドグラフ表示 |
| `zpkg verify` | 成果物の検証 |
| `zpkg store` | ストア管理 |
| `zpkg gc` | 不要な成果物の削除 |
| `zpkg system rebuild` | システム再構築 |
| `zpkg system generations` | 世代一覧 |
| `zpkg system rollback` | ロールバック |

例えば `sudo zpkg install firefox` を実行した場合、内部では次の処理を行う。

1. MENU から Firefox のレシピを取得
2. ソースとハッシュを検証
3. 依存関係を再帰的に解決
4. ビルドグラフを生成
5. 既存ストアとキャッシュを確認
6. 不足しているパッケージをビルド
7. 新しいシステム世代を生成
8. 検証後に世代を切り替え

開発者向けのコマンドもあると便利。

```sh
zpkg build firefox --from-source
zpkg build firefox --no-cache
zpkg graph firefox
zpkg explain firefox
zpkg verify firefox
```

---

## 17. 追加設計項目

次の項目を設計に追加する。とくに Build Plan Format は早めに決める。

| 項目 | 追加する理由 |
|---|---|
| Build Plan Format | SOLVER と BUILD の API を固定する |
| Store Garbage Collection | 不要なパッケージの安全な削除 |
| /etc Management | 設定ファイルの競合・生成方法を定義 |
| Build Attestation | ビルド環境と成果物の証明 |
| Cross Compilation | ARM64 など別アーキテクチャへの展開 |
| /var と永続データ | 不変ストアの外側で書き換え可能な領域を定義 |

### 17.1 Build Plan Format

SOLVER から BUILD に渡す情報を JSON または CBOR で標準化する。将来 BUILD を
別言語で再実装しても、SOLVER との互換性を保てるようにする。

- スキーマ名とバージョン(`zignos.buildplan/1`)を必ず含める
- 正規化シリアライズ(キー順固定・空白なし)にして、プラン自体をハッシュ可能にする
- JSON を第一候補(人間が読め、デバッグしやすい)。CBOR はサイズ・速度が必要な
  場合のオプション
- BUILD はプランと入力だけを消費する。依存解決・取得は行わない
- プランには nodes(派生)、edges、order、reuse(既存ストアパス)、platforms を含める

```json
{
  "schema": "zignos.buildplan/1",
  "platforms": {
    "build": "x86_64-linux",
    "host": "x86_64-linux",
    "target": "x86_64-linux"
  },
  "build_root": "/zignos/build/<derivation-id>",
  "abi": {
    "architecture": "x86_64",
    "libc": "glibc",
    "compiler_abi": "gcc",
    "cxx_abi": "libstdc++",
    "endianness": "little"
  },
  "nodes": [
    {
      "id": "<derivation-id>",
      "name": "zlib",
      "version": "1.3.2",
      "inputs": {
        "src": {"url": "https://example.org/zlib-1.3.2.tar.gz", "sha256": "..."}
      },
      "dependencies": {
        "build": [],
        "host": [],
        "target": [],
        "runtime": []
      },
      "options": {"shared": true},
      "outputs": {
        "runtime": ["lib/libz.so*"],
        "development": ["include/**", "lib/pkgconfig/**"],
        "static": ["lib/libz.a"],
        "documentation": ["share/doc/**"]
      },
      "env": {"SOURCE_DATE_EPOCH": "1700000000"},
      "builder": "/zignos/store/<hash>-bash/bin/bash",
      "script": "/zignos/store/<hash>-build-zlib.sh"
    }
  ],
  "edges": [["<id>", "<id>"]],
  "order": ["<id>"],
  "reuse": ["/zignos/store/<hash>-glibc-2.x"],
  "register": "output-hash"
}
```

互換性の規則: フィールドの追加は同一バージョンで可(未知フィールドは無視)、
削除や意味の変更はスキーマのバージョンを上げる。

### 17.2 Store Garbage Collection(P1-11)

`sudo zpkg gc` を実行したとき、どのストアパスを消してよいのかを決めるのが GC ルート
である。参照カウントやトランザクションログではなく、**GC ルートからの到達可能性**
(mark-and-sweep)を唯一の判断基準にする。参照カウントはクラッシュ時に不整合になり、
循環参照で回収できず、更新との競合も扱いにくい。

GC ルートとして管理するもの:

| GC ルート | 内容 |
|---|---|
| 現在のシステム世代 | `/zignos/profiles/system` が指す世代マニフェスト |
| 以前のシステム世代 | 保持する世代(既定は直前 N 世代、設定可能) |
| ユーザープロファイル | `/zignos/profiles/user/*` とその参照 |
| ビルド中の成果物 | 進行中プランの入力と一時出力(一時ルート) |
| インストール中の成果物 | 導入トランザクションが保持する参照 |
| 手動保持 | `zpkg store --keep <path>` で明示したルート |
| リモートビルダー参照 | 他ホストへ配布中・配布予定の成果物 |

- マーク&スイープ: ルートから依存グラフをたどって到達可能なストアパスを残し、
  それ以外を削除候補にする
- 既定は `--dry-run`。削除は `zpkg gc --delete`。削除対象・回収サイズ・ルートごとの
  内訳を表示する
- 実行中のシステムと直前 N 世代は常に保護する
- GC とシステム更新・ビルドの同時実行を考慮し、GC ロックとビルドロックを排他する。
  ロックが取れない場合は GC を中止する(待たせて更新を遅らせない)
- GC 中に新しいルートが増えないよう、mark 開始時にルート一覧をスナップショットする
- `zpkg store` で参照元・サイズ・最終使用を確認できるようにする

### 17.3 /etc Management(P1-8)

`/etc` を「全部ストアに置く」のでも「全部ユーザーが直接編集する」のでもなく、
**3 種類に分ける**。宣言的管理と現場の編集が衝突しないための基本モデルになる。

| 種類 | 例 | 管理方法 |
|---|---|---|
| Declarative Configuration | hostname、fstab、locale.conf、sshd_config、NetworkManager のポリシー | システム定義から生成する。世代ごとに内容が決まる |
| Mutable Configuration | machine-id、SSH ホスト鍵、NetworkManager の接続プロファイル、ユーザーの設定 | `/etc` に残し、ユーザーが変更する。世代切り替えでも保持する |
| Runtime State | PID、ソケット、ロック、一時ファイル | `/run`(または `/var`)に保存し、`/etc` には置かない |

パッケージはストア内に**既定ファイル**を置き、実際に使う `/etc` のファイルは
そこから生成する。SSH を例にすると次のようになる。

```
/zignos/store/<hash>-openssh/
└── etc/ssh/sshd_config.default     # パッケージが提供する既定値

/etc/ssh/sshd_config                # 実際に利用する設定
    ├── 宣言から生成した内容(Declarative)
    └── ユーザーが変更した差分(Local Override)
```

- 宣言由来のファイルは世代の一部として生成し、`/etc` からは世代のファイルを参照する
- パッケージ既定と宣言が同一なら 1 つに統合する。異なる場合は宣言を優先し、
  パッケージ既定を `.default` として残す
- どちらが正しいか決められない衝突は、ビルド時ではなく**システム評価時にエラー**に
  する(暗黙にどちらかを選ばない)
- ユーザーが宣言対象のファイルを直接編集した場合は、その差分を **Local Override**
  として記録する。`zpkg system rebuild` は上書きせず、衝突として一覧表示する
- 衝突の解決は明示的操作にする: 変更をシステム定義へ取り込む、`--overwrite` で
  宣言に戻す、3-way merge のいずれか。既定で黙って上書きしない
- Mutable に分類したファイル(machine-id、SSH ホスト鍵、NetworkManager 接続)は
  世代に含めず、切り替え時も保持する
- `/etc` の切り替えは世代切り替えの一部として原子的に行う(新世代の `/etc` を
  用意してから symlink を差し替える)

### 17.4 Build Attestation(P1-12)

署名と証明書は「何を」「誰が」「何から」保証するのかを分けて扱う。1 つの署名で
すべてを保証しようとすると、検証できない情報モデルになる。

| 対象 | 検証するもの | 何を保証するか |
|---|---|---|
| レシピ | リポジトリ署名 | レシピが改ざんされていないこと |
| ソース | ソースハッシュ | 取得したソースが宣言された内容であること |
| ビルド計画 | Derivation ID | どの入力・依存・ツールチェーンでビルドするか |
| 成果物 | Output Hash | 成果物の内容が記録と一致すること |
| ビルド証明書 | ビルダー署名 | 誰がどの環境でビルドしたか |
| キャッシュ | 配布元の署名 | 配布物が配布元から改ざんされていないこと |

**署名があるからといって、ビルドが安全・正しいとは限らない。** 署名が確認できるのは
「誰が作ったか」「改ざんされていないか」であり、成果物が宣言された入力から生成された
ことまでは保証しない。後者には独立ビルド(11.5 の Level 2/3)か、検証可能なビルド
証明書が必要になる。

- ビルド証明書の内容: プランのハッシュ、Derivation ID、Output Hash、ビルダーの
  識別、ツールチェーンのストアパス、Bootstrap 環境、サンドボックス設定、時刻
- 形式: JSON(in-toto / SLSA provenance を参考) + Ed25519 署名
- 保存: ストアのメタデータと `.attestation.json`
- 検証: `zpkg verify --attestation`。リモートキャッシュは署名と証明書を必須にする
- 独立ビルド検証(複数環境で Output Hash が一致)を CI に組み込む
- 鍵の失効・期限切れ・ローテーション・侵害時の復旧手順を運用として決める。
  証明書には署名鍵の ID と失効確認の方法を含める
- 署名鍵を失った場合に既存の成果物をどう扱うか(再署名しない、信頼済みとして
  保持する範囲)を決めておく

### 17.5 Cross Compilation

- プラットフォームは Build / Host / Target の 3 つをプランに持たせる
- ツールチェーンはターゲットごとに用意し、native 向け入力を分離する
- ストアパスにプラットフォームを含める
- `zpkg build --target aarch64-linux` のような指定
- ビルド中にターゲットのバイナリを実行する必要がある場合は QEMU user-mode /
  binfmt を使う。速度が必要な場合はネイティブビルダー
- レシピ側は meson cross file や autotools の `--host` などの指定を持つ
- Bootstrap はまず x86_64 を完成させ、ARM64 は別チェーンとして用意する

### 17.6 /var と永続データ(P1-9)

Immutable Store を採用すると、書き換え可能な状態はすべてストアの外に出る。
その受け皿が `/var` であり、ここを設計しないと「ストアは不変なのに、実際の
システムは動かない」ことになる。

```
/
├── zignos/
│   ├── store/        # 不変
│   ├── profiles/     # 世代・ユーザープロファイル
│   └── sources/
├── etc/              # 宣言生成 + 可変設定(17.3)
├── var/
│   ├── log/          # ログ
│   ├── lib/          # データベース、サービス状態、パッケージ管理情報
│   ├── cache/        # 再生成可能なキャッシュ
│   └── spool/        # メール・印刷などのキュー
├── home/             # ユーザーデータ
└── run/              # 起動ごとに消える実行時状態
```

`/var` に置くもの: ログ、データベース、キャッシュ、サービスの状態、コンテナ
データ、パッケージ管理情報、ユーザーデータ。これらは書き換え可能でなければ
ならない。

**世代のロールバックとアプリケーションデータのロールバックは別問題**として扱う。

- 世代切り替えで戻すのは OS の成果物(カーネル、ライブラリ、サービス定義)だけ
- `/var` と `/home` は切り替えの対象外とし、原則として保持する
- 新しい世代でデータベースのスキーマ移行が行われた場合、古い世代のサービスは
  そのデータを読めない可能性がある。ロールバック時の互換性は保証しない
- 移行が必要なサービスは、移行前のバックアップと旧世代での復旧手順を
  パッケージ側で用意する
- `/var/lib/zignos` にパッケージ管理情報と世代のメタデータを置き、`/var` の
  バックアップ・復元の対象を明示する
- `/var/cache` は再生成可能とみなし、GC とバックアップの対象から外せるようにする

---

## 18. 互換性レイヤー

上流ソフトは FHS と環境変数前提で書かれている。ここが実装量の大部分を占める。

### 18.1 ELF と動的リンク(P1-10)

不変ストアでは、実行ファイルが参照するライブラリのパスが**絶対ストアパス**になる。
例えばアプリケーションが `/zignos/store/abc123-openssl/lib/libssl.so` を参照すると、
OpenSSL を更新しても新しいストアパスが増えるだけで、古いパスはそのまま残る。
したがって、ライブラリ更新のたびにアプリケーションを再ビルドする必要はない
(ABI 互換の範囲)。どのライブラリを使うかは、ELF の参照とシステム世代が決める。

最初から ELF の依存関係と RPATH/RUNPATH を設計対象にする。

- 実行ファイルが参照するライブラリを明示し、必要なライブラリのストアパスを保持する
- ELF の `DT_NEEDED` を検証し、Build Root 内で解決できないライブラリが 1 つでも
  あれば**ビルド時に失敗**させる(実行時にホストのライブラリを読み込ませない)
- `patchelf` で RPATH/RUNPATH を依存ライブラリのストア `lib` に設定する
- PT_INTERP をストアの `ld-linux` に書き換える
- shebang をストアの interpreter に書き換える(長さ超過は wrapper で回避)
- `ld.so.cache` は使わない(ストアパスで解決する)
- 実行時の依存クロージャは ELF の参照から計算し、世代マニフェストに含める

**`DT_NEEDED` だけでは追跡できないもの**がある。`dlopen()` による動的ロード、
NSS、GStreamer プラグイン、Qt プラグイン、KDE の KService / KCM、GIO モジュール、
PAM モジュールなどは、実行ファイルの `DT_NEEDED` に現れない。これらは
「プラグインを提供するパッケージ」と「それを読み込むパッケージ」の関係を
レシピで明示し、実行時依存として閉じる。ラッパーが `QT_PLUGIN_PATH`、
`GST_PLUGIN_PATH`、`GIO_MODULE_DIR` などの環境変数をストアパスで固定する。

とくに ZIGNOS は KDE Plasma を扱うため、Qt プラグイン、KDE サービス、
D-Bus サービス、GStreamer プラグインの統合設計が必要になる。プラグインの
依存が閉じていないと、ビルドは通るが実行時に機能が欠ける(スクリーンキャスト、
日本語入力、通知など)。デスクトップ統合テストを再現性検証とは別に用意する。

### 18.2 環境変数でモジュールを探すソフト

ラッパーで固定する。

- Qt: `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, `QML_IMPORT_PATH`
- GIO/GLib: `GIO_MODULE_DIR`, `GI_TYPELIB_PATH`, `XDG_DATA_DIRS`
- GDK-Pixbuf / Pango / GTK: ローダーと immodules のキャッシュ
- KDE: `XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`

### 18.3 /etc

分類と競合規則は 17.3 を参照する。互換性の観点では次を守る。

- 生成する: passwd / group / shadow(ロック)、nsswitch、PAM、SSL 証明書、
  dconf、フォント、locale、vconsole、hostname、hosts、fstab
- 可変のまま残す: machine-id、SSH ホスト鍵、NetworkManager 接続、ユーザーのホーム
- 生成物は読み取り専用。変更は宣言に書くか Local Override として記録し、
  `zpkg system rebuild` で反映する。黙って上書きしない

### 18.4 OpenRC

- サービス定義はストア内。`/etc/init.d` は世代の symlink 群
- runlevel は宣言から生成。`rc-update` の代わりに構成を編集する
- 停止・起動の順序は activation が旧世代との差分から計算する

### 18.5 カーネルとファームウェア

- カーネル・モジュール・ファームウェアをストアに置く
- `/lib/modules` と `/lib/firmware` は世代への symlink
- `depmod` はビルド時に実行し、結果もストアに入れる
- カーネル、initramfs、ブートローダー設定を世代と対応させる

### 18.6 FHS サンドボックス(例外)

プロプライエタリや FHS 前提のバイナリ向けに、`/usr` 相当の symlink ファームを
持つサンドボックスを提供する。ストアの外側の明示的な例外とし、
通常のパッケージには使わない。

### 18.7 Flatpak

Flatpak は自前のランタイムを持つためストアの外で完結する。現状のまま維持する。

---

## 19. 既存資産の再利用

| 資産 | 使い方 |
|---|---|
| ZPKG(現行) | フロントエンドとして縮小。取得・導入・問い合わせを担当 |
| SAT リゾルバ(`internal/sat`) | ZIGNOS SOLVER の土台として独立 |
| レシピ(`build` スクリプト) | 宣言型レシピへ移行。当面は custom ビルドとして包む |
| bubblewrap サンドボックス | ZIGNOS BUILD の sandbox として拡張 |
| binpkg キャッシュ | ローカル/リモートキャッシュに読み替え |
| チャンネル(stable/testing/unstable) | レシピ集合の不変スナップショットとして維持 |
| 署名 | ストアパス・キャッシュ・第三者ビルドの証明に拡張 |

---

## 20. 移行計画

| 段階 | 内容 | 受け入れ条件 | 目安 |
|---|---|---|---|
| M0 | コンポーネント分割・レシピ形式・CLI の設計確定 | API 境界、レシピ YAML スキーマ、コマンド表 | 2〜3 週間 |
| M1 | ストア + ハッシュ + サンドボックスの PoC | `hello` と `bash` を 2 回ビルドして同一 Output Hash。ネットなし・`/usr` 不可視 | 2〜3 週間 |
| M2 | ソルバの独立 | 既存 SAT を ZIGNOS SOLVER として切り出し、依存グラフと再利用を出力できる | 3〜4 週間 |
| M3 | 宣言型レシピへの移行 | 代表 20 レシピを YAML 化。custom ビルドの逃げ道を検証 | 1 ヶ月 |
| M4 | ツールチェーンのブートストラップ | glibc / gcc / binutils / coreutils / make / pkgconf を空のストアから構築 | 1〜2 ヶ月 |
| M5 | 起動する最小システム | カーネル + OpenRC + eudev で QEMU 起動。世代切替とロールバック | 1〜2 ヶ月 |
| M6 | 宣言的システムと /etc | `system.scm` から /etc・サービス・ユーザーを生成 | 1 ヶ月 |
| M7 | デスクトップ | Qt / KF6 / Plasma をラッパー付きでストア化。Live ISO を世代から生成 | 3〜6 ヶ月 |
| M8 | 全レシピ移行と運用機能 | MENU 化、キャッシュ、GC、署名、ビルド証明書 | 継続 |

M5 までで「動く純粋関数型 ZIGNOS」が見える。M7 が実用の山。

---

## 21. 未解決の課題

### 21.1 P0 設計課題(設計レビュー 2026-12-07)

機能の実現可能性よりも、機能同士を接続したときの整合性を先に固める。

| # | 課題 | 状態 |
|---|---|---|
| P0-1 | Derivation ID とストアパスの循環・依存モデル | 解決(7.2 の 4 ハッシュと一時領域方式) |
| P0-2 | Build / Host / Target の定義不足 | 解決(6 章でプラットフォーム役割と依存種別を分離) |
| P0-3 | ビルドの純粋性と custom スクリプトの矛盾 | 解決(4.1 の 3 レベル) |
| P0-4 | Bootstrap の具体的な依存関係 | 解決(24 章の Bootstrap DAG) |
| P0-5 | システム世代の原子的切り替え方法 | 解決(13.4 の切り替え仕様) |

### 21.2 P1 設計課題(設計レビュー 2026-12-07)

| # | 課題 | 状態 |
|---|---|---|
| P1-1 | outputs の分割だけではパッケージ構成が完成しない | 解決(4.2 の出力定義) |
| P1-2 | ABI とビルドオプションの扱いがない | 解決(6.4 の ABI プロファイル) |
| P1-3 | USE フラグとの互換性が未定義 | 解決(4.3 のパッケージバリアント) |
| P1-4 | 循環依存の扱いがない | 解決(6.3 の依存分類と Bootstrap 出力) |
| P1-5 | 現行レシピの Shell 契約と新レシピ形式の衝突 | 解決(4.4 の 3 タイプ) |
| P1-6 | 現行サンドボックスをそのまま継承できない | 解決(11.3 の Build Root と差分) |
| P1-7 | 現行の再現可能ビルド検証を過大評価しない | 解決(11.5 の 3 レベルと比較対象) |
| P1-8 | /etc の扱いが不足している | 解決(17.3 の 3 分類と Local Override) |
| P1-9 | /var と永続データの扱いがない | 解決(17.6 のレイアウトとロールバック方針) |
| P1-10 | 動的リンクとストアパスの関係が不明 | 解決(18.1 の ELF・RPATH と dlopen 対応) |
| P1-11 | Store GC の安全性が不足 | 解決(17.2 の GC ルートと mark-and-sweep) |
| P1-12 | パッケージ署名とビルド証明書の情報モデルが不十分 | 解決(17.4 の対象別の検証モデル) |
| P1-13 | OpenRC と Finit を同じ抽象化で扱えるとは限らない | 解決(23.1 の能力ベースのサービス定義) |

- **レシピ言語**(5 節)と**設定言語**。決定まで実装を進めない
- Derivation ID と Output Hash の**併用方法**(グラフ計算と early cutoff)
- ソルバと ZPKG の **API 境界**(どこまでソルバが版を決めるか)
- 標準ビルドシステムで表現できないパッケージの **custom ビルドの範囲**
- **第三者ビルド証明書**の形式と検証方法
- **ユーザープロファイル**を入れるか
- **リモートビルダー**とキャッシュの信頼モデル
- **GC の既定**(何世代残すか)
- 既存 zpkg DB からの**移行ツール**

---

## 22. リスク

| リスク | 影響 | 対策 |
|---|---|---|
| 再現性の確保が難しいパッケージ | Output Hash が安定しない | 早期に再現性チェックを CI 化 |
| ストアパス長と shebang 制限 | 一部スクリプトが動かない | wrapper、interpreter の間接化 |
| ディスク使用量 | 世代が増えると肥大 | GC、キャッシュ、ハードリンク |
| 宣言型レシピで表現できない上流 | 移行が止まる | `build.system: custom` の逃げ道 |
| namespaces だけでは不十分な隔離 | 悪意あるレシピの影響 | 追加の権限分離、信頼境界の明示 |
| OpenRC の activation が複雑 | 切替失敗・サービス停止 | 差分ベースの activation と自動ロールバック |
| FHS 前提のデスクトップソフト | 起動しないものが出る | wrapper 自動生成、FHS サンドボックス |
| 移行期間の二重管理 | 現行と新方式の混在 | 新方式は別コマンド・別ツリーで並行開発 |

---

## 23. Init / Kernel / Bootloader と世代の一体管理

ここは通常のパッケージとは少し違う扱いが必要になる。

たとえば Linux Kernel を更新する場合、カーネル本体だけをストアに保存して
終わりではない。次を**一つのシステム世代として管理する**。

- Linux Kernel
- Kernel Modules
- Initramfs
- Firmware
- Bootloader Configuration
- Root Filesystem Configuration

また、OpenRC などの init システムについても、パッケージとして管理しつつ、
サービス設定は宣言的に扱う。

init 自体を特定のものに固定する必要はない。OpenRC でも systemd でも、
同じシステムモデルの中で管理できる設計にしておく。

ただし、サービスの起動順序や状態管理は各 init の仕様に依存するため、
その差異を吸収する**サービス定義レイヤー**が必要になる。

### 23.1 init の候補: OpenRC / Finit

現行の OpenRC に加えて、**Finit** を候補として検討する。

Finit は MIT ライセンスの小さな PID 1 で、次の特徴を持つ。

- サービス監督(落ちたら再起動)、watchdog
- `/etc/finit.conf` と `/etc/finit.d/*.conf` のブロック設定
  (`service` / `task` / `run` / `tty`)
- runlevel (0–9, S) と、条件による順序制御
  (`pid/...`, `net/...`, `service/<name>/ready`)
- readiness 通知(pidfile / systemd / s6)
- cgroup v2 のグループ管理(サービス単位で参加)
- 組み込みの brokerless D-Bus (`initctl`)と `keventd`
- PAM、capabilities、service wrapper、tmpfiles などの実用的な機能

Nix ベースの **Finix** がデスクトップ用途で Finit を採用しており、
小さな PID 1 でデスクトップを動かす実例になっている。

| 観点 | OpenRC | Finit |
|---|---|---|
| 実績 | ZIGNOS 現行。サービススクリプト資産が豊富 | 組み込み〜デスクトップ(Finix) |
| 設定 | `/etc/init.d` + conf.d | `/etc/finit.conf` + `finit.d/*.conf` |
| 監督 | 基本は起動のみ(supervise は別) | PID 1 が監督・再起動 |
| 順序 | depend / need | 条件(`pid/`, `net/`, `service/.../ready`)と runlevel |
| リソース制御 | 外部ツール | cgroup v2 を内蔵 |
| デバイス管理 | udev をサービス起動 | udev をサービス起動、`keventd` も選択肢 |
| ライセンス | BSD | MIT |

ZIGNOS での扱い:

- サービス定義レイヤーが **OpenRC スクリプトと Finit ブロックの両方**を生成できる
  形にし、init の選択を差し替え可能にする
- elogind、D-Bus、polkit、NetworkManager、SDDM は init に依存しないため、
  引き続きパッケージとして導入する
- デバイス管理は **eudev を維持**する(libudev を利用する Mesa / libinput などが
  あるため)。udevd をサービスとして起動する。`keventd` への置き換えは
  libudev 互換の観点から別途検証する
- PID ファイルを持たないデーモンのために、readiness 通知(systemd / s6)の
  有無をレシピ側で確認する
- Finit 5.0 では readiness の既定が変わる予定のため、サービス定義で明示する
- cgroup v2 のグループ管理は、サービスの隔離とサンドボックスの設計に相性が良い

**ただし、OpenRC と Finit を同じ抽象化で扱えるとは限らない**(P1-13)。
init の違いは起動・停止コマンドだけではない。起動順序、依存サービス、監視、
readiness 通知、runlevel、cgroup 管理、再起動ポリシー、マウント管理、シャットダウン
処理がそれぞれ異なる。すべてを共通の抽象化に押し込むと、各 init の独自機能が失われる。

そこでサービス定義レイヤーは「最小公倍数の命令セット」ではなく、
**能力(capability)ベース**にする。

- サービス定義は、必要な能力(監視、readiness、cgroup、再起動、依存順序など)を
  宣言する
- 各 init バックエンドは、自分のネイティブ機能でその能力を実装する
- バックエンドが能力を実装できない場合は、**システム評価時にエラー**にする
  (黙って機能を落とさない)
- init 固有の拡張は名前空間を分けて書けるようにし、共通部分と区別する
- init を切り替える場合は、能力の対応表を確認し、移行が必要なサービスを一覧に出す

つまり「どの init でも同じ設定がそのまま動く」とは約束しない。**宣言から各 init の
設定を生成できる**ことを目標にし、移植性は能力単位で保証する。

現時点では**決定ではなく候補**。OpenRC を維持したまま、サービス定義レイヤーの
出力先として Finit を追加できるかで判断する。

---

## 24. 最も難しい問題: Bootstrap

GCC をソースからビルドするには、C コンパイラ、C++ コンパイラ、GNU Binutils、
GMP、MPFR、MPC、libc、Linux カーネルヘッダが必要になる。では、最初の libc は
何でビルドするのか。最初の Binutils は何でビルドするのか。最初の C コンパイラは
何でビルドするのか。

単に Stage 1〜3 と並べるだけでは、この循環依存は解決できない。
**依存関係を明示した Bootstrap DAG** が必要になる。

```
Trusted Bootstrap Environment
        ├── Bootstrap Binutils
        ├── Bootstrap Headers
        └── Bootstrap Compiler
                │
   Bootstrap Binutils + Bootstrap Headers
                │
                ▼
        Bootstrap libc
                │
                ▼
        Native GCC
                │
                ▼
        Native Binutils
                │
                ▼
        Rebuilt libc
                │
                ▼
        Final Toolchain
                │
                ▼
        Full ZIGNOS Build
```

これは概念図で、実際には GCC の段階的ビルドや、一時的な libc・ヘッダーの
構築順序をさらに分解する必要がある。LLVM/Clang を採用する場合は別の
Bootstrap 経路になる。

最初に対応するツールチェーンは **1 つに絞る**(GCC を想定)。GCC と LLVM の
両方を最初から Bootstrap 対象にすると開発コストが膨らむため、LLVM は後から
別経路として追加する。

Bootstrap Environment を無制限に信頼しないための記録・検証(出所、ハッシュ、
署名、ビルド証明書への記録、独立ビルドによる検証)は前節のとおり。

---

## 25. 純粋性をどこまで追求するか(Purity Model)

「純粋関数型 Linux」と言っても、OS 全体が文字通り副作用なしになるわけではない。
たとえば次の操作は OS として必要。

- ファイルの書き込み
- ネットワーク通信
- ハードウェアへのアクセス
- ユーザー入力
- サービスの起動
- 時刻の取得

そのため、ZIGNOS の純粋性を次のように定義する。

| 層 | 性質 | 意味 |
|---|---|---|
| Package Evaluation | Pure | レシピ評価は宣言的・純粋に行う |
| Build Execution | Isolated | 明示された入力のみを使い、外部への副作用を制限する |
| Package Store | Immutable | 一度生成した成果物は変更しない |
| System Configuration | Declarative | システム状態を宣言から生成する |
| Runtime | Imperative | 実行時の副作用は明確な境界の内側で許可する |

つまり、OS の実行時まで純粋にしようとするのではなく、**ビルドとパッケージ管理の
領域を純粋関数型に近づける**。これが現実的な設計。

---

## 26. 既存ディストリビューションとの差別化

> この節は社内の設計判断用。外向けの文言では他ディストリ名を出さない
> (比較ページの方針に従う)。

| 項目 | Gentoo | GNU Guix | NixOS | ZIGNOS Functional(構想) |
|---|---|---|---|---|
| ソースビルド | ◎ | ◎ | ◎ | ◎ |
| 関数型レシピ | × | ◎ | ◎ | ◎ |
| ビルド隔離 | △ | ◎ | ◎ | ◎ |
| 不変ストア | × | ◎ | ◎ | ◎ |
| 宣言的 OS 管理 | △ | ◎ | ◎ | ◎ |
| 世代管理 | △ | ◎ | ◎ | ◎ |
| 独自ビルドエンジン | Portage | Guix | Nix | ZIGNOS BUILD |
| 独自パッケージ基盤 | Portage | Guix | Nix | ZPKG |

機能を概略化した比較。ビルド隔離や宣言的管理は構成によって差がある。

ただし、Guix と NixOS の機能を組み合わせただけでは、ZIGNOS 独自の技術的価値は
生まれない。ZIGNOS ならではの差別化を目指すなら、次の部分に注力する。

1. **Source-first Architecture** — バイナリ配布に依存せず、ソースからのビルドを
   第一級の機能にする
2. **Independent Build Engine** — Nix や Guix に依存せず、独自のビルドエンジンを
   開発する
3. **Reproducible Build Verification** — 複数の独立した環境でビルドし、成果物の
   一致を検証する
4. **Flexible System Profiles** — 異なるシステム構成を簡単に生成・切り替えできる
   ようにする
5. **Modular Architecture** — init や libc、コンパイラの選択をシステム全体の設計に
   組み込む

とくに 3 番目は、ZIGNOS の技術的な特徴として打ち出せる。

---

## 27. 最終的な提案(位置づけ)

ZIGNOS の方向性を次のように定義する。

```
ZIGNOS
Functional Source-Based Linux
Engineered for Performance. Designed for Independence.

Core Technologies
- ZPKG          — Functional Package Manager
- ZIGNOS MENU   — Declarative Package Repository
- ZIGNOS BUILD  — Isolated Build Engine
- ZIGNOS SOLVER — Dependency Resolution Engine
- ZIGNOS STORE  — Immutable Package Storage
- ZIGNOS SYSTEM — Declarative System Configuration

Core Principles
- Pure Functional Package Evaluation
- Source-First Package Building
- Reproducible Builds
- Immutable Package Storage
- Declarative System Management
- Atomic System Generations
```

---

## 28. 用語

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
| ビルド証明書 | 第三者がビルドした成果物の来歴を示す署名付き情報 |

---

## 付録: 決定の記録

| 日付 | 決定 | 状態 |
|---|---|---|
| 2026-12-07 | 9 原則を採用 | 決定 |
| 2026-12-07 | プロジェクト名を Project Z-Anchor とする | 決定 |
| 2026-12-07 | コンポーネントを SYSTEM / ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS / LINUX SYSTEM に分割 | 決定 |
| 2026-12-07 | ZIGNOS SOLVER を ZPKG から独立させる | 決定 |
| 2026-12-07 | パッケージは宣言型レシピで定義する | 決定 |
| 2026-12-07 | 依存を Build / Host / Target / Runtime の 4 種に分け、Build/Host/Target はプラットフォーム役割として分離 | 決定(P0-2 修正) |
| 2026-12-07 | Derivation ID と Output Hash を分離し、ストアパスは Output Hash | 決定 |
| 2026-12-07 | ストアは `/zignos/store`、プロファイルは `/zignos/profiles` | 決定 |
| 2026-12-07 | キャッシュ既定は無効。利用時は必ず Output Hash で検証 | 決定 |
| 2026-12-07 | チャンネルはレシピ集合の不変スナップショット | 決定 |
| 2026-12-07 | ZIGNOS MENU をパッケージ定義リポジトリとする | 決定 |
| 2026-12-07 | 追加設計項目(Build Plan / GC / /etc / Attestation / Cross)を設計に含める | 決定 |
| 2026-12-07 | Build Plan Format はスキーマ付き JSON を第一候補、CBOR はオプション | 暫定 |
| 2026-12-07 | ハッシュを Source / Recipe / Derivation ID / Output Hash の 4 つに分離 | 決定 |
| 2026-12-07 | ビルドは一時領域で行い、正規化・検証後にストアへ登録する | 決定 |
| 2026-12-07 | Build / Host / Target はプラットフォーム役割、依存は 4 種に分離 | 決定 |
| 2026-12-07 | custom ビルドを Level 1/2/3 に分け、Level 3 は純粋キャッシュに登録しない | 決定 |
| 2026-12-07 | Bootstrap は依存を明示した DAG とし、最初は GCC 系 1 つに絞る | 決定 |
| 2026-12-07 | 世代切り替えはマニフェスト完成・検証・ブート確認・一時設定・最後に切替の順 | 決定 |
| 2026-12-07 | outputs はパスを持つ独立した成果物とし、出力単位の依存を持つ | 決定 |
| 2026-12-07 | パッケージバリアントを第一級とし、オプション値を Derivation ID に含める | 決定 |
| 2026-12-07 | ABI プロファイルと ABI 識別子を Derivation ID に含める | 決定 |
| 2026-12-07 | 依存を通常/ブートストラップ/循環/任意/実行時の 5 種に分類し、循環は一時 Bootstrap 出力で解く | 決定 |
| 2026-12-07 | レシピは Legacy / Declarative / Restricted Custom の 3 タイプを並行、Legacy は純粋保証外 | 決定 |
| 2026-12-07 | Build Root には SOLVER が決めた依存のみを入れる | 決定 |
| 2026-12-07 | 再現性検証は Local / Independent / Bootstrap の 3 レベル、比較対象を明文化 | 決定 |
| 2026-12-07 | /etc を Declarative / Mutable / Runtime State の 3 分類、Local Override を記録 | 決定 |
| 2026-12-07 | /var と /home は世代切り替えの対象外、OS とデータのロールバックを分離 | 決定 |
| 2026-12-07 | ELF は絶対ストアパス + RPATH、Build Root 内で DT_NEEDED を検証、dlopen 系はレシピで明示 | 決定 |
| 2026-12-07 | GC は GC ルートからの mark-and-sweep、更新・ビルドとロックで排他 | 決定 |
| 2026-12-07 | 署名は対象ごとに分離し、署名だけでビルドの正しさを保証しない | 決定 |
| 2026-12-07 | サービス定義は能力ベース、バックエンド未実装の能力は評価エラー | 決定 |
| 2026-12-07 | init の候補に Finit を追加(OpenRC と併記) | 検討中 |
| 2026-12-07 | システム構成は `/etc/zignos/system.scm`(Scheme 風) | 暫定 |
| — | レシピ言語(Guile / Nix / Dhall / 独自 DSL) | **未決定** |
| — | 設定言語 | **未決定** |
