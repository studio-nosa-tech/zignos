# Project Z-Anchor — 純粋関数型 ZIGNOS 設計(検討中)

この設計構想を **Project Z-Anchor** と呼ぶ。

ステータス: **計画段階**(2026-12-07)。実装は未着手。init は Finit を採用(OpenRC は見送り)。レシピ言語は Nix 風の独自 DSL に決定。設定言語は未決定。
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

- systemd への移行(Finit を採用し、OpenRC は見送る)
- Nix / Guix との互換(考え方は借りるが、形式は ZIGNOS 独自)
- マルチユーザーのプロファイル管理は初期段階では限定的に扱う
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
レシピは 5 章で決めた Nix 風の独自 DSL で書く。

```
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:SOURCE_HASH";
  };

  build = {
    system = "cmake";          # cmake / meson / autotools / cargo / custom
    purity = "strict";         # strict (Level 1/2) / relaxed (Level 3)
    compiler = "gcc";
    flags = [
      "-DCMAKE_BUILD_TYPE=Release"
      "-DBUILD_SHARED_LIBS=ON"
    ];
  };

  platforms = {
    build = "x86_64-linux";    # ビルドを実行するマシン
    host = "x86_64-linux";     # 生成物が動作するマシン
    target = "x86_64-linux";   # コード生成の対象(ツールチェーンのみ)
  };

  dependencies = {
    depsBuildBuild = [];
    nativeBuildInputs = [ "cmake" "ninja" ];
    depsBuildTarget = [];
    depsHostHost = [];
    buildInputs = [ "glibc" ];
    depsTargetTarget = [];
    runtime = [ "glibc" ];
  };

  outputs = {
    runtime = { paths = [ "lib/libz.so*" ]; };
    development = {
      paths = [ "include/**" "lib/pkgconfig/**" "lib/cmake/**" ];
    };
    static = { paths = [ "lib/libz.a" ]; };
    documentation = { paths = [ "share/doc/**" ]; };
  };

  environment = {
    network = false;
    writablePaths = [ "build" ];
  };
}
```

- `build.system` が標準的なビルドシステムを選ぶ
- `build.flags` はビルドフラグ。USE 相当はここに展開した形で固定する
- `outputs` は分割出力(bin / lib / dev / doc)
- `environment` はサンドボックスの宣言。`network = false` が既定
- 例外的な処理が必要なパッケージは `build.system = "custom"` とし、
  隔離されたスクリプトを併記する(逃げ道は残すが、中心は宣言型)
- 純粋性のレベルは 4.1 で定義する

以下、構造を説明するための断片は YAML 風に書くことがあるが、実際のレシピは
5 章の DSL で書く。YAML は Build Plan やメタデータの表現には使う。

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

Nix の複数出力の設計を参考に、次を追加する。

- **ソースからビルドすると全出力が生成される**。キャッシュ・GC・導入は出力単位で
  扱えるが、ビルドは 1 回で済む
- `outputsToInstall` を定義し、パッケージ名だけを指定したときに導入する出力を
  決める(既定は `bin`、`out`、`man`)
- **binaries-first**: 実行ファイルは最初の出力(`bin`)に入れる。glibc のように
  ライブラリを先にしたい例だけ例外にする
- ビルド入力として参照されたときは `development` 出力を優先し、なければ最初の
  出力を使う
- 複数の出力を 1 つのパスにまとめたい場合は `symlinkJoin` 相当を用意する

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
| Declarative Recipe | Z-Anchor 標準(Nix 風 DSL) |
| Restricted Custom Recipe | 特殊なビルド処理 |

Legacy Recipe は **Z-Anchor の純粋ビルド保証の対象外**とする。移行期間を設け、
パッケージごとに宣言型レシピへ移行する。重要なのは、既存の Shell レシピを
新方式の純粋性が保証されているかのように扱わないこと。Legacy は Legacy として
明示する。Declarative Recipe の言語は 5 章で決定した。

### 4.5 セキュリティ更新と graft(限定採用)

Guix の graft を参考に、セキュリティ更新だけを高速に配布する仕組みを限定採用
する。graft は、依存パッケージを再ビルドせずに、既存の成果物が参照する
ライブラリのストアパスを修正版へ置き換える。

```yaml
# openssl の修正版
name: openssl
version: 3.5.2
revision: 2
replacement: openssl-fixed

# 利用側は変更しない
```

- `replacement` を宣言したパッケージは、`zpkg upgrade --security` で graft 版が
  選ばれる
- graft は既存のストアパスを変更せず、**新しい graft 成果物**を作る。元の成果物は
  残る
- graft 版の Derivation ID は「元の成果物 + 置換パッケージ + 変換」を含む
- 共有ライブラリの graft は、同じ SONAME で ABI 互換であることを必須にする
- パッケージ名とバージョンの長さが同じであること(参照の書き換えのため)
- 適用した graft は世代マニフェストに記録し、`zpkg system describe` で表示する
- `--no-grafts` で graft を無効にし、純粋な再ビルドを検証できる
- `zpkg challenge --no-grafts` で、graft なしの Output Hash を比較する
- graft は**セキュリティ更新に限定**し、通常のバージョンアップには使わない

graft は純粋性を完全には保たない。そのため、graft 版は通常のキャッシュとは
別に記録し、再現性の検証では「graft なし」を正とする。

---

## 5. レシピ言語: Nix を参考にした独自 DSL(2026-12-07 決定)

レシピ言語は **Nix を参考にした独自 DSL** を採用する。Nix 言語そのものではなく、
YAML / TOML でもない。設定言語は別途検討する。

### 5.1 なぜ独自 DSL か

- Nix の表現力(属性集合、関数、`let`、条件、文字列補間、リスト、マージ)は
  パッケージ定義に十分で、実績がある
- 一方、Nix 言語は Nixpkgs のモジュール fixpoint と密結合しており、
  エラーメッセージ、遅延評価、評価コストに難がある。Z-Anchor は**レシピ専用の
  小さな言語**にして、スキーマ検証・ソース位置付きエラー・評価キャッシュ・
  フォーマッタ/LSP を自前で提供する
- 依存はパッケージ名と制約の文字列で書き、Nix のようにパッケージ集合全体を
  評価しない。解決は SOLVER の責務にする
- Guile Scheme は強力だが学習コストと評価速度の負担が大きい。Dhall は total で
  安全だが、パッケージ記述に必要な再帰・条件・関数には窮屈。YAML は条件と
  関数を表現できない

### 5.2 言語の範囲

値:

- `null`、`bool`、`int`、`string`、`path`、`list`、`attrset`、`function`

式:

- リテラル、リスト、属性集合、文字列補間 `${...}`
- `let ... in`、`if ... then ... else`
- 関数抽象(`x: ...`)と適用、`inherit`
- 属性の参照(`a.b`)、`?` による存在確認
- `//` による浅いマージ、`++` によるリスト連結
- `import ./path.nix`(レシピツリー内の純粋な読み込み)

組み込み関数:

- `map`、`filter`、`concatMap`、`length`、`toString`、`hasAttr`、`getAttr`
- これらは純粋で、外部 IO を持たない

**禁止するもの**:

- ネットワークアクセス、プロセス実行、環境変数の読み取り、現在時刻の取得
- `fetchTarball` のような評価時の取得。ソースは `source` 宣言で取得する
- グローバルな fixpoint(`rec` の相互参照)。無限再帰を防ぐため、属性の参照は
  静的な依存グラフとして検査する
- `import <nixpkgs>` のような外部パッケージ集合の参照

評価:

- 純粋・決定的。属性単位の遅延評価を採用するが、相互参照は禁止する
- 評価結果は正規化された JSON に変換し、Recipe Hash を計算する
- 評価器のバージョンを Recipe Hash に含める
- 評価の深さ・時間・メモリに上限を設ける

### 5.3 レシピの形

レシピは `package { ... }` で包み、スキーマで検証する。必須フィールドが
欠けていれば、評価前にソース位置付きでエラーにする。

```
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:...";
  };

  build = {
    system = "cmake";
    flags = [ "-DBUILD_SHARED_LIBS=ON" ];
  };

  dependencies = {
    nativeBuildInputs = [ "cmake" "ninja" ];
    buildInputs = [ "glibc" ];
    runtime = [ "glibc" ];
  };

  options = {
    shared = true;
  };

  outputs = {
    runtime = { paths = [ "lib/libz.so*" ]; };
    development = { paths = [ "include/**" "lib/pkgconfig/**" ]; };
  };

  purity = "strict";
}
```

`let` と `if` で共通部分をまとめられる。

```
let
  base = [ "glibc" ];
in package {
  name = "example";
  version = "1.0";

  dependencies = {
    buildInputs = base ++ (if options.ssl then [ "openssl" ] else []);
  };
}
```

上書きは `//` と関数で明示的に行う。NixOS のモジュール fixpoint のような
暗黙のマージはしない。

```
let
  base = import ./base/zlib.nix;
in base // {
  options.shared = false;
}
```

### 5.4 Nix 言語との違い

| 項目 | Nix Language | ZIGNOS DSL |
|---|---|---|
| パッケージ集合 | Nixpkgs 全体を評価 | レシピツリーと SOLVER が解決 |
| モジュール | fixpoint のモジュールシステム | 採用しない。明示的なマージと関数 |
| IO | `fetchTarball` などの組み込み | 評価時 IO なし。ソースは宣言 |
| 型 | 動的 | レシピスキーマで検証 |
| エラー | トレース | ソース位置付きのスキーマエラー |
| 遅延 | 言語全体 | 属性単位。相互参照は禁止 |
| 互換性 | Nix 言語 | Nix 風だが非互換。`import <nixpkgs>` は不可 |

### 5.5 実装と移行

- パーサと評価器は zpkg と同じ Go で実装する(第一候補)
- `zpkg eval <recipe>` で正規化 JSON を出力し、`zpkg fmt` / `zpkg lint` を用意する
- 既存の Shell レシピは Legacy として並行サポートし、パッケージごとに DSL へ移行する
- `build.system = "custom"` の Restricted Custom は DSL の中から隔離スクリプトを
  参照する。Level 3 は純粋キャッシュに登録しない
- 設定言語は DSL の構文を再利用する候補だが、レコード + サービス拡張の設計を
  優先し、言語の決定は別に行う

### 5.6 未決定の細部

- 正確な文法(セミコロン、リストの区切り、コメント)
- `rec` を許可するか、`with` を許可するか
- 型注釈をどこまで導入するか
- 設定言語に同じ構文を使うか

言語の**方針**は決定したが、文法の詳細は M0 で確定する。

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

### 6.2 依存関係の 9 種類(2026-12-07 の研究による改訂)

NixOS(Nixpkgs)のクロスコンパイル設計を調査した結果、Build / Host / Target の
3 つの役割に対して、依存を **「依存が実行されるプラットフォーム」と「依存が
コードを生成する対象」の 2 軸**で分類する必要があることが分かった。以前の
4 分類(Build / Host / Target / Runtime)では、ツールチェーンの
`build→host` と `build→target` を区別できず、クロスコンパイルで破綻する。

依存 `d` の型を `deps<d の host><d の target>` と書く。`*` は「コードを
生成しない(ライブラリ・ツール)」を表す。

