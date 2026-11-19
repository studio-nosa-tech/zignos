# KDE Plasma 6 (Wayland) デスクトップ設計

- 状態: **設計完了(M42、2026-11-19)**
- 対象: `desktop/` カテゴリ(現在 0 パッケージ)
- 前提: OpenRC、zpkg、ソースビルド、stage3 は CLI の最小ベースのまま

ZIGNOS に最初のデスクトップ環境として KDE Plasma 6 を Wayland で導入するための
設計メモ。実装前に、依存の規模・OpenRC との統合・PAM/elogind の扱い・
QEMU での検証方法を確定させる。**この文書の時点ではレシピは追加していない。**

## 1. 目標

- Plasma 6 の Wayland セッションで、ログイン → パネル/デスクトップ →
  ターミナル/設定 → ログアウトまでを動作させる
- OpenRC のまま、systemd へ移行しない
- デスクトップは `desktop/` の任意パッケージとし、stage3 の CLI ベースを肥大化させない
- 日本語表示(Noto CJK)、NetworkManager、PipeWire、電源管理までを最終形に含める
- ソースビルドと zpkg の依存解決・トランザクション・ロールバックの枠内で完結させる

## 2. 非目標(初版)

- Plasma の X11 セッション(6.8 では廃止。6.6 LTS でも Wayland を主対象にする)
- KDE PIM などフルアプリケーションスイート
- systemd、systemd-logind、systemd ユーザーサービスへの依存
- ゲーム向けの高度な GPU 機能、HDR、VRR の作り込み
- インストーラ/ISO へのデスクトップ同梱(配布物は M46 以降)

## 3. バージョン基準とチャンネル

デスクトップは **stable / testing と unstable でバージョン系列を分ける**。

- **stable / testing**: KDE Plasma の **LTS 系(6.6)** を固定する。
  Qt 6.8 LTS / KF6 6.18 と組み合わせ、長期サポートを優先する。
- **unstable**: 最新の Plasma(現在 6.8)を追従する。Qt 6.11 / KF6 6.32 など、
  その時点の最新安定版を使う。
- `core/` と `main/` は従来どおりチャンネル間で同じ内容を基本とし、
  デスクトップ関連(`desktop/`)だけを系列ごとに分岐させる。

| コンポーネント | stable / testing(LTS) | unstable(最新追従) |
|---|---|---|
| KDE Plasma | **6.6.7 LTS** | **6.8.2**(以降は最新安定版) |
| Qt | **6.8.5 LTS** | **6.11.0**(以降は最新安定版) |
| KDE Frameworks | **6.18.0** | **6.32.0**(以降は最新安定版) |
| KDE Gear(アプリ) | **25.04.3** | **26.08.0**(以降は最新安定版) |
| Wayland | 1.25.0 | KWin 6.8 の要求に追従(1.26 系) |
| wayland-protocols | 1.49 | 最新安定版 |
| Mesa | 26.2.7 | 26.3.1(以降は最新安定版) |
| elogind | 257.16 | 257.16(共有) |
| Linux-PAM | 1.7.3 | 1.7.3(共有) |
| polkit | 128 | 128(共有) |
| PipeWire | 1.6.7 | 1.6.7(共有。必要なら最新へ) |
| WirePlumber | 0.5.19 | 0.5.19(共有) |
| Plasma Login Manager | 6.6.7 | 6.8.2(以降は最新安定版) |
| NetworkManager | 1.58.1 | 1.58.1(共有) |
| カーネル | 既存 7.1.8 系 | 既存 7.1.8 系(共有) |

KDE Gear には Plasma のような LTS 版が無い。そのため stable / testing では
**Qt 6.8 LTS / KF6 6.18 でビルドできる最新の Gear(25.04.3)** を固定し、
unstable は最新の Gear(26.08.0)を追従する。Gear の版はアプリ単位で
要求が異なるため、実装時に各アプリの `CMakeLists.txt` を確認する。