| 型 | d の host | d の target | 例 |
|---|---|---|---|
| `build→*` | build | なし | ビルド時に実行するネイティブツール(cmake) |
| `build→build` | build | build | ビルド用の初期コンパイラ |
| `build→host` | build | host | クロスコンパイラ(ビルドで実行し host 用コードを出す) |
| `build→target` | build | target | target 用ランタイムを生成するツール |
| `host→*` | host | なし | host 用にリンクするライブラリ(glibc、zlib) |
| `host→host` | host | host | コンパイラのマクロ処理用ライブラリ |
| `host→target` | host | target | アセンブラなど、host で動き target 用コードを出す |
| `target→*` | target | なし | target 用ランタイムライブラリ |
| `target→target` | target | target | target 用 JIT など |

実用上は次の 6 つのリストと実行時依存で足りる。Nixpkgs の名前を参考に、
レシピでは読みやすい別名を用意する。

| レシピのフィールド | 型 | 意味 |
|---|---|---|
| `depsBuildBuild` | `build→build` | ビルド用のビルドツール |
| `nativeBuildInputs` | `build→host` | ビルド時に実行するツール(旧 Build Dependency) |
| `depsBuildTarget` | `build→target` | target 用コードを出すビルドツール(ツールチェーンのみ) |
| `depsHostHost` | `host→host` | host 上で動くメタプログラミング用 |
| `buildInputs` | `host→*` | 生成物にリンクするライブラリ(旧 Host Dependency) |
| `depsTargetTarget` | `target→target` | target 用のツール(ツールチェーンのみ) |
| `runtime` | `host→*` / `target→*` | 実行時に必要な依存 |

```yaml
platforms:
  build: x86_64-linux
  host: aarch64-linux
  target: aarch64-linux     # ツールチェーンのみ

dependencies:
  depsBuildBuild: []
  nativeBuildInputs: [cmake, ninja, pkgconf]
  depsBuildTarget: []
  depsHostHost: []
  buildInputs: [glibc, zlib]
  depsTargetTarget: []
  runtime: [zlib]
```

**Runtime 依存は「実行時に必要な依存」であり、ビルド時のリンク用とは別に
記録する。** 動的リンクの参照(18.1)から計算できるが、`dlopen` するプラグイン
などはレシピで明示する。`buildInputs` はビルド時のリンクにも実行時にも使われる
ため、Runtime と重複してよい。

**伝播依存(propagated)** も限定的に導入する。C/C++ のヘッダが別ライブラリの
ヘッダを要求する場合や、pkg-config の `Requires`、Python/Perl/Guile のように
実行時検索パスを持たない言語で必要になる。伝播は依存を暗黙に広げるため、
レシピで明示し、`zpkg explain` で伝播元を表示する。

**Strict Deps**: 新しいレシピは宣言漏れをビルド時にエラーにする。Legacy
レシピは `strictDeps = false` で移行し、警告を出す。ツールチェーンと
クロスコンパイルの監査で、`build→host` と `build→target` の取り違えを検出する。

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

### 7.2 ハッシュとアドレス方式

単純にソースコードの SHA-256 を使うだけでは不十分。同じ zlib のソースでも
コンパイラが違えば出力は変わる可能性がある。ハッシュを 4 つに分ける。

| ID | 対象 |
|---|---|
| Source Hash | ソースアーカイブ・パッチ(固定出力) |
| Recipe Hash | レシピと評価結果(USE・条件を評価した後) |
| Derivation ID | すべてのビルド入力の識別 |
| Output Hash | 実際の成果物の内容(検証・証明書用) |

`Derivation ID` は次を入力にする。

```
Derivation ID = Hash(
    Source Hash,
    Recipe Hash,
    Dependencies,        # 依存のストアパス(内容アドレスなら Output Hash)
    Toolchain,           # コンパイラ・リンカ・libc のストアパス
    BuildFlags,          # 評価後の configure 引数
    Platforms,           # build / host / target
    Options,             # パッケージバリアント(USE 相当)
    ABI,                 # ABI プロファイルと ABI 識別子
    Env,                 # 明示された環境変数
    Evaluator            # レシピ評価器のバージョン
)
```

#### アドレス方式(2026-12-07 の研究による改訂)

NixOS と Guix の調査から、ストアパスの決め方には 3 方式があり、**既定を
入力アドレス方式に改める**。以前の設計は Output Hash からストアパスを決める
内容アドレス方式だけを前提にしていたが、これは Nix の content-addressed
derivations と同じであり、自己参照の書き換えに制約がある。

| 方式 | ストアパス | 用途 | 備考 |
|---|---|---|---|
| Fixed-output | Source Hash(正規化アーカイブ) | ソース取得 | ビルド前に確定。ネットワーク許可 |
| Input-addressed(既定) | `Hash(Derivation ID, output name)` | 通常のビルド | ビルド前に確定。自己参照の書き換え不要 |
| Content-addressed(任意) | Output Hash | 重複排除・早期切断 | 自己参照の書き換えが必要。実験的 |

**入力アドレス方式**では、ストアパスは Derivation ID から決まり、ビルド前に
確定する。成果物が自分のパスを埋め込んでも循環しないため、プレースホルダの
書き換えが不要になる。同じ入力からは同じパスが得られ、キャッシュ照合は
Derivation ID で行い、Output Hash で内容を検証する。Nix と Guix が採用して
いる実績のある方式である。欠点は、異なる派生から同一内容が得られても別パスに
なることと、出力が変わらない場合の早期切断ができないこと。

**内容アドレス方式**は、Output Hash からストアパスを決める。同一内容が同一
パスになり、重複排除と早期切断が可能になる。一方、出力に自分の最終パスが
埋め込まれると循環するため、一時領域でビルドし、正規化して Output Hash を
計算し、プレースホルダを最終パスへ書き換える必要がある。Nix RFC 62 と同様に
**テキストとして発見できる自己参照だけ**を扱い、JAR・zip・バイナリブロブなど
非テキストの自己参照を含むパッケージは入力アドレス方式にフォールバックする。
レシピで `addressing: content` を指定した場合だけ有効にし、既定にはしない。

**Output Hash は常に記録する。** 入力アドレス方式でも、`.zignos-meta`、
ビルド証明書、キャッシュの検証、`zpkg verify`、`zpkg challenge` で使う。
Output Hash はビルド前には確定しない。Derivation ID と混同しないこと。

#### ハッシュ対象の境界

**出力に影響しうるものはすべて入力に含める。出力に影響してはいけないものは
固定する。** これが境界の規則になる。

含めるもの:

- コンパイラ・リンカ・libc の**ストアパス**(バージョン文字列ではない)。
  同じ GCC 15 でもビルド構成が違えば出力は変わるため、ツールチェーンの
  ストアパスを入力にする
- 依存パッケージのストアパス(推移的クロージャではなく直接入力)
- 評価後のビルドフラグ、環境変数、プラットフォーム
- レシピ評価器のバージョン

固定するもの(出力に影響させない):

- 並列ビルド数(`-j`)、壁時計時刻、ホスト名、ロケール、TZ
- ファイルシステムの挙動、umask
- CPU の機能(`-march=native` は禁止。必要なら明示的な入力にする)

#### 参照の記録

ビルド後の成果物を走査し、含まれるストアパスを **Reference Set** として記録する。
実行時クロージャは Output と Reference Set から計算する。ELF の `DT_NEEDED`
だけでなく、スクリプト・設定ファイル・バイナリ内の文字列も走査する。参照の
記録は GC の到達可能性と、キャッシュからの取り込み時の整合性検査に使う。

- 入力アドレス方式: ストアパスは Derivation ID から決まり、Reference Set は
  ビルド後に記録する
- 内容アドレス方式: 自己参照を除いた内容から Output Hash を計算し、Reference
  Set をメタデータに持つ。参照が内容に埋め込まれる場合はハッシュの対象に含める
- Fixed-output: 参照を持たない(ソース取得のみ)

#### 入力アドレス方式の登録手順

1. Derivation ID と出力名からストアパスを計算する(ビルド前)
2. `/zignos/build/<derivation-id>/` でビルドする
3. 出力を正規化し、Output Hash と Reference Set を計算する
4. ストアパスへ移動し、読み取り専用にする
5. `.zignos-meta` に Output Hash、Reference Set、Derivation ID、証明書を記録する

内容アドレス方式の場合は、手順 1 の代わりに一時的な作業パスを使い、手順 3 の
後に Output Hash から最終パスを決めて書き換える。

### 7.3 不変性と GC

- 登録時に読み取り専用にする(`chmod -R a-w`、可能なら ro マウント)
- 削除は `zpkg gc` のみ。profiles / generations / gc-roots から到達可能な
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
Derivation ID ──→ Store Path(入力アドレス)
  │
  ▼
Local Cache
  ├── Found  → Verify Output Hash → Use
  └── Missing
        │
        ▼
   Remote Cache
        ├── Found  → Verify Signature + Output Hash → Use
        └── Missing
              │
              ▼
        Source Build
              │
              ▼
        Output Hash + Reference Set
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

キャッシュの照合は Derivation ID で行い、取得後に Output Hash を再計算して
内容を検証する。Derivation ID が一致しても成果物が一致するとは限らないため、
内容の検証を省略しない。`zpkg challenge` は複数のキャッシュとローカルビルドの
Output Hash を比較し、非決定的なビルドや改ざんされたキャッシュを検出する。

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

### 11.6 デーモンとビルド用ユーザー(2026-12-07 の研究による追加)

NixOS と Guix は、ストアへの書き込みとビルドを**特権デーモン**に集約し、
ビルドを**専用のビルド用ユーザー**で実行する。これにより、ビルドプロセスが
ストアを直接改ざんしたり、他のビルドと干渉したりすることを防ぐ。Z-Anchor も
このモデルを採用する。

```
zignos-daemon (root または専用ユーザー)
  ├── ストアの読み書き・GC・登録
  ├── ビルド用ユーザー(zignosbuild グループ)でビルドを実行
  ├── Unix ソケットでクライアントと RPC
  └── 同時ビルド数・CPU・メモリ・時間の制限
```

- ストアは root 所有。ビルド用ユーザーはストアに直接書き込めない
- ビルド用ユーザーは複数用意し、同時ビルドごとに別 UID を使う
- ビルドは Build Root(11.3)だけを見せ、ホストの `/usr` と `/etc` を見せない
- ネットワークは既定で遮断し、Fixed-output(ソース取得)だけ許可する
- ビルドの出力はデーモンが検証してからストアへ登録する
- 失敗したビルドのログと作業ディレクトリを保持する `--keep-failed`
- `max-jobs`、`cores`、`max-silent-time`、`timeout` をデーモンとクライアントの
  両方で設定できる
- ビルド中のストアパスは一時ルートとして GC から保護する
- rootless モード(非特権デーモン + user namespace)も用意する。ただしストアの
  所有が変わるため、システム全体のインストールでは root デーモンを既定にする

デーモンの RPC は最初は Unix ソケットの小さなプロトコルにする。リモートビルダー
(SSH)は後から追加し、ストアの export/import は署名付きアーカイブ(17.4)を使う。

---

## 12. ZIGNOS SYSTEM(宣言的システム管理)

OS 全体を 1 つの `operating-system` レコードで定義する。Guix の
`operating-system` と NixOS のモジュールシステムを研究した結果、**レコード +
サービス拡張**を採用し、NixOS 型のグローバルな fixpoint モジュールシステムは
採用しない。理由は 26.6 に書く。

```scheme
(operating-system
  (host-name "zignos-machine")
  (state-version "2026.12")

  (kernel
    (package linux)
    (arguments '("quiet" "zignos.lang=ja")))

  (init (type 'finit))

  (bootloader
    (type 'grub)
    (targets '("/boot"))
    (timeout 5)
    (configuration-limit 20))

  (file-systems ...)
  (swap-devices ...)

  (users
    (user
      (name "suiren")
      (groups '("wheel" "video" "audio"))))
  (groups ...)

  (locale "ja_JP.UTF-8")
  (timezone "Asia/Tokyo")
  (keyboard-layout "jp")

  (packages
    (cons* zsh git vim mesa firefox
           %base-packages))

  (services
    (cons* (service openssh-service-type
                    (openssh-configuration
                      (port-number 22)))
           %base-services)))
```

これは構想を示す疑似コードであり、最終的な構文は未決定。設定言語は
Scheme 風レコードを第一候補とするが、決定までは実装しない。

### 12.1 レコードのフィールド

Guix の `operating-system` を参考に、次のフィールドを持つ。

| フィールド | 内容 |
|---|---|
| `host-name` | ホスト名 |
| `state-version` | 状態(データ)のバージョン。パッケージ版とは別 |
| `kernel` | カーネルパッケージと引数 |
| `init` | Finit(2026-12-07 決定) |
| `bootloader` | 種類・targets・timeout・保持世代数 |
| `file-systems` / `swap-devices` / `mapped-devices` | マウントと暗号化 |
| `users` / `groups` | 宣言的アカウント |
| `locale` / `timezone` / `keyboard-layout` | ロケール・時刻・キーボード |
| `packages` | システムプロファイルに入れるパッケージ |
| `services` | サービスのリスト |
| `firmware` / `initrd-modules` | ファームウェアと initramfs |
| `pam-services` / `privileged-programs` / `sudoers` | 認証と特権 |
| `name-service-switch` | NSS の設定 |
| `channels` | 使用するレシピチャンネル(15 章) |

`%base-packages` と `%base-services` を用意し、利用者は差分だけを書く。
必須フィールドが欠けていれば評価時にエラーにする。既定値は明示し、
`zpkg system describe` で実際の値を確認できるようにする。

### 12.2 サービス拡張

サービスは「型 + 設定値」のレコードにする。サービス型は他のサービス型を
**拡張(extend)** できる。例えば SSH サービスは Finit の起動定義、
アカウント、`/etc` の設定ファイル、ファイアウォールの許可をそれぞれ別の
サービス型に提供する。udev サービスはデバイスルールのリストを `compose` で
連結し、各パッケージがルールを追加できる。

- `service-type`: 名前、拡張先、`compose`、`extend`、既定値
- `service`: 型と設定値の組
- `simple-service`: 既存サービスに値を 1 つ追加する簡易形
- `modify-services`: `%base-services` の一部だけを書き換える

これは Guix の service extension と同じモデルで、NixOS のモジュールシステムより
小さく、エラーメッセージを追いやすい。サービス型のバックエンドは Finit を
第一級にし、23.1 の能力ベースで実装する。将来別の init を追加する場合も、
能力を実装できなければ評価エラーにする。

### 12.3 activation

`/etc` の生成、ユーザーとグループの作成、`/var` の準備、`/bin/sh` などの
特殊ファイル、サービスの再起動要求は **activation** としてまとめる。

- activation は順序付きのスニペットで、`deps` で依存を宣言する
- 起動時とシステム切り替え時に実行する
- `supports-dry-activation` を付けたスニペットは `--dry-activate` でも実行し、
  変更内容だけを表示する
- 実際の変更は冪等にする(何度実行しても同じ結果)
- サービスの起動・停止は activation ではなく、サービスバックエンドの差分適用で行う

### 12.4 システム成果物

`operating-system` から、次のものを含む **システム成果物**を 1 つのストアパスに
生成する。

```
/zignos/store/<hash>-system/
├── activate              # activation スクリプト
├── boot                  # 起動時の処理
├── etc/                  # 生成された /etc ツリー
├── profile/              # システムプロファイル(bin, lib, share)
├── kernel                # カーネル
├── initrd                # initramfs
├── configuration.scm     # 入力になった設定
└── channels.lock         # 入力になったチャンネル
```

`/run/current-system` はこの成果物を指す。`configuration.scm` と
`channels.lock` を残すことで、同じシステムを後から再現できる(provenance)。
`zpkg system describe` はこの情報を表示する。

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

### 13.1 世代の構造

```
/zignos/profiles/
├── system -> system-3-link
├── system-1-link -> /zignos/store/<hash>-system
├── system-2-link -> /zignos/store/<hash>-system
└── system-3-link -> /zignos/store/<hash>-system
```

世代番号は単調増加し、削除しても再利用しない。各世代は次のマニフェストを持つ。

```json
{
  "generation": 3,
  "system": "/zignos/store/<hash>-system",
  "kernel": "/zignos/store/<hash>-linux/bzImage",
  "initrd": "/zignos/store/<hash>-initrd/initrd",
  "bootloader_entry": "zignos-2026.12.07-generation-3",
  "configuration": "configuration.scm",
  "channels": "channels.lock",
  "state_version": "2026.12",
  "grafts": [],
  "created": "2026-12-07T12:00:00Z"
}
```

ブートローダーには現在の世代と過去の世代のエントリを書く。過去の世代は
サブメニューにまとめ、`configuration-limit`(既定 20)を超えた古いエントリは
削除する。世代を削除したら、ブートローダー設定も再生成する。

### 13.2 切り替えモード

NixOS の `switch` / `boot` / `test` / `dry-activate` と Guix の
`reconfigure` / `switch-generation` を参考に、次のモードを用意する。

| モード | ブートローダー | 実行中のシステム | 用途 |
|---|---|---|---|
| `zpkg system build` | 変更しない | 変更しない | 成果物だけ作る |
| `zpkg system boot` | 次の起動に設定 | 変更しない | 再起動して切り替える(安全) |
| `zpkg system switch` | 次の起動に設定 | activation + サービス差分 | 今すぐ切り替える |
| `zpkg system test` | 変更しない | activation + サービス差分 | 試すだけ |
| `zpkg system dry-activate` | 変更しない | 変更内容を表示 | 事前確認 |
| `zpkg system rollback` | 前の世代を既定に | 必要なら live 切り替え | 戻す |

`switch` はブートローダーを先に更新し、`/zignos/store` を同期してから
実行中のシステムを切り替える。`boot` は実行中のシステムを変更しないため、
カーネル更新や失敗が怖いときに使う。Guix の `switch-generation` が
「プロファイルとブートローダーだけ切り替え、再起動が必要」なのに対し、
Z-Anchor はデスクトップ用途のために `switch` の live 適用も提供する。

### 13.3 サービスの差分適用

`switch` / `test` では、現在のサービス状態と新しい世代のサービス定義を比較し、
必要な操作だけを行う。NixOS の unit handling を参考に、サービス定義に次の
フラグを持たせる。

| フラグ | 意味 |
|---|---|
| `reload-if-changed` | 定義が変わったら reload する |
| `restart-if-changed` | 定義が変わったら restart する |
| `stop-if-changed` | 変更時は stop → start する(既定) |
| `reload-triggers` | このファイルが変わったら reload する |
| `restart-triggers` | このファイルが変わったら restart する |

- 新しく追加されたサービスは start する
- 削除されたサービスは stop する
- 定義が同じサービスは触らない
- 依存するサービスが再起動されたら、依存側も必要に応じて再起動する
- 起動順序が早いサービス(sysinit 相当)は、通常のサービスより先に再起動する
- 失敗したサービスは一覧表示し、全体の切り替えを失敗扱いにしない(ロールバックは明示)

Finit では `initctl status` の JSON を現在状態として読み、変更されたサービスに
`initctl start` / `stop` / `restart` / `reload` を発行する。`initctl` はコマンド
完了まで待つため、activation の順序を保証しやすい。

実行順序は、削除・停止 → activation → reload → restart → start とする。
`dry-activate` は同じ差分計算だけを行い、実行はしない。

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

### 13.5 状態バージョンとデータ移行

`state-version` はパッケージの版ではなく、**永続データの形式**の版である。
サービスは `state-version` を見てデータ移行を行う。アップグレードで移行した
データは、古い世代のサービスが読めない可能性がある。

- 世代のロールバックは OS の成果物だけを戻し、`/var` と `/home` は戻さない
- データ移行を行うサービスは、移行前のバックアップと旧世代での復旧手順を用意する
- `state-version` を上げる変更は、`zpkg system switch` の前に警告する
- データベースなどは、サービスごとにバックアップと移行のフックを持つ

`zpkg system describe` は、現在の世代の `configuration.scm`、`channels.lock`、
`state-version`、適用された graft を表示する。`zpkg system rebuild
--from-generation N` で、過去の世代と同じ入力から再構築できる。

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

### 15.1 チャンネルロックと来歴

Nix flakes の `flake.lock` と Guix の `channels.scm` / `guix describe` を参考に、
システムの入力チャンネルを `channels.lock` に固定する。

```json
{
  "schema": "zignos.channels/1",
  "channels": [
    {
      "name": "stable",
      "url": "https://github.com/studio-nosa-tech/zignos-recipes",
      "commit": "<40-hex>",
      "tree_hash": "<sha256>",
      "introduction": {
        "commit": "<最初の署名済みコミット>",
        "key": "<Ed25519 公開鍵>"
      }
    }
  ]
}
```

- `zpkg sync` はチャンネルを取得し、`channels.lock` を更新する
- `zpkg sync --lock` はロックに固定されたコミットだけを取得する
- `zpkg system rebuild --from-lock` はロックから同じレシピ集合を再現する
- `zpkg describe` は現在のチャンネル・コミット・ツリーハッシュを表示する
- `zpkg time-machine --lock <file>` は過去のロックでコマンドを実行する
- レシピツリーはコミットごとに署名し、`introduction` の鍵で検証する
- チャンネルをまたぐ移動は、依存と ABI の再計算を伴うため、明示的な操作にする

`channels.lock` と `configuration.scm` はシステム成果物に含め、`/run/current-system`
から参照できるようにする(12.4)。これが Z-Anchor の来歴(provenance)になる。

### 15.2 チャンネルの認証

- レシピツリーの各コミットに署名を付ける(既存の `sign-recipes.sh` を拡張)
- チャンネルの最初の署名済みコミットと公開鍵を `introduction` として配布する
- `zpkg channel authorize <introduction>` で信頼の起点を登録する
- 未知のチャンネルは、`introduction` が信頼済みでない限り拒否する
- 鍵のローテーションは、旧鍵で署名した移行コミットで行う
- 署名がないチャンネルは開発用としてのみ許可し、システムには使わない

---

## 16. ZPKG のコマンド設計

ユーザーから見た操作は、なるべくシンプルにする。内部は複雑な関数型
ビルドシステムでも、普段の操作は簡単であるべき。

日常操作:

| コマンド | 機能 |
|---|---|
| `zpkg build` | パッケージをビルド |
| `zpkg install` | パッケージをシステムに追加 |
| `zpkg remove` | パッケージを構成から除外 |
| `zpkg sync` | MENU の定義を取得(`--lock` で固定) |
| `zpkg pull` | レシピと zpkg 自体を更新 |
| `zpkg upgrade` | システム全体を更新 |
| `zpkg search` | パッケージ検索 |
| `zpkg info` | パッケージ情報 |
| `zpkg dependencies` | 依存関係表示 |
| `zpkg graph` | ビルドグラフ表示 |
| `zpkg explain` | 依存・選択理由の説明 |
| `zpkg verify` | 成果物の検証 |
| `zpkg describe` | チャンネル・コミット・ツリーハッシュの表示 |
| `zpkg shell` | 一時的な開発環境(`--pure` / `--container`) |
| `zpkg profile` | ユーザープロファイルの操作 |