### チャンネル運用

- **LTS のポイントリリース**(Plasma 6.6.8、Gear 25.04.4 など)は
  testing → stable の順に適用する。unstable は LTS に戻さない。
- **最新版**(Plasma 6.8.x、Gear 26.08.x、Qt 6.11.x など)は unstable のみ。
  新しい LTS 系列(例: Plasma 6.9 LTS)が決まった時点で、stable / testing の
  系列を切り替える。
- stable → unstable の切り替えは Qt / KF6 / Plasma / Gear のメジャー更新を
  伴う。`zpkg upgrade -p` で差分を確認し、`upgrade_warning` と
  `--allow-downgrade` の扱いを設計する。
- レシピ数・バージョンはチャンネル間で一致しなくなる。リリースマニフェストの
  `recipes.per_channel` は将来、チャンネル別の値を持つように拡張する。

> バージョンは設計時点の候補。実装時は各 tarball の `CMakeLists.txt` と
> KDE のリリースノートで最低要件を再確認し、パッチ版を固定する。

## 4. アーキテクチャ

```
+-------------------------------------------------------------+
| Plasma アプリ (plasmashell, System Settings, Konsole, ...)   |
| Qt 6 / KF6 / libplasma                                       |
+-------------------------------------------------------------+
| KWin (Wayland compositor)                                    |
|   wlroots ではなく独自の DRM/OpenGL バックエンド              |
+-------------------------------------------------------------+
| Wayland server / libinput / libdrm / Mesa (EGL/GBM)          |
+-------------------------------------------------------------+
| DRM/KMS: i915, amdgpu, nouveau, virtio-gpu                   |
+-------------------------------------------------------------+
| elogind (seat/session) + polkit + D-Bus                      |
| OpenRC: dbus → elogind → polkit → upower → display-manager    |
+-------------------------------------------------------------+
```

セッション起動の流れ:

```
PAM ログイン (Plasma Login Manager または login)
  → pam_elogind が /run/user/<uid> と logind セッションを作る
  → dbus-run-session startplasma-wayland
  → kwin_wayland が DRM/KMS を取得
  → plasmashell / kded / kglobalacceld / kactivitymanagerd
```

### KWin と seat 管理

**KWin 6 は libseat/seatd を使わず、logind API に依存する。**
そのため OpenRC では elogind が必須で、seatd との併用はしない。
`elogind` が提供する logind 互換 API と、PAM によるセッション作成が
Wayland セッションの前提になる。

- elogind: `/run/user/<uid>`、seat、セッション、suspend/inhibit を提供
- polkit: 特権操作。elogind のセッション情報があると `subject.active` が機能する
- D-Bus: システムバスは既存。ユーザーセッションは `dbus-run-session` で起動
- Plasma Login Manager: PAM 認証後に Wayland セッションを開始

## 5. メタパッケージ構成

Plasma 本体と KDE アプリを別のメタパッケージに分ける。Arch の
`plasma-meta` / `kde-applications-meta`、Gentoo の `plasma-meta` /
`kde-apps-meta` と同じ考え方で、デスクトップ本体とアプリ群を独立して
インストール・削除できるようにする。

```
desktop/
├── plasma-meta/              # Plasma デスクトップ本体
├── kde-applications/         # KDE Gear アプリのメタパッケージ
├── plasma-desktop/           # コンポーネント(plasmashell)
├── plasma-workspace/
├── kwin/
├── ...
└── dolphin/ konsole/ kate/ ...  # アプリ本体
```

### `plasma-meta`

Plasma セッションを成立させるコンポーネントだけを依存に持つ。

- セッション: `plasma-workspace` / `plasma-desktop` / `plasma-integration`
- コンポジタ: `kwin` / `kdecoration` / `layer-shell-qt`
- 画面: `kscreen` / `kscreenlocker` / `plasma5support`
- 設定: `systemsettings` / `kinfocenter` / `kde-cli-tools` / `kmenuedit`
- 統合: `kglobalacceld` / `kactivitymanagerd` / `qqc2-desktop-style` /
  `kpipewire` / `polkit-kde-agent` / `xdg-desktop-portal-kde`
- 見た目: `breeze` / `breeze-icons`
- ネットワーク/音声/電源: `plasma-nm` / `plasma-pa` / `powerdevil`
- ログイン: `plasma-login-manager`
- ファイル連携: `kio-extras`

`plasma-meta` は **KDE アプリ(Dolphin / Konsole / Kate など)を含めない**。
アプリは `kde-applications` から別途導入する。

### `kde-applications`

KDE Gear のアプリをまとめるメタパッケージ。Plasma 本体には依存せず、
Qt6 / KF6 のランタイムライブラリだけを前提に、単体でも使える構成にする。

初版の「essential」セット:

- `dolphin`(ファイルマネージャ)
- `konsole`(ターミナル)
- `kate`(エディタ)
- `ark`(アーカイブ)
- `gwenview`(画像ビューア)
- `okular`(ドキュメントビューア)
- `spectacle`(スクリーンショット)
- `kcalc`(電卓)
- `filelight`(ディスク使用量)
- `kwalletmanager`(KWallet)
- `kio-extras`(Dolphin のネットワーク/サムネイル連携)

`khelpcenter` は QtWebEngine を要求するため初版の essential には含めない。
Help Center が必要になった時点で QtWebEngine と一緒に追加する。

将来、Arch と同じように `kde-applications-{utilities,graphics,multimedia,network,office,pim,sdk,games,education}`
のサブメタへ分割できる。初版は essential だけを `kde-applications` にまとめ、
フルセットはサブメタ導入後に `kde-applications-full` として提供する。

### メタパッケージの実装

- `build` は `/usr/share/zignos/meta/<name>` に小さなマーカーファイルを置く
  (destroot が空だと zpkg がエラーになるため)
- `depends` はコンポーネント名を列挙する。stable / testing と unstable で
  バージョン系列が違うため、必要なら `>=plasma-workspace-6.6` のような
  制約をチャンネルごとに付ける
- `plasma-meta` の `version` は Plasma の版(6.6.7 / 6.8.2)、
  `kde-applications` の `version` は KDE Gear の版(25.04.3 / 26.08.0)に合わせる
- メタパッケージ自体は stage3 / 既定イメージに含めない。`desktop/` から
  ユーザーが選んでインストールする

## 6. チャンネル戦略

```
stable/desktop    Plasma 6.6 LTS + Gear 25.04.3
testing/desktop   Plasma 6.6 LTS + Gear 25.04.3(次期 stable の検証)
unstable/desktop  Plasma 6.8 latest + Gear 26.08 latest
```

- stable / testing は **LTS 固定**。LTS のポイントリリースだけを
  testing → stable に昇格する
- unstable は **最新追従**。Plasma / Qt / KF6 / Gear の最新安定版を入れ、
  新しい LTS が出るまで stable に戻さない
- `core/` / `main/` はチャンネル間で同一内容を維持する。Qt / KF6 / Plasma /
  Gear / Mesa / Wayland などデスクトップ専用の依存は `desktop/` に置く
- チャンネル切り替えは大規模なアップグレードになる。`zpkg upgrade -p` の
  差分、`upgrade_warning`、ダウングレード確認を必須にする
- レシピ数がチャンネルで異なる可能性があるため、リリースマニフェストの
  `recipes.per_channel` はチャンネル別の値へ拡張する

## 7. 依存インベントリ

すべてを新規にレシピ化する。再利用できる既存パッケージは末尾にまとめる。
件数は設計時点の概算で、実装時に分割・統合する。

### L0: セッション・システム基盤(約 10)