システム管理:

| コマンド | 機能 |
|---|---|
| `zpkg system build` | システム成果物をビルド |
| `zpkg system boot` | 次の起動に設定(実行中は変更しない) |
| `zpkg system switch` | 実行中に切り替え |
| `zpkg system test` | ブートローダーを変えずに試す |
| `zpkg system dry-activate` | 変更内容の表示 |
| `zpkg system rollback` | 前の世代へ戻す |
| `zpkg system generations` | 世代一覧 |
| `zpkg system describe` | 現在の世代の来歴 |
| `zpkg system diff-generations` | 2 世代の差分 |
| `zpkg system delete-generations` | 古い世代の削除 |
| `zpkg system vm` / `container` | 検証用の VM・コンテナ |
| `zpkg gc` | 不要な成果物の削除(`--free-space` / `--delete-generations`) |
| `zpkg store` | ストア管理(`verify` / `repair` / `optimise` / `size`) |

開発・配布:

| コマンド | 機能 |
|---|---|
| `zpkg build --from-source` | キャッシュを使わずソースからビルド |
| `zpkg build --rounds N` | 同じビルドを N 回実行して一致を確認 |
| `zpkg build --check` | 既存成果物を再ビルドして比較 |
| `zpkg build --keep-failed` | 失敗したビルドツリーを保持 |
| `zpkg build --with-*` | ソース・入力・graft などの変換 |
| `zpkg challenge` | 複数のキャッシュとローカルビルドを比較 |
| `zpkg weather` | キャッシュの可用性を確認 |
| `zpkg test` | QEMU / コンテナでシステムテスト |
| `zpkg pack` | 再配置可能なバンドルを作る |
| `zpkg copy` / `zpkg archive` | ストアの移送 |
| `zpkg publish` | キャッシュサーバ |
| `zpkg key` | 署名鍵の生成・認証 |
| `zpkg processes` | 実行中のビルド・GC の表示 |

例えば `sudo zpkg install firefox` を実行した場合、内部では次の処理を行う。

1. MENU から Firefox のレシピを取得
2. ソースとハッシュを検証
3. 依存関係を再帰的に解決
4. ビルドグラフを生成
5. 既存ストアとキャッシュを確認
6. 不足しているパッケージをビルド
7. 新しいシステム世代を生成
8. 検証後に世代を切り替え

開発者向けの例:

```sh
zpkg build firefox --from-source
zpkg build firefox --no-cache --rounds 2
zpkg build firefox --check
zpkg graph firefox
zpkg explain firefox
zpkg verify firefox
zpkg challenge firefox
zpkg system vm --config ./system.scm
```

### 16.1 プロファイルと開発環境

Guix のプロファイルと Nix の `nix shell` / `nix develop` を参考に、ユーザー
ごとのプロファイルと一時環境を用意する。

```
/zignos/profiles/
├── system -> system-3-link
└── user/
    └── <user>/
        ├── profile -> profile-2-link
        ├── profile-1-link
        └── profile-2-link
```

- ユーザープロファイルは世代を持ち、`zpkg profile rollback` で戻せる
- `manifest.scm` は「このパッケージ集合」を宣言する。manifest はシンボリック
  (名前で参照する)なので、固定には `channels.lock` を併用する
- `zpkg profile export-manifest` で現在のプロファイルから manifest を生成する
- `zpkg shell` はプロファイルを変更せずに一時環境を作る。`--pure` で環境変数を
  初期化し、`--container` でホストから隔離する
- `ZIGNOS_ENVIRONMENT` に一時環境のパスを設定する
- プロファイルの `etc/profile.d` で `PATH` などの検索パスを設定する
- `zpkg pack` は依存を含む再配置可能なバンドルを作る

プロファイルのパッケージも Derivation ID で管理し、システムと同じキャッシュ・
GC・検証の対象にする。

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
        "depsBuildBuild": [],
        "nativeBuildInputs": [],
        "depsBuildTarget": [],
        "depsHostHost": [],
        "buildInputs": [],
        "depsTargetTarget": [],
        "runtime": []
      },
      "addressing": "input",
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
  "register": "metadata"
}
```

`addressing` は `fixed` / `input` / `content` のいずれか。既定は `input`。
`register: metadata` は、ストア登録時に Output Hash・Reference Set・
Derivation ID・証明書を `.zignos-meta` に記録することを意味する。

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
| 実行中のプロセス | 実行中バイナリが参照するストアパス(消すとプロセスが壊れる) |

- マーク&スイープ: ルートから依存グラフをたどって到達可能なストアパスを残し、
  それ以外を削除候補にする
- 既定は `--dry-run`。削除は `zpkg gc --delete`。削除対象・回収サイズ・ルートごとの
  内訳を表示する
- 実行中のシステムと直前 N 世代は常に保護する
- GC とシステム更新・ビルドの同時実行を考慮し、GC ロックとビルドロックを排他する。
  ロックが取れない場合は GC を中止する(待たせて更新を遅らせない)
- GC 中に新しいルートが増えないよう、mark 開始時にルート一覧をスナップショットする
- `zpkg store` で参照元・サイズ・最終使用を確認できるようにする

Guix の `guix gc` と Nix の `nix-collect-garbage` を参考に、次を追加する。

- `--free-space 5GiB`: 指定容量が空くまで削除する
- `--delete-generations 2m`: 指定より古い世代を削除してから GC する
- `--list-busy`: 実行中プロセスが使っているストアパスを表示する
- `--references` / `--referrers` / `--requisites` / `--derivers`: 参照関係を調べる
- `--print-dead` / `--print-live`: 削除対象・保持対象を表示する(dry-run)
- `--verify=contents,repair`: ストアの内容を検証し、壊れた成果物を再取得・再構築する
- `keep-derivations` / `keep-outputs`: ビルドに必要な派生と出力を保持する
- `zpkg store optimise`: 同一内容のファイルをハードリンクに置き換えて容量を削減する
- `zpkg store diff-closures`: 2 つの世代のクロージャ差分(版・サイズ)を表示する

GC はストアの内容を壊さないことを最優先にする。`--delete` は明示操作とし、
削除前に参照関係を再確認する。ストアの手動削除は禁止する。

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

#### `/etc/static` による切り替え

NixOS の実装を参考に、`/etc` の切り替えを 1 段の間接参照にする。

```
/zignos/store/<hash>-system/etc/     # 世代の /etc ツリー
        ▲
        │
/etc/static -> /zignos/store/<hash>-system/etc
        ▲
        │
/etc/hostname -> /etc/static/hostname
/etc/ssh/sshd_config -> /etc/static/ssh/sshd_config
```

- `/etc/static` を新しい世代の `etc` ツリーへ**原子的に**差し替える
- 宣言ファイルは `/etc/<path>` から `/etc/static/<path>` への symlink にする
- 特定のモード・所有者が必要なファイルは、`/etc/static` からコピーし、
  `mode` / `uid` / `gid` を適用する
- コピーしたファイルは `/etc/.clean` に記録し、新しい世代で不要になったら削除する
- `/bin/sh` や `/usr/bin/env` などの特殊ファイルは `special-files` サービスで作る
- ユーザーが symlink を実ファイルに置き換えた場合は Local Override として検出し、
  切り替え時に一覧表示する

#### ユーザーとグループ

`/etc/passwd`、`/etc/group`、`/etc/shadow` は完全に不変にも、完全に手動にもしない。
NixOS の `users.mutableUsers` と Guix の宣言的アカウントを参考に、**アカウントの
一覧は宣言、パスワードは可変**とする。

- `mutable-users = true`(既定): 宣言されたアカウントを既存の `/etc/passwd` /
  `/etc/group` にマージする。既存のパスワードは変更しない
- `mutable-users = false`: 宣言どおりに置き換える。パスワードも初期値に戻る
- 初期パスワードはアカウント新規作成時だけ設定し、以後の `passwd` の変更を保持する
- UID/GID は `/var/lib/zignos/uid-map` / `gid-map` に記録し、削除・再作成でも
  同じ ID を再利用できるようにする
- `/etc/subuid` / `/etc/subgid` も同じ方針で管理する
- ホームディレクトリの作成とスケルトンは activation で行う

#### `/etc` overlay(任意)

NixOS 6.6 以降の `/etc` overlay と同様に、`/etc` 全体を overlayfs で切り替える
方式も用意する。upperdir にユーザーの変更を残し、lowerdir を新しい世代に
差し替えることで、変更を壊さずに原子的に切り替えられる。

- 既定は無効。カーネル 6.6 以上と、ユーザー管理の専用実装が必要
- 有効にすると `/etc` の変更が自動的に保持されるが、変更の追跡が難しくなる
- バックアップと復旧の対象に upperdir を含める
- 宣言ファイルの変更を強制したい場合は `mutable = false` 相当のモードを使う

通常は `/etc/static` + コピー + Local Override を既定とし、overlay は上級者向けの
選択肢にする。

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

#### キャッシュとアーカイブの形式

Nix の NAR / narinfo と Guix の nar bundle を参考に、ストアの移送形式を決める。

- **アーカイブ**: ファイル種別・内容・symlink を決定的な順序で並べた
  `zignos-archive` 形式。所有者・パーミッションは別メタデータに分離し、
  内容ハッシュとツリーハッシュを分ける
- **メタデータ**: ストアパス、Derivation ID、Output Hash、Reference Set、
  サイズ、署名を含む `narinfo` 相当のテキスト
- **署名**: Ed25519。署名対象は
  `1;<store-path>;<output-hash>;<size>;<references>` の正規化文字列
- **検証**: `require-sigs = true` を既定にし、信頼した鍵(`trusted-public-keys`
  相当)で署名を検証する。Fixed-output(ソース)は内容ハッシュで検証できるため
  署名を省略できる
- **コマンド**: `zpkg key generate` / `zpkg key authorize` / `zpkg archive
  export|import` / `zpkg copy` / `zpkg publish`
- **配布**: `zpkg publish` は HTTP でアーカイブとメタデータを配信する。
  zstd / gzip を選べ、署名付きでキャッシュする。ビルドログとソースの
  内容アドレス配信も行う
- **リモートビルダー**: SSH で接続し、署名付きアーカイブを export/import する。
  ビルダーの鍵を authorized keys に登録し、出力を検証する

### 17.5 Cross Compilation

- プラットフォームは Build / Host / Target の 3 つをプランに持たせる
- 依存は 6.2 の 9 分類(`depsBuildBuild` 〜 `depsTargetTarget`)で宣言する
- ツールチェーンはターゲットごとに用意し、native 向け入力を分離する
- ストアパスにプラットフォームを含める
- `zpkg build --target aarch64-linux` のような指定
- ビルド中にターゲットのバイナリを実行する必要がある場合は QEMU user-mode /
  binfmt を使う。速度が必要な場合はネイティブビルダー
- レシピ側は meson cross file や autotools の `--host` などの指定を持つ
- `depsBuildTarget` はツールチェーンなど、target 用コードを生成するツールだけに
  使い、通常のパッケージでは使わない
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

#### ビルド時の検証と修正

Nix の `autoPatchelfHook` / `patchShebangs` / `makeWrapper` と、Guix の
`validate-runpath` を参考に、ビルドの fixup 段階で次を行う。

- **RUNPATH 検証**: 成果物の `DT_NEEDED` がすべて `DT_RUNPATH` から解決でき、
  実ファイルが存在することを確認する。1 つでも欠ければビルド失敗
- **自動 patchelf**: 外部由来のバイナリは、依存ライブラリのストアパスを
  RPATH に設定する。既に正しい RPATH を持つものは変更しない
- **shebang の書き換え**: インストールされたスクリプトの `#!/bin/sh` などを
  ストアの interpreter に置き換える。長すぎる場合は wrapper にする