`linux-pam` / `elogind` / `polkit` / `upower` / `accountsservice` /
`xdg-user-dirs` / `xdg-utils` / `shared-mime-info` / `desktop-file-utils` /
`hicolor-icon-theme`

- `linux-pam` は PAM モジュール、`/etc/pam.d` の土台
- `elogind` は `pam_elogind.so` を含めてビルドする
- `polkit` は elogind のセッション追跡を有効にしてビルドする
- `accountsservice` はユーザー切り替え・アイコン表示。初版では任意

### L1: グラフィックス・入力(約 15)

`mesa` / `libdrm` / `libglvnd` / `libepoxy` / `wayland` /
`wayland-protocols` / `libxkbcommon` / `xkeyboard-config` / `libinput` /
`libevdev` / `mtdev` / `pixman` / `libdisplay-info` / `hwdata` /
`vulkan-loader`(任意)

- PoC の Mesa は `virgl` + `softpipe` を中心にし、LLVM 依存を避ける
- 実機 AMD 対応時に `radeonsi` + LLVM、Intel は `iris` を追加する
- XWayland を有効にする段階で X11/xcb ライブラリ(約 15)を追加する

### L2: フォント・画像(約 8)

`freetype` / `harfbuzz` / `fontconfig` / `libpng` / `libjpeg-turbo` /
`noto-fonts` / `noto-fonts-cjk` / `dejavu-fonts`

- 日本語デスクトップのため **Noto CJK は必須**
- `hicolor-icon-theme` と Breeze アイコンは Plasma 側で導入

### L3: Qt(stable/testing 6.8 LTS / unstable 6.11)(約 12)

`icu` / `qtbase` / `qtdeclarative` / `qtsvg` / `qtwayland` /
`qtshadertools` / `qt5compat` / `qttools` / `qtimageformats` /
`qtpositioning` / `qtlocation` / `qtmultimedia`(任意)

- `qtbase` は Wayland クライアント、OpenGL、fontconfig、DBus を有効化
- X11 は初版では無効(`-no-xcb`)。XWayland 導入時に再有効化を検討
- Qt 6.8 / 6.11 と既存 OpenSSL 4.0.1 の互換性は実装時に configure で確認する
- unstable は Qt 6.11 系を使い、stable/testing は Qt 6.8 LTS を固定する
- QtWebEngine は入れない(Help Center などの一部機能は後回し)

### L4: KDE Frameworks(stable/testing 6.18 / unstable 6.32)(約 40)

ECM と Tier 1〜3 のサブセット。stable/testing は KF6 6.18、unstable は
最新の KF6 を使う。Plasma 6.6 が必要とするものを基準に絞る。

- Tier 1: `KCoreAddons` `KConfig` `KI18n` `KDBusAddons` `KWidgetsAddons`
  `KWindowSystem` `KItemViews` `KCompletion` `KCodecs` `KArchive`
  `KSyntaxHighlighting` `KAuth` `KGuiAddons` `KColorScheme` `KIconThemes`
  `KService` `KSvg` `KImageFormats` `KUnitConversion` `KIdleTime`
  `KUserFeedback` `KWallet`
- Tier 2: `KConfigWidgets` `KGlobalAccel` `KNotifications` `KJobWidgets`
  `KIO` `KTextWidgets` `KXmlGui` `KBookmarks` `KCMUtils` `KPackage`
  `KDeclarative` `KNewStuff` `KStatusNotifierItem` `KNotifyConfig`
  `KRunner` `KItemModels` `KCrash` `KPeople` `KPrison` `ThreadWeaver`
  `KTextEditor` `KFileMetaData` `KExiv2`
- 追加: `Kirigami` `KirigamiAddons` `KDocTools`(任意) `Sonnet`(任意)
- `KIO` のビルドには多くの Tier 1/2 が必要。ビルド順は依存で自動化する

### L5: Plasma(stable/testing 6.6 LTS / unstable 6.8)(約 28)

`libplasma` / `plasma-activities` / `plasma-activities-stats` /
`plasma-wayland-protocols` / `kdecoration` / `kscreen` / `kscreenlocker` /
`kwin` / `kpipewire` / `layer-shell-qt` / `plasma-workspace` /
`plasma-desktop` / `plasma-integration` / `plasma5support` /
`qqc2-desktop-style` / `breeze` / `breeze-icons` / `systemsettings` /
`kinfocenter` / `kde-cli-tools` / `kmenuedit` / `kglobalacceld` /
`kactivitymanagerd` / `plasma-nm` / `plasma-pa` / `powerdevil` /
`polkit-kde-agent` / `xdg-desktop-portal-kde`

- stable/testing は Plasma 6.6 LTS、unstable は Plasma 6.8 系を使う
- `kwin` は Wayland バックエンドを有効化。初版は `KWIN_BUILD_X11=OFF`
- `kscreenlocker` は PAM を使用する
- `plasma-nm` は既存 NetworkManager と `NetworkManagerQt` を使用
- `plasma-pa` は PulseAudio API(`libpulse`)経由で PipeWire に接続する

### L6: 音声・ネットワーク・電源(約 12)

`alsa-lib` / `alsa-ucm-conf` / `pipewire` / `wireplumber` /
`pulseaudio`(libpulse)/ `pulseaudio-qt` / `libcanberra` /
`bluez` / `bluez-qt` / `power-profiles-daemon` /
`libarchive` / `poppler` / `exiv2`(KDE アプリ個別依存)

- カーネルに `CONFIG_SND*` が無いため、先にカーネル設定を追加する
- PipeWire の PulseAudio 互換サーバーを使い、`plasma-pa` から制御する
- Bluetooth は初版では任意。`bluedevil` を入れる場合に bluez を追加

### L7: ログイン・ポータル(約 8)

`plasma-login-manager` / `xdg-desktop-portal` / `xdg-desktop-portal-kde` /
`xdg-utils`(L0 と統合可)/ `polkit-kde-agent`(L5 と統合可)/
`kglobalacceld`(L5 と統合可)/ `kactivitymanagerd`(L5 と統合可)

- 最初はコンソールから `startplasma-wayland` で起動し、次に PLM を追加する
- PLM は 6.6.3 以降(CVE-2026-25710 修正)を固定する
- PLM が不安定な場合は SDDM を代替にする

### 既存で再利用するもの

`dbus` / `glib` / `expat` / `zlib` / `openssl` / `pcre2` / `ncurses` /
`libcap` / `util-linux` / `eudev` / `NetworkManager` / `linux-firmware` /
`libffi` / `readline` / `python3`(ビルド補助)/ `perl`(ビルド補助)

## 8. OpenRC との統合

### サービス順序

```
dbus (system bus)
  → elogind
    → polkit
      → upower
        → display-manager (Plasma Login Manager)
```

- `dbus` は既存の `messagebus` サービス
- `elogind` は `/run/user/<uid>` と seat を作る。PAM モジュールとセットで導入
- `polkit` は elogind のセッションを認識するようにビルド
- `upower` は powerdevil の前提。初版では任意
- `display-manager` は PLM の OpenRC サービス。SDDM の場合は `sddm`

### PAM の扱い(重要)

現在の ZIGNOS は **PAM を使っていない**。`shadow` / `util-linux` /
`openssh` / `sudo` は PAM 無効でビルドされている。Plasma では
`kscreenlocker` と PLM が PAM を使い、elogind のセッション作成にも
`pam_elogind.so` が必要になる。

設計方針:

1. **PoC 段階**: `linux-pam` を `desktop/` に置き、PLM と kscreenlocker の
   PAM スタックだけを有効にする。既存のコンソール/SSH 認証は変更しない。