- **wrapper の生成**: 環境変数でモジュールを探すソフトは `wrapProgram` 相当で
  `QT_PLUGIN_PATH` などを固定する
- **strip と debug 出力**: デバッグ情報を別出力に分離し、実行時クロージャを
  小さくする
- **参照の検査**: 出力に含まれるストアパスを走査し、`allowed-references` /
  `disallowed-references` に反していないか確認する
- **プラグインの登録**: `dlopen` で読み込むプラグインは、提供側と利用側の
  関係をレシピの `provides` / `plugins` で宣言する

`ld.so.cache` は使わず、`/etc/ld.so.conf` も生成しない。NSS と PAM は
glibc / PAM が `dlopen` するため、モジュールのストアパスをラッパーまたは
設定で明示する。

### 18.2 環境変数でモジュールを探すソフト

ラッパーで固定する。

- Qt: `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, `QML_IMPORT_PATH`
- GStreamer: `GST_PLUGIN_PATH`, `GST_PLUGIN_SYSTEM_PATH`, プラグインスキャナ
- GIO/GLib: `GIO_MODULE_DIR`, `GI_TYPELIB_PATH`, `XDG_DATA_DIRS`
- GDK-Pixbuf / Pango / GTK: ローダーと immodules のキャッシュ
- KDE: `XDG_CONFIG_DIRS`, `XDG_DATA_DIRS`, KService / KCM のパス
- NSS: `nsswitch.conf` と `libnss_*` のストアパス
- PAM: `pam.d` の生成と `pam_*` モジュールのストアパス
- D-Bus: システムバスとセッションバスのサービスファイル
- XDG: `XDG_DATA_DIRS`, `XDG_CONFIG_DIRS`, `XDG_CURRENT_DESKTOP`

### 18.3 /etc

分類と競合規則は 17.3 を参照する。互換性の観点では次を守る。

- 生成する: passwd / group / shadow(ロック)、nsswitch、PAM、SSL 証明書、
  dconf、フォント、locale、vconsole、hostname、hosts、fstab
- 可変のまま残す: machine-id、SSH ホスト鍵、NetworkManager 接続、ユーザーのホーム
- 生成物は読み取り専用。変更は宣言に書くか Local Override として記録し、
  `zpkg system rebuild` で反映する。黙って上書きしない

### 18.4 Finit

- サービス定義はストア内。`/etc/finit.conf` と `/etc/finit.d/*.conf` は
  世代の symlink 群
- runlevel(0–9, S)は宣言から生成し、`initctl runlevel` で切り替える
- `service` / `task` / `run` / `tty` ブロックを生成する
- 起動順序は `conditions`(`pid/...`, `net/...`, `service/.../ready`)で宣言する
- 停止・起動の順序は activation が旧世代との差分から計算する
- `initctl` の status / start / stop / restart / reload をサービス差分の
  バックエンドに使う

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
| bubblewrap サンドボックス | デーモン + ビルド用ユーザーの Build Root として拡張 |
| binpkg キャッシュ | zignos-archive と署名付きキャッシュに読み替え |
| チャンネル(stable/testing/unstable) | レシピ集合の不変スナップショットとして維持 |
| 署名 | チャンネルロック・ストア・キャッシュ・第三者ビルドの証明に拡張 |
| NixOS / Guix の設計知見 | アドレス方式・依存分類・GC・`/etc`・activation・Bootstrap の参考 |

---

## 20. 移行計画

| 段階 | 内容 | 受け入れ条件 | 目安 |
|---|---|---|---|
| M0 | コンポーネント分割・レシピ形式・CLI の設計確定 | API 境界、DSL の文法とスキーマ、コマンド表、アドレス方式 | 2〜3 週間 |
| M1 | ストア + ハッシュ + サンドボックスの PoC | `hello` と `bash` を入力アドレスで 2 回ビルドし、Output Hash が一致。デーモン + ビルド用ユーザー、ネットなし、`/usr` 不可視 | 3〜4 週間 |
| M2 | ソルバの独立 | 既存 SAT を ZIGNOS SOLVER として切り出し、依存グラフと再利用を出力できる | 3〜4 週間 |
| M3 | 宣言型レシピへの移行 | 代表 20 レシピを DSL 化。9 分類の依存と custom ビルドの逃げ道を検証 | 1 ヶ月 |
| M4 | ツールチェーンのブートストラップ | glibc / gcc / binutils / coreutils / make / pkgconf を空のストアから構築。seed 参照の検査 | 1〜2 ヶ月 |
| M5 | 起動する最小システム | カーネル + Finit + eudev で QEMU 起動。世代切替・ロールバック・activation | 1〜2 ヶ月 |
| M6 | 宣言的システムと /etc | `system.scm` から /etc・サービス・ユーザーを生成。`/etc/static` と mutable users | 1 ヶ月 |
| M7 | デスクトップ | Qt / KF6 / Plasma をラッパー付きでストア化。Live ISO を世代から生成 | 3〜6 ヶ月 |
| M8 | 全レシピ移行と運用機能 | MENU 化、キャッシュ、GC、署名、ビルド証明書、graft、`challenge`、プロファイル、システムテスト | 継続 |

M5 までで「動く純粋関数型 ZIGNOS」が見える。M7 が実用の山。

---

## 21. 未解決の課題

### 21.1 P0 設計課題(設計レビュー 2026-12-07)

機能の実現可能性よりも、機能同士を接続したときの整合性を先に固める。

| # | 課題 | 状態 |
|---|---|---|
| P0-1 | Derivation ID とストアパスの循環・依存モデル | 解決(7.2 の 4 ハッシュと 3 アドレス方式。既定は入力アドレス) |
| P0-2 | Build / Host / Target の定義不足 | 解決(6.2 の 9 分類。Nixpkgs のクロス設計を採用) |
| P0-3 | ビルドの純粋性と custom スクリプトの矛盾 | 解決(4.1 の 3 レベル) |
| P0-4 | Bootstrap の具体的な依存関係 | 解決(24 章の Bootstrap DAG と二段構え) |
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
| P1-8 | /etc の扱いが不足している | 解決(17.3 の 3 分類・/etc/static・mutable users) |
| P1-9 | /var と永続データの扱いがない | 解決(17.6 のレイアウトとロールバック方針) |
| P1-10 | 動的リンクとストアパスの関係が不明 | 解決(18.1 の ELF・RUNPATH 検証・dlopen 対応) |
| P1-11 | Store GC の安全性が不足 | 解決(17.2 の GC ルートと mark-and-sweep) |
| P1-12 | パッケージ署名とビルド証明書の情報モデルが不十分 | 解決(17.4 の対象別の検証モデルと署名形式) |
| P1-13 | OpenRC と Finit を同じ抽象化で扱えるとは限らない | 解決(Finit を採用、OpenRC は見送り。能力ベースは将来の別 init 用に維持) |

### 21.3 先行事例研究で追加した課題(2026-12-07)

| # | 課題 | 状態 |
|---|---|---|
| P1-14 | ストアのアドレス方式と自己参照の扱い | 解決(7.2 の fixed / input / content) |
| P1-15 | 依存モデルがクロスコンパイルに不足 | 解決(6.2 の 9 分類) |
| P1-16 | ストアを守るデーモンとビルド用ユーザーがない | 解決(11.6) |
| P1-17 | 起動中の切り替えとサービス差分の仕様がない | 解決(13.2 / 13.3) |
| P1-18 | チャンネルの固定と来歴の記録がない | 解決(15 章の `channels.lock` と 12.4) |
| P1-19 | セキュリティ更新(graft)の扱いがない | 解決(26.5 で限定採用) |
| P1-20 | Bootstrap の信頼モデルが一択になっている | 解決(24 章の二段構え) |
| P1-21 | ユーザー・グループの可変性と ID の安定性 | 解決(17.3 の mutable users と ID マップ) |
| P1-22 | キャッシュのアーカイブ形式と署名の詳細 | 解決(17.4 の zignos-archive と Ed25519) |

- **設定言語**。決定まで実装を進めない(レシピ言語は 5 章で決定)
- ソルバと ZPKG の **API 境界**(どこまでソルバが版を決めるか)
- 標準ビルドシステムで表現できないパッケージの **custom ビルドの範囲**
- **第三者ビルド証明書**の形式と検証方法
- 既存 zpkg DB からの**移行ツール**
- graft をどのパッケージに許すかの**運用ポリシー**
- リモートビルダーとキャッシュの**信頼モデルの詳細**
- Finit の readiness と cgroup の実装詳細

---

## 22. リスク

| リスク | 影響 | 対策 |
|---|---|---|
| 再現性の確保が難しいパッケージ | Output Hash が安定しない | 早期に再現性チェックを CI 化 |
| ストアパス長と shebang 制限 | 一部スクリプトが動かない | wrapper、interpreter の間接化 |
| ディスク使用量 | 世代が増えると肥大 | GC、キャッシュ、ハードリンク、`store optimise` |
| 宣言型レシピで表現できない上流 | 移行が止まる | `build.system: custom` の逃げ道 |
| namespaces だけでは不十分な隔離 | 悪意あるレシピの影響 | デーモン + ビルド用ユーザー、追加の権限分離 |
| デーモンとビルド用ユーザーの設計ミス | ストアの破壊・権限昇格 | 最小権限、rootless オプション、監査 |
| activation のサービス差分ミス | サービス停止・起動失敗 | dry-activate、差分の可視化、ロールバック |
| graft の ABI 非互換 | アプリが起動しない | SONAME/ABI 検査、`--no-grafts`、限定適用 |
| 入力アドレスで同一内容が別パス | 容量増 | 内容アドレス任意、`store optimise`、複数出力 |
| 9 分類の宣言ミス | クロスビルド失敗 | `strictDeps`、ツールチェーン監査 |
| チャンネルロックの鍵管理 | サプライチェーン | オフライン鍵、introduction、失効手順 |
| Finit の機能不足・移植の難しさ | サービスが動かない | 能力ベース、評価時エラー、Finit バックエンドのテスト |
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

init は **Finit を採用**する(2026-12-07 決定)。OpenRC は見送る。Finit は
PID 1 と supervisor を兼ね、サービス定義を `/etc/finit.conf` と
`/etc/finit.d/*.conf` のブロックで書く。ZIGNOS はこのブロックをシステム定義から
生成する。

### 23.1 採用する init: Finit

Finit を採用する理由:

- PID 1 がサービスを監督し、落ちたら再起動する。watchdog も持つ
- `service` / `task` / `run` / `tty` のブロック設定が宣言的で、生成しやすい
- `conditions`(`pid/...`, `net/...`, `service/<name>/ready`)で起動順序を書ける
- runlevel(0–9, S)を持ち、`initctl runlevel` で切り替えられる
- cgroup v2 を内蔵し、サービスの隔離と相性が良い
- `initctl` の status(JSON 出力)でサービス差分を計算できる
- MIT ライセンスで小さく、Finix のデスクトップ採用実績がある
- OpenRC のシェルスクリプト資産よりも、**生成可能な宣言的設定**が Z-Anchor に合う

Finit のサービス定義の例:

```
service sshd {
    description   = "OpenSSH daemon"
    runlevel      = "2345"
    conditions    = { "pid/syslogd" }
    command       = "/run/current-system/profile/sbin/sshd -D"
    pidfile       = "/run/sshd.pid"
    pidfile-create = true
    reload-signal = "HUP"
}

task zignos-activate {
    description = "ZIGNOS activation"
    runlevel    = "S"
    command     = "/run/current-system/activate"
}

tty tty1 { runlevel = "2345" device = "/dev/tty1" }
```

ZIGNOS での扱い:

- サービス定義レイヤーは **Finit ブロックだけ**を生成する。OpenRC バックエンドは
  実装しない
- `/etc/finit.conf` はグローバル設定、`/etc/finit.d/*.conf` はサービスごとの
  ファイルとして世代のストアから symlink する
- `service` はデーモン、`task` / `run` は activation や一度きりの処理、`tty` は
  getty に使う
- 起動順序は `conditions` で宣言する。PID ファイルを持たないデーモンは
  `pidfile-create = true` か systemd / s6 の readiness を使う
- `initctl` の `status` / `start` / `stop` / `restart` / `reload` を、
  13.3 のサービス差分のバックエンドにする
- `initctl runlevel` で runlevel を切り替える。ZIGNOS は S(起動時)、2(マルチ
  ユーザー)、5(グラフィカル)を使う
- cgroup v2 のグループをサービス単位で設定し、CPU・メモリの制限に使う
- elogind、D-Bus、polkit、NetworkManager、SDDM は init に依存しないため、
  引き続きパッケージとして導入する
- デバイス管理は **eudev を維持**する(libudev を利用する Mesa / libinput などが
  あるため)。udevd をサービスとして起動する。`keventd` は組み込み向けの
  選択肢として残す
- PAM は Finit の PAM 対応とログインサービスで使う
- シャットダウンと再起動は `initctl poweroff` / `initctl reboot` を使い、
  `zignos-power` ラッパーから呼ぶ
- Finit 5.0 では readiness の既定が変わる予定のため、サービス定義で明示する

### 23.2 OpenRC からの移行

現行の 2026.12.06 リリースは OpenRC のまま維持し、Z-Anchor の新システムは
Finit で構築する。移行期間中は次の手順を用意する。

1. Finit と `finit-scripts` をストアから導入する
2. OpenRC のサービススクリプトを Finit ブロックへ変換する
   (`/etc/init.d/*` と `/etc/conf.d/*` を読み、`service` / `task` / `tty` を生成)
3. `/etc/finit.conf` と `/etc/finit.d/*.conf` を生成する
4. シリアルコンソールと QEMU で起動を確認する
5. 問題がなければ init を Finit に切り替える

変換できないサービスは、Finit の `run` ブロックで一時的に旧スクリプトを
呼び出す。恒久的な互換レイヤーにはしない。

サービス定義レイヤーは「最小公倍数の命令セット」ではなく、
**能力(capability)ベース**にする。これは OpenRC を復活させるためではなく、
将来別の init を追加する場合の境界として残す。

- サービス定義は、必要な能力(監視、readiness、cgroup、再起動、依存順序など)を
  宣言する
- Finit バックエンドは、自分のネイティブ機能でその能力を実装する
- バックエンドが能力を実装できない場合は、**システム評価時にエラー**にする
  (黙って機能を落とさない)
- init 固有の拡張は名前空間を分けて書けるようにし、共通部分と区別する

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

これは Track A(信頼済み seed から始める実用 Bootstrap)の概念図で、実際には
GCC の段階的ビルドや、一時的な libc・ヘッダーの構築順序をさらに分解する必要が
ある。Track B(フルソース)は 24.2 で扱う。LLVM/Clang を採用する場合は別の
Bootstrap 経路になる。

最初に対応するツールチェーンは **1 つに絞る**(GCC を想定)。GCC と LLVM の
両方を最初から Bootstrap 対象にすると開発コストが膨らむため、LLVM は後から
別経路として追加する。

Bootstrap Environment を無制限に信頼しないための記録・検証(出所、ハッシュ、
署名、ビルド証明書への記録、独立ビルドによる検証)は前節のとおり。

### 24.1 NixOS と Guix の Bootstrap 比較

Nixpkgs は**信頼済みのバイナリ seed**(bootstrapFiles: glibc、binutils、gcc など)
から出発し、段階的に stdenv を再構築する。最終的な stdenv が seed を参照しない
ことをゴールにしている。Guix はさらに進んで、**フルソース Bootstrap** を持つ。
357 バイトの hex0 seed から hex1、M0、M2-Planet、Mes、Gash を経て GCC を構築し、
信頼するバイナリを最小化する。

| 観点 | Nixpkgs | Guix |
|---|---|---|
| 出発点 | 約 250MB のバイナリ seed | 357 バイトの hex0 seed |
| 中間 | 段階的 stdenv | Mes / Gash / 歴史的 GCC |
| 強み | 実績・移植が容易 | 信頼の最小化・監査可能 |
| 弱み | seed の監査が難しい | 構築が複雑・時間がかかる |

### 24.2 Z-Anchor の二段構え

Z-Anchor は、実用性と信頼性を両立するために **2 つのトラック**を用意する。

**Track A: 実用 Bootstrap(短期)**

1. 信頼済みの Bootstrap seed を固定出力として取得する(ハッシュ・署名・証明書)
2. seed から Bootstrap Binutils / Headers / Compiler をビルドする
3. Bootstrap libc をビルドする
4. Native GCC をビルドし、Bootstrap seed への参照を断つ
5. Final Toolchain を再ビルドする
6. 最終ツールチェーンが seed を参照していないことを検証する

seed は `bootstrap.lock` にハッシュと出所を記録し、`zpkg bootstrap verify` で
検査する。seed のバイナリは監査が難しいため、**恒久的な信頼対象にしない**。

**Track B: フルソース Bootstrap(長期)**

Guix の手法を参考に、x86_64 で hex0 seed から Mes / Gash を経由する経路を
用意する。最初からすべてのアーキテクチャで行うのではなく、x86_64 で確立して
から ARM64 へ展開する。Track B が完成するまでは Track A を使い、Track A の
成果物にも「seed 由来」であることを証明書に記録する。

Bootstrap の信頼は、最終的に **Build Attestation の連鎖**で表現する。どの seed
からどの段階を経てツールチェーンが作られたかを辿れるようにし、独立ビルドで
同じ Output Hash が得られることを確認する。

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

## 26. 先行事例の研究: NixOS と Guix(2026-12-07)

純粋関数型のパッケージ管理とシステム構成には、NixOS と Guix という 2 つの
先行実装がある。Z-Anchor はこの 2 つを**そのまま写すのではなく、実績のある
部品を選び、ZIGNOS の制約に合わせて再構成する**。この章は、調査した内容と、
それによって変更した設計を記録する。

主な一次資料:

- Eelco Dolstra, *The Purely Functional Software Deployment Model*(Nix の論文)
- Nix Reference Manual / NixOS Manual(nix.dev、nixos.org)
- Nix RFC 62: Content-addressed paths
- GNU Guix Reference Manual(2026 年版)
- Guix の "Security Updates"(grafts)、"Bootstrapping"、"Channels" の各節
- Stage0 / GNU Mes のフルソース Bootstrap の資料

参照 URL:

- Nix Reference Manual: <https://nix.dev/manual/nix/stable/>
- NixOS Manual: <https://nixos.org/manual/nixos/stable/>
- Nix RFC 62: <https://github.com/NixOS/rfcs/blob/master/rfcs/0062-content-addressed-paths.md>
- GNU Guix Reference Manual: <https://guix.gnu.org/manual/>
- Guix "Security Updates": <https://guix.gnu.org/manual/en/html_node/Security-Updates.html>
- Guix "Bootstrapping": <https://guix.gnu.org/manual/en/html_node/Bootstrapping.html>
- Stage0: <https://savannah.gnu.org/projects/stage0>

### 26.1 NixOS の設計

#### ストアと派生

Nix のストアは `/nix/store/<digest>-<name>` で、`digest` はストアディレクトリを
含むフィンガープリントの SHA-256 を 160 bit に縮めた Nix32 表現である。派生
(`.drv`)は、出力、入力、システム、ビルドスクリプト、環境変数を持つ。

Nix の出力アドレスには 3 方式がある。

- **Input-addressed**: 出力パスは派生のハッシュから決まり、ビルド前に確定する。
  成果物が自分のパスを埋め込んでも循環しない。Nix の既定。
- **Fixed-output**: 内容のハッシュを事前に指定する。ソース取得に使う。ネット
  ワークアクセスが許可される。
- **Content-addressed**: 出力の内容からパスを決める。Nix RFC 62 の実験機能。
  自己参照は「ハッシュ modulo」とプレースホルダ書き換えで扱うが、テキストとして
  発見できる自己参照に限られる。

Nix は成果物に含まれるストアパスを**参照(References)**として記録し、GC と
クロージャ計算に使う。入力アドレス方式では、参照はパスの計算には入らないが、
実行時クロージャには入る。

**教訓**: 入力アドレス方式は、自己参照の書き換えを不要にし、実装を大幅に単純化
する。Nix と Guix の両方が採用している。内容アドレス方式は魅力的だが、実験的で
制約がある。Z-Anchor は入力アドレスを既定にし、内容アドレスを選択肢にする
(7.2)。

#### ビルドの隔離

Nix は `sandbox = true` で、ビルドを private な PID / mount / network / IPC /
UTS namespace に入れ、ストアの依存と一時ビルドディレクトリだけを見せる。
`/proc`、`/dev`、`/dev/shm`、`/dev/pts` は private。ネットワークは既定で遮断し、
Fixed-output 派生だけ許可する。`sandbox = relaxed` では Fixed-output と
`__noChroot` を免除する。`sandbox-fallback = true` はカーネルが sandbox を
許さない場合に無効化する。

マルチユーザーでは `nix-daemon` が root で動き、`build-users-group` の
ビルド用ユーザーでビルドを実行する。ストアは root 所有で、ビルドプロセスは
直接書き込めない。

**教訓**: デーモン + ビルド用ユーザー + Build Root の組み合わせが、ストアの
不変性を守る実績のある方法。Z-Anchor も採用する(11.6)。ただし
`sandbox-fallback` のような暗黙の緩和はせず、Strict では失敗させる。

#### GC

Nix の GC は、プロファイル、世代、`gcroots` ディレクトリ、一時ルートから
到達可能なパスを残す。`--print-dead` / `--print-live` で確認し、
`nix-collect-garbage -d` で古い世代を削除する。`keep-derivations` と
`keep-outputs` で保持範囲を調整する。`nix store optimise` は同一内容の
ファイルをハードリンクにして容量を削減する。

**教訓**: GC は「到達可能性 + 明示的なルート」で行う。世代削除、空き容量指定、
実行中プロセスの保護、ストアの検証・修復、ハードリンクによる重複排除を
Z-Anchor の GC に追加する(17.2)。

#### モジュールシステム

NixOS の設定は、`options` を宣言するモジュールの集まりを fixpoint でマージして
1 つの `config` を作る。`mkIf` で条件を遅延し、`mkMerge` で複数の定義をまとめ、
`mkOverride` / `mkForce` / `mkDefault` で優先度を決め、`mkOrder` でリストの順序を
決める。強力だが、次の問題が知られている。

- `config` が fixpoint なので、条件の書き方を誤ると **infinite recursion** になる
- マージが複雑で、**エラーメッセージが分かりにくい**
- すべてのモジュールを評価するため、**評価が遅い**
- 言語側の型・内省が弱く、エラー位置の特定が難しい

**教訓**: モジュールシステムの表現力は魅力的だが、Z-Anchor の初期設計には
重すぎる。レコード + サービス拡張(Guix 型)を採用し、fixpoint のマージは
使わない(12.2)。条件分岐はサービスの `enable` と明示的なリスト操作で書く。

#### 世代・activation・/etc

NixOS の世代は `/nix/var/nix/profiles/system-<N>-link` で、`/run/current-system`
が現在の世代を指す。`switch-to-configuration` は `switch` / `boot` / `test` /
`dry-activate` を受け取り、ブートローダーを先に更新し、ストアを同期し、
停止 → activation → systemd reload → reload/restart/start の順で適用する。
ユニット定義の差分を見て、`reloadTriggers`、`restartIfChanged`、
`stopIfChanged` などのフラグで動作を決める。GRUB の `configurationLimit` は
既定 100。

`/etc` は `/etc/static` を現在の世代の `etc` ツリーへの symlink にし、
各ファイルを `/etc/static/<path>` への symlink またはコピーにする。コピーは
`mode` / `uid` / `gid` を持ち、`/etc/.clean` で管理する。カーネル 6.6 以降では
`/etc` を overlayfs で切り替える方式もある。ユーザーは `mutableUsers` で
「宣言と既存のマージ」か「宣言で置き換え」を選べる。UID/GID は
`/var/lib/nixos/uid-map` / `gid-map` で安定化する。`stateVersion` は
データ形式の版を表す。

**教訓**: `/etc/static` の間接参照、コピーと `.clean`、ユーザーのマージ、
UID/GID マップ、`stateVersion` を採用する(17.3、13.5)。activation の
順序とサービス差分も採用する(13.2、13.3)。overlay は任意の上級機能にする。

#### キャッシュ・署名・flakes

Nix のバイナリキャッシュは NAR(決定的なアーカイブ)と `narinfo` メタデータを
使い、Ed25519 で署名する。署名対象は
`1;<store-path>;<nar-hash>;<nar-size>;<references>`。`trusted-public-keys` に
ある鍵だけを信頼し、`require-sigs = true` が既定。内容アドレス付きのパスは
署名なしでも取り込める。Flakes は `flake.nix` と `flake.lock` で入力を固定し、
pure mode で評価する。ただし flakes は実験的で、pure mode でも再現性は保証
されない。

**教訓**: 署名のフィンガープリント、信頼鍵の ACL、`require-sigs`、ロック
ファイルの考え方を採用する(15、17.4)。flakes の実装は採用せず、チャンネル
ロックとして再設計する。

#### テスト

NixOS のテストは、QEMU VM と systemd-nspawn コンテナを複数ノードで起動し、
Python のテストスクリプトで操作する。`runNixOSTest` で外部プロジェクトからも
使える。

**教訓**: システムテストは VM/コンテナを宣言的に構成し、スクリプトで検証する。
Z-Anchor は `zpkg test` として、Plasma セッション、インストーラ、起動、
ロールバックを QEMU で検証する(16)。

### 26.2 Guix の設計

#### パッケージと派生

Guix のパッケージは Scheme のレコードで、`name`、`version`、`source`(origin)、
`build-system`、`arguments`、`inputs`、`native-inputs`、`propagated-inputs`、
`outputs`、`search-paths`、`replacement` などを持つ。

- `inputs` は host/target 向け、`native-inputs` は build 向け
- `propagated-inputs` はプロファイルに自動で入る実行時依存
- `outputs` は複数のストアパスに分ける
- `search-paths` は環境変数の検索パスを宣言する
- `replacement` は graft のための修正版

Guix は `--with-source`、`--with-input`、`--with-graft`、`--with-c-toolchain`、
`--with-configure-flag` などの**パッケージ変換**を持つ。変換は依存グラフ全体に
適用でき、プロファイルのアップグレードでも保持される。

**教訓**: 依存を build / host / runtime に分ける考え方、出力の分割、
検索パス、変換(特に graft)を採用する。変換は Derivation ID に記録し、
再現性の対象にする。

#### サービスとシステム

Guix の `operating-system` は、kernel、bootloader、file-systems、users、
groups、packages、services、locale、timezone、keyboard-layout、firmware、
initrd、pam-services、privileged-programs、sudoers、name-service-switch、
state-version などを持つレコードである。

サービスは「型 + 設定値」で、サービス型は他のサービス型を**拡張**する。
`compose` で拡張値のリストをまとめ、`extend` で元の設定に適用する。
`simple-service` と `modify-services` で差分だけを書ける。 Shepherd が
サービスの起動・停止を行い、`activation-service-type` が起動時の処理を担う。
`etc-service-type` が `/etc` を生成し、`special-files-service-type` が
`/bin/sh` や `/usr/bin/env` を作る。

**教訓**: サービス拡張のモデルは、Z-Anchor の能力ベースのサービス定義と
相性が良い。レコード + 拡張を採用する(12.2)。`/etc` サービスと特殊ファイル、
activation の分離も採用する。

#### 世代・ロールバック・来歴

`guix system reconfigure` はトランザクション的に新しい世代を作るが、**実行中の
サービスは再起動しない**。サービスを更新するには再起動するか `herd restart`
する。`switch-generation` / `roll-back` はプロファイルとブートローダーだけを
切り替え、実際に使うには再起動が必要。GRUB の旧世代はサブメニューに入る。

システムは `/run/current-system` に `configuration.scm` と `channels.scm` を
残し、`guix system describe` で来歴を表示する。`guix time-machine` で過去の
チャンネルに戻り、同じ世代を再構築できる。

**教訓**: 来歴(設定 + チャンネル)をシステムに埋め込む。Z-Anchor は
`configuration.scm` と `channels.lock` をシステム成果物に含める(12.4、15)。
Guix の「再起動して切り替え」は安全だが、デスクトップでは不便なので、
NixOS 型の live switch も提供する(13.2)。

#### Bootstrap

Guix は 357 バイトの hex0 seed から、hex1、M0、M2-Planet、Mes、Gash を経て
GCC を構築する**フルソース Bootstrap** を持つ。信頼するバイナリを最小化し、
監査可能にすることを目的とする。歴史的な GCC / Binutils / glibc を中間に使う。

**教訓**: フルソース Bootstrap は長期目標として採用する。短期は信頼済み seed を
使う二段構えにする(24.2)。

#### 代替・チャンネル・認証

Guix の substitutes は、`/etc/guix/acl` に登録された公開鍵で署名を検証する。
署名がない、または未承認の鍵の substitute は拒否する。ただし、認可済みサーバー
と**ビット単位で同一**の substitute は、先頭のサーバーから取得できる。
`guix archive --export` は NAR を連結したバンドルに署名する。NAR はファイル
種別・内容・symlink のみを記録し、所有者・パーミッションを含めない決定的な
形式である。

チャンネルは `channels.scm` で指定し、`guix describe -f channels` で現在の
リビジョンを再現できる。チャンネルの最初のコミットと OpenPGP フィンガープリント
を `introduction` として信頼の起点にする。`guix time-machine` と inferiors で
過去のリビジョンや別リビジョンのパッケージを混ぜられる。

**教訓**: チャンネルの `introduction`、`describe -f channels`、ロック、
NAR 風の決定的アーカイブ、署名済みバンドルを採用する(15、17.4)。

#### 再現性・検証

Guix は `--rounds=N` で同じビルドを N 回実行し、ビット一致を確認する。
`guix challenge` は複数の substitute サーバーとローカルビルドの結果を比較し、
非決定的なビルドや改ざんを検出する。`--no-grafts` は graft を無効にして
本来のビルドを検証する。

**教訓**: `zpkg build --rounds`、`zpkg build --check`、`zpkg challenge` を
採用する(11.5、16)。graft を使う場合でも、`--no-grafts` で元のビルドを
検証できるようにする。

#### クロスコンパイル

Guix は `native-inputs`(build 向け)と `inputs`(host/target 向け)を分け、
`%current-target-system` と `cross-base` でクロス環境を作る。Nixpkgs の
9 分類ほど細かくはないが、通常のパッケージでは十分である。

**教訓**: 通常のレシピは `nativeBuildInputs` / `buildInputs` の 2 つで書き、
ツールチェーンだけ 9 分類の細かい指定を使う。Nixpkgs の 9 分類を採用する(6.2)。

### 26.3 比較表

| 項目 | NixOS | Guix | Z-Anchor の採用 |
|---|---|---|---|
| ストアパス | 入力アドレス既定、固定出力、CA は実験 | 入力アドレス、固定出力 | 入力アドレス既定、内容アドレスは任意 |
| 依存分類 | 9 分類(`depsBuildBuild` など) | native / inputs / propagated | 9 分類 + runtime |
| サンドボックス | root デーモン + ビルド用ユーザー | root または rootless + ビルド用ユーザー | root デーモン + ビルド用ユーザー、rootless も |
| GC | ルート、print-dead、optimise | ルート、list-busy、free-space、verify | 両方を統合 |
| 設定 | モジュール fixpoint | レコード + サービス拡張 | レコード + サービス拡張 |
| サービス | systemd unit + activation | Shepherd + service type | 能力ベース + activation |
| `/etc` | `/etc/static`、コピー、overlay | etc-service、special files | `/etc/static` + コピー + Local Override、overlay 任意 |
| 世代 | switch/boot/test/dry-activate | reconfigure / 再起動必要 | switch/boot/test/dry-activate |
| チャンネル | flakes lock | channels + introduction | `channels.lock` + introduction |
| キャッシュ | NAR + narinfo + Ed25519 | NAR bundle + Ed25519 | zignos-archive + Ed25519 |
| Bootstrap | 信頼済み seed | フルソース | 二段構え |
| 再現性 | `--check` | `--rounds` / `challenge` | 3 レベル + `challenge` |
| セキュリティ更新 | 再ビルド | grafts | grafts を限定採用 |
| テスト | NixOS tests | system vm / container | `zpkg test` |
| クロス | 9 分類 | native / inputs | 9 分類 |

### 26.4 Z-Anchor が採用する設計

今回の研究で、次の設計を Z-Anchor に取り込む。

1. **アドレス方式の分離**(7.2): Fixed-output(ソース)、Input-addressed(既定)、
   Content-addressed(任意)。Output Hash は常に記録する
2. **依存の 9 分類**(6.2): Build / Host / Target の 2 軸で分類し、
   `nativeBuildInputs` / `buildInputs` の別名を用意する
3. **デーモンとビルド用ユーザー**(11.6): ストアの所有とビルドを分離する
4. **GC の拡張**(17.2): 実行中プロセス、空き容量、世代削除、検証・修復、
   ハードリンクによる重複排除
5. **`/etc/static` と mutable users**(17.3): 宣言ファイルの symlink、
   コピーと `.clean`、ユーザーのマージ、UID/GID マップ
6. **activation とサービス差分**(13.2、13.3): switch / boot / test /
   dry-activate、reload / restart / stop のフラグ
7. **サービス拡張と能力ベース**(12.2、23.1): レコード + `extend` / `compose`、
   Finit バックエンド
8. **チャンネルロックと来歴**(15): `channels.lock`、`introduction`、
   `configuration.scm` の同梱
9. **キャッシュと署名**(17.4): zignos-archive、narinfo 相当、Ed25519、
   `require-sigs`
10. **プロファイルと開発環境**(16): ユーザープロファイル、manifest、
    `zpkg shell`、`zpkg pack`
11. **graft の限定採用**(26.5): セキュリティ更新のための `replacement`。
    `--no-grafts` で純粋な再ビルドを検証
12. **二段構えの Bootstrap**(24.2): 信頼済み seed とフルソース
13. **再現性検証**(11.5、16): `--rounds`、`--check`、`challenge`、
    `zpkg test`
14. **状態バージョンと来歴**(13.5): `state-version`、`system describe`、
    `rebuild --from-generation`
15. **ストアの検証・修復・最適化**(17.2): `store verify` / `repair` /
    `optimise` / `diff-closures`

### 26.5 設計の改訂点(P0/P1 の再評価)

- **P0-1 の再改訂**: 以前は「Output Hash からストアパスを決める」内容アドレス
  方式だけを前提にしていた。Nix の CA 派生が実験的で、自己参照の書き換えに
  制約があることを確認したため、**既定を入力アドレス方式**に変更する。
  Output Hash は `.zignos-meta`、証明書、キャッシュ検証、`challenge` で使う。
  内容アドレス方式は `addressing: content` の任意機能にする。これにより、
  自己参照の循環とプレースホルダ書き換えの複雑さを通常のパッケージから外せる
- **P0-2 の再改訂**: 4 分類から 9 分類へ。ツールチェーンの `build→host` と
  `build→target` を区別する
- **P0-4 の再改訂**: Bootstrap を二段構えにし、信頼済み seed とフルソースの
  両方を設計に入れる
- **P1-8 の再改訂**: `/etc/static`、コピーと `.clean`、mutable users、
  UID/GID マップ、overlay 任意
- **P1-10 の再改訂**: RUNPATH 検証、自動 patchelf、shebang、wrapper、
  プラグイン登録、NSS/PAM の明示
- **P1-11 の再改訂**: 実行中プロセス、空き容量、世代削除、検証・修復、
  最適化
- **P1-12 の再改訂**: NAR 風アーカイブ、narinfo 相当、Ed25519 の署名形式、
  `require-sigs`
- **P1-13 の再改訂**: サービス拡張 + 能力ベースのバックエンド、activation の
  分離
- **追加**: デーモン / ビルド用ユーザー、起動中切り替え、チャンネルロック、
  graft、プロファイル、システムテスト

### 26.6 採用しないもの・慎重に扱うもの

- **NixOS のモジュール fixpoint**: 表現力は高いが、infinite recursion、
  評価コスト、エラーメッセージの分かりにくさが大きい。レコード + サービス拡張
  で代替する
- **内容アドレス方式の既定採用**: Nix でも実験的。自己参照の非テキスト表現
  (JAR、zip、バイナリブロブ)に弱い。任意機能にする
- **Guix の設定言語の即時採用**: Scheme の学習コストと評価速度の問題がある。
  レコード構造は採用するが、言語は未決定のままにする
- **graft の常用**: 純粋性と再現性を損なう。セキュリティ更新に限定し、
  適用した graft を世代に記録する。`--no-grafts` を用意する
- **`/etc` overlay の既定採用**: カーネル 6.6 以上とユーザー管理の専用実装が
  必要。上級者向けの選択肢にする
- **NixOS の `configurationLimit = 100`**: 多すぎる。Z-Anchor は 20 を既定に
  する
- **Guix の「再起動しない」reconfigure**: デスクトップでは不便。live switch を
  提供するが、カーネル更新は再起動を推奨する
- **Guix の boot-only rollback**: カーネルが変わる場合は再起動が必要。
  live 切り替えはユーザー空間の変更に限定する
- **`sandbox-fallback = true`**: 隔離できない環境で黙って無効化しない。
  Strict では失敗させる
- **flakes の実装**: 実験的で、pure mode でも再現性は保証されない。ロック
  ファイルの考え方だけを採用する
- **`-march=native`**: 再現性を壊すため禁止
- **Impure ビルド**: 純粋キャッシュに登録しない。Level 3 として明示する

### 26.7 結論

NixOS と Guix の研究から、Z-Anchor の設計は次のように整理できる。

- **ストアと派生**は、入力アドレスを既定にし、Output Hash を検証に使う。
  これで自己参照の循環を通常のパッケージから外せる
- **依存**は 9 分類にし、クロスコンパイルとツールチェーンを正しく扱う
- **ビルド**はデーモン + ビルド用ユーザー + Build Root で隔離する
- **システム**はレコード + サービス拡張で構成し、activation とサービス差分で
  切り替える
- **レシピ言語**は Nix の表現力を参考にした独自 DSL にし、fixpoint と評価時 IO を
  排除する
- **init** は Finit を採用し、OpenRC は見送る。`initctl` の JSON status を
  サービス差分に使う
- **`/etc` と `/var`** は、宣言と可変状態を分け、`/etc/static` と
  `state-version` で管理する
- **チャンネル**はロックと `introduction` で固定し、来歴をシステムに残す
- **Bootstrap** は信頼済み seed から始め、フルソースを長期目標にする
- **再現性**は 3 レベル + `challenge` で検証する
- **セキュリティ更新**は graft を限定採用し、純粋な再ビルドも検証できるようにする

先輩の設計をそのまま写すのではなく、**実績のある部品を選び、ZIGNOS の純粋性・
ソースベース・世代管理に合わせて再構成する**。これが今回の研究の結論である。

---

## 27. 既存ディストリビューションとの差別化

> この節は社内の設計判断用。外向けの文言では他ディストリ名を出さない
> (比較ページの方針に従う)。

| 項目 | Gentoo | GNU Guix | NixOS | ZIGNOS Functional(構想) |
|---|---|---|---|---|
| ソースビルド | ◎ | ○ | △(キャッシュ前提) | ◎ |
| 関数型レシピ | × | ◎ | ◎ | ◎ |
| ビルド隔離 | △ | ◎ | ◎ | ◎ |
| 不変ストア | × | ◎ | ◎ | ◎ |
| 宣言的 OS 管理 | △ | ◎ | ◎ | ◎ |
| 世代管理 | △ | ◎ | ◎ | ◎ |
| init の選択 | ○ | ×(Shepherd) | ×(systemd) | ◎(Finit) |
| libc の選択 | ○ | ×(glibc) | △ | 構想 |
| セキュリティ更新 | ○ | ◎(graft) | ○(再ビルド) | ○(graft 限定) |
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
5. **Modular Architecture** — init は Finit、libc、コンパイラの選択をシステム全体の設計に
   組み込む

とくに 3 番目は、ZIGNOS の技術的な特徴として打ち出せる。

---

## 28. 最終的な提案(位置づけ)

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

## 29. 用語

| 用語 | 意味 |
|---|---|
| ストア | 不変の成果物を置く領域。`/zignos/store` |
| 派生 (derivation) | 1 回のビルドを記述したもの。入力と出力の定義 |
| Derivation ID | ビルド入力を識別するハッシュ |
| Output Hash | 生成物の内容を識別するハッシュ。検証・証明書用 |
| 入力アドレス | Derivation ID からストアパスを決める方式(既定) |
| 内容アドレス | Output Hash からストアパスを決める方式(任意) |
| 固定出力 | 内容ハッシュで識別する派生。ダウンロードなど |
| Reference Set | 成果物が参照するストアパスの集合 |
| ソルバ | 依存関係を解決し、ビルドグラフを生成するコンポーネント |
| 世代 (generation) | システム全体のスナップショット。番号で管理 |
| activation | 世代を切り替えるときに走る処理 |
| サービス拡張 | サービス型が他のサービス型に設定を提供する仕組み |
| GC ルート | 削除してはいけないストアパスの根 |
| ビルド証明書 | 第三者がビルドした成果物の来歴を示す署名付き情報 |
| チャンネルロック | 使用するレシピ集合のコミットとハッシュを固定したファイル |
| graft | 依存を再ビルドせず参照を修正版へ置き換えるセキュリティ更新 |
| state-version | 永続データの形式の版。パッケージ版とは別 |

---

## 付録: 決定の記録

| 日付 | 決定 | 状態 |
|---|---|---|
| 2026-12-07 | 9 原則を採用 | 決定 |
| 2026-12-07 | プロジェクト名を Project Z-Anchor とする | 決定 |
| 2026-12-07 | コンポーネントを SYSTEM / ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS / LINUX SYSTEM に分割 | 決定 |
| 2026-12-07 | ZIGNOS SOLVER を ZPKG から独立させる | 決定 |
| 2026-12-07 | パッケージは宣言型レシピで定義する | 決定 |
| 2026-12-07 | 依存を Build / Host / Target / Runtime の 4 種に分け、Build/Host/Target はプラットフォーム役割として分離 | 改訂(6.2 の 9 分類) |
| 2026-12-07 | Derivation ID と Output Hash を分離し、ストアパスは Output Hash | 改訂(7.2 の入力アドレス既定) |
| 2026-12-07 | ストアは `/zignos/store`、プロファイルは `/zignos/profiles` | 決定 |
| 2026-12-07 | キャッシュ既定は無効。利用時は必ず Output Hash で検証 | 決定 |
| 2026-12-07 | チャンネルはレシピ集合の不変スナップショット | 決定 |
| 2026-12-07 | ZIGNOS MENU をパッケージ定義リポジトリとする | 決定 |
| 2026-12-07 | 追加設計項目(Build Plan / GC / /etc / Attestation / Cross)を設計に含める | 決定 |
| 2026-12-07 | Build Plan Format はスキーマ付き JSON を第一候補、CBOR はオプション | 暫定 |
| 2026-12-07 | ハッシュを Source / Recipe / Derivation ID / Output Hash の 4 つに分離 | 決定 |
| 2026-12-07 | ビルドは一時領域で行い、正規化・検証後にストアへ登録する | 決定(内容アドレス時。入力アドレスは事前計算) |
| 2026-12-07 | Build / Host / Target はプラットフォーム役割、依存は 4 種に分離 | 改訂(6.2 の 9 分類) |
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
| 2026-12-07 | ストアパスは入力アドレスを既定、内容アドレスは `addressing: content` で任意 | 決定(研究改訂) |
| 2026-12-07 | 依存は 9 分類(`depsBuildBuild` 〜 `depsTargetTarget`) | 決定(研究改訂) |
| 2026-12-07 | デーモン + ビルド用ユーザーでストアを保護する | 決定(研究追加) |
| 2026-12-07 | `/etc/static` + コピー + Local Override、mutable users、UID/GID マップ | 決定(研究改訂) |
| 2026-12-07 | switch / boot / test / dry-activate とサービス差分 | 決定(研究追加) |
| 2026-12-07 | 設定はレコード + サービス拡張(fixpoint は採用しない) | 決定(研究追加) |
| 2026-12-07 | チャンネルを `channels.lock` と introduction で固定する | 決定(研究追加) |
| 2026-12-07 | アーカイブは zignos-archive、署名は Ed25519、`require-sigs` 既定 | 決定(研究追加) |
| 2026-12-07 | graft をセキュリティ更新に限定採用、`--no-grafts` を用意 | 決定(研究追加) |
| 2026-12-07 | Bootstrap は信頼済み seed とフルソースの二段構え | 決定(研究改訂) |
| 2026-12-07 | init は Finit を採用、OpenRC は見送り | 決定 |
| 2026-12-07 | レシピ言語は Nix を参考にした独自 DSL | 決定 |
| 2026-12-07 | システム構成は `/etc/zignos/system.scm`(Scheme 風) | 暫定 |
| — | 設定言語 | **未決定** |