2. **製品化段階**: PAM を `core` に昇格し、`shadow` / `util-linux` /
   `openssh` / `sudo` を PAM 有効で再ビルドする。stage3 のパッケージ数は
   54 → 55 程度増えるため、release manifest とドキュメントを更新する。
3. PAM 化後は、コンソールログイン、SSH、sudo、`loginctl` のセッション表示を
   必ず回帰テストする。

### セッション起動

```sh
# ログイン後(PLM または PAM 対応の tty ログイン)
dbus-run-session startplasma-wayland
```

- `XDG_RUNTIME_DIR` は elogind/PAM が設定する
- `XDG_SESSION_TYPE=wayland`、`XDG_CURRENT_DESKTOP=KDE` を設定
- PLM 経由の場合はセッション種別 `plasma` を `/usr/share/wayland-sessions/` に置く

## 9. ビルド戦略

- すべて `desktop/` に配置。`core` / `main` の CLI ツリーは変更しない
- 依存順は zpkg の `depends` / `makedepends` に任せる。Qt/KF/Plasma の
  バージョンは固定し、混在させない
- CMake は `-DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF`、
  `DESTDIR` で destroot へインストール
- `KWin` は初版 `-DKWIN_BUILD_X11=OFF`。XWayland は後から有効化
- `desktop/plasma-meta` を用意し、主要コンポーネントを一括導入できるようにする
- 再現可能ビルドは最初からは保証しない。CMake が埋め込むパス・時刻を確認し、
  後段で `--repro-check` の対象にする
- **ビルド VM の容量が足りない**。2026-11-19 時点で root 98G が 100%、
  `/var/tmp` 36G、`/mnt` の空き 12G。M43 着手前に古い r7–r11 成果物の整理か
  ディスク拡張(200G 目安)を行う
- 想定ビルド時間: 8–15 時間、必要ディスク: 20–30GB

## 10. QEMU での PoC 計画

### 10.1 環境調査(2026-11-19 時点)

- QEMU 10.0.13(Debian)
- `virtio-vga-gl` / `virtio-gpu-gl-pci` / `virtio-keyboard-pci` /
  `virtio-tablet-pci` が利用可能
- `egl-headless` ディスプレイバックエンドが利用可能
- ホストの EGL は GBM/surfaceless で llvmpipe(Mesa 25.0.7)が動作
- Wayland/X11 の EGL プラットフォームはホストに表示環境が無いため未確認

### 10.2 Nested smoke test

まず DRM/elogind を挟まず、ホストの Wayland コンポジタ上で KWin を
nested 起動し、Plasma の UI だけを確認する。KWin の virtual/nested
バックエンド、または PoC 用の headless Weston を使う。目的は
「Qt/KF/Plasma のビルドが揃っているか」の早期確認で、seat 管理は対象外。

### 10.3 DRM/seat test

QEMU で virtio-gpu と入力デバイスを追加し、elogind の PAM セッションから
Plasma を起動する。

```sh
qemu-system-x86_64 \
  -machine accel=kvm -m 4G -smp 4 \
  -device virtio-vga-gl \
  -display egl-headless -vnc :1 \
  -device virtio-keyboard-pci -device virtio-tablet-pci \
  -drive file=/var/tmp/zignos-desktop.img,format=raw,if=virtio \
  -nic user,model=virtio-net-pci
```

- `-vnc` と `egl-headless` の併用が難しい場合は、ホスト側で
  `-display egl-headless` のみにして QMP の `screendump` を使う
- GL が使えない場合は `virtio-vga` + Mesa softpipe へフォールバックする
- ゲストでは PLM または PAM 対応ログインから
  `dbus-run-session startplasma-wayland` を実行する

### 10.4 確認方法

- QMP `screendump` で PPM を取得し PNG に変換して目視確認
- QMP `input-send-event` でキーボード/ポインタを送る
- `loginctl list-sessions` でセッションが active であること
- KWin/Plasma のログに DRM/seat/logind エラーが無いこと
- `plasmashell`、`kwin_wayland`、`kded6` のプロセスが生存していること

### 10.5 完了条件

- パネルとデスクトップが表示される
- ターミナル(Konsole)が起動する
- System Settings が起動する
- ログアウト/再起動が動作する
- 再ログインでセッションが壊れない

## 11. フェーズ計画

| # | 内容 | 完了条件 |
|---|---|---|
| M42 | 設計調査(本ドキュメント) | バージョン・依存・メタ分離・チャンネル方針・PoC 手順の確定 |
| M43 | 基盤(PAM/elogind/polkit/Wayland/Mesa/フォント/Qt6)+ メタレシピの骨格 | Qt6 QML サンプルが headless で起動。DRM/seat の単体確認 |
| M44 | KF6 + KWin + Plasma 最小 + `plasma-meta` | QEMU で `startplasma-wayland` が起動し、パネル/デスクトップを確認 |
| M45 | フル Plasma(PLM/音声/NM/電源/設定)+ `kde-applications` | ログイン → 設定/ネットワーク/音声/アプリ/ログアウトが動作 |
| M46 | 配布物(イメージ/ISO/実機/LTS 移行) | 実機 GPU で起動、stable/testing の LTS と unstable の最新系を配布 |

M43 以降は依存が多く、1 フェーズで完結しない可能性がある。各フェーズで
「動く最小構成」を積み上げ、動かないパッケージは次フェーズへ送る。

## 12. リスク

| リスク | 影響 | 対策 |
|---|---|---|
| 新規レシピ約 120–140 | 実装・検証が長期化 | LTS に絞り、PoC は最小構成から |
| ビルド VM のディスク不足 | ビルド不能 | 古い成果物の削除、200G への拡張 |
| Qt 6.8 と OpenSSL 4.0.1 / ICU の互換性 | Qt の configure 失敗 | 実装時に configure ログを確認。必要なら OpenSSL 3 併存 |
| Mesa の LLVM 依存 | ビルド時間増 | PoC は virgl/softpipe。実機 AMD で LLVM を追加 |
| PAM 化の回帰 | コンソール/SSH/sudo の破壊 | PoC は desktop 限定。製品化時に回帰テスト |
| PLM の CVE | ローカル権限昇格 | 6.6.3 以降を固定。問題時は SDDM |
| KWin の logind 依存 | Wayland セッションが起動しない | elogind を必須にし、seatd を併用しない |
| KF/Plasma/Qt の版ずれ | ビルド/実行時破損 | バージョン表を固定し、依存で順序を強制 |
| stable/testing と unstable のレシピ分岐 | チャンネル切替時の大規模更新・保守二重化 | desktop のみ分岐し、core/main は共有。LTS と最新の差分を文書化 |
| KDE Gear の LTS が無い | stable のアプリが古くなる | Qt 6.8 で動く最新(25.04.3)を固定し、次期 LTS で更新 |
| Plasma 6.8 の Wayland 専用化 | 将来の移行で X11 が消える | 6.6 LTS の間に Wayland を完成させる |
| 再現性の低下 | ビルド差 | CMake の埋め込みパス/時刻を調査し、後段で対応 |

## 13. 未決事項

- PAM を最初から `core` に置くか、PoC では `desktop` に限定するか
- PLM を最初から使うか、コンソール起動で検証してから追加するか
- XWayland を初版に含めるか、Wayland ネイティブのみで始めるか
- 音声を libpulse 経由にするか、PipeWire の PulseAudio 互換のみで始めるか
- `kde-applications` の essential セットに何を含めるか(フルセットはサブメタへ)
- stable/testing の Gear を 25.04.3 で固定してよいか(25.08 以降は Qt 6.9 要求)
- unstable の KDE 最新版をどのタイミングで取り込むか(Plasma 6.8 → 6.9)
- デスクトップ入りイメージを既存イメージと分けるか、別 ISO にするか
