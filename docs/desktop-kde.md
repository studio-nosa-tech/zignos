# KDE Plasma 6 (Wayland) デスクトップ設計

- 状態: **M50 完了(2026-11-21)** — Spectacle / kio-extras を全チャンネルに追加
- 対象: `desktop/` カテゴリ(現在 stable 211 / testing・unstable 220 レシピ。うちメタ 2)
- 前提: OpenRC、zpkg、ソースビルド、stage3 は CLI の最小ベースのまま

ZIGNOS に最初のデスクトップ環境として KDE Plasma 6 を Wayland で導入するための
設計メモ。実装前に、依存の規模・OpenRC との統合・PAM/elogind の扱い・
QEMU での検証方法を確定させる。**M43 でセッション基盤・Wayland・入力・
フォント・Mesa・Qt6 を追加し、M44 で KF6・KWin・Plasma 最小構成を実装した。**
実装結果と既知の問題は「14. M44 実装結果」にまとめる。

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

チャンネルは **Stable = 安定/LTS、Testing = 最新安定版、Unstable = さらに挑戦的**の
3段階にする。変更は必ず **Unstable → Testing → Stable** の順に検証し、
逆流させない。

- **Stable**: Linux LTS と KDE LTS を採用する。長期サポートと保守性を優先する
- **Testing**: Linux と KDE の最新安定版(またはそれに準ずるもの)を採用する
- **Unstable**: Testing よりさらに新しく、RC / beta / mainline / git snapshot を
  含む挑戦的な構成にする

| コンポーネント | Stable(LTS/安定) | Testing(最新安定) | Unstable(挑戦的) |
|---|---|---|---|
| Linux kernel | **6.18.x LTS**(6.18.64 系) | **7.3.x**(7.3.3 系) | **7.4-rc / mainline** |
| KDE Plasma | **6.4.5**(Qt 6.8 LTS 対応) | **6.8.2** | **6.9 dev / beta / RC** |
| Qt | **6.8.5 LTS** | **6.11.0** | **6.12 dev / beta** |
| KDE Frameworks | **6.18.0** | **6.32.0** | **6.33 / master** |
| KDE Gear(アプリ) | **25.04.3** | **26.08.0** | **26.12 beta / master** |
| Wayland | 1.25.0 | 最新安定版 | git snapshot |
| wayland-protocols | 1.49 | 最新安定版 | git snapshot |
| Mesa | 26.2.7 | 26.3.1 | 27.0 dev / git |
| elogind | 257.16 | 257.16(共有) | 最新 / git |
| Linux-PAM | 1.7.3 | 1.7.3(共有) | 最新 / git |
| polkit | 128 | 128(共有) | 最新 / git |
| PipeWire | 1.6.7 | 最新安定版 | git snapshot |
| WirePlumber | 0.5.19 | 最新安定版 | git snapshot |
| Plasma Login Manager | 6.6 以降(M45 では未使用) | 6.8.2 | 6.9 dev / beta |
| NetworkManager | 1.58.1 | 最新安定版 | git snapshot |
| カーネル設定 | LTS 向け | 最新向け | mainline 向け |

### 昇格の考え方

- 新機能・新バージョンはまず **Unstable** に入れる
- Unstable でビルド・起動・主要操作が通ったら **Testing** へ昇格する
- Testing で十分に検証された変更だけを **Stable** へ入れる
- Stable は LTS ブランチなので、Testing の最新版がそのまま Stable になるわけでは
  ない。**同じ修正・機能を Stable の LTS 系へバックポートする**形で反映する
- Stable の LTS ポイントリリースも、先行して Unstable / Testing で検証した
  同等の変更を確認してから適用する。**Stable → Testing → Unstable の逆流は禁止**
- セキュリティ修正で緊急を要する場合も、少なくとも Testing での確認を経て
  Stable へ入れる。例外を作る場合は理由と影響を記録する

KDE Gear には Plasma のような LTS 版が無い。そのため Stable では
**Qt 6.8 LTS / KF6 6.18 でビルドできる最新の Gear(25.04.3)** を固定し、
Testing は最新安定版(26.08.0)、Unstable は次期版(26.12 beta)を追従する。

> バージョンは設計時点の候補。実装時は各 tarball の `CMakeLists.txt` と
> KDE / kernel.org のリリースノートで最低要件を再確認し、パッチ版を固定する。

> **Stable の Plasma は 6.4.5 に固定した。** Plasma 6.6 系は Qt 6.10 と
> KF6 6.22 を要求し、Qt 6.8 LTS の Stable 基盤と組み合わせられない。
> Qt 6.10 / KF6 6.22 への移行は Testing / Unstable 側で先に検証し、
> Stable へは LTS の更新としてバックポートする。6.4.5 は Qt 6.8 と
> KF6 6.14 以降でビルドでき、実装時の KF6 は 6.18.0。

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
- `depends` はコンポーネント名を列挙する。Stable / Testing / Unstable で
  バージョン系列が違うため、必要なら `>=plasma-workspace-6.6` のような
  制約をチャンネルごとに付ける
- `plasma-meta` の `version` は Plasma の版(Stable 6.6.7 / Testing 6.8.2 /
  Unstable 6.9 dev)、`kde-applications` の `version` は KDE Gear の版
  (Stable 25.04.3 / Testing 26.08.0 / Unstable 26.12 beta)に合わせる
- メタパッケージ自体は stage3 / 既定イメージに含めない。`desktop/` から
  ユーザーが選んでインストールする

## 6. チャンネル戦略

```
stable/     Linux 6.18 LTS + Plasma 6.6 LTS + Gear 25.04.3
testing/    Linux 7.3 最新安定 + Plasma 6.8 最新安定 + Gear 26.08
unstable/   Linux 7.4-rc/mainline + Plasma 6.9 dev/beta + Gear 26.12 beta
```

> 現行のレシピツリーは全チャンネル Linux 7.1.8 のまま。M43 で
> stable = 6.18 LTS、testing = 7.3、unstable = 7.4-rc/mainline に分岐する。

- **Stable** は LTS / 安定版を固定する。Linux は 6.18 LTS、KDE は Plasma 6.6 LTS
- **Testing** は Linux / KDE の最新安定版を採用する。現在は Linux 7.3、
  Plasma 6.8、Qt 6.11、KF6 6.32、Gear 26.08
- **Unstable** は Testing よりさらに新しく、Linux mainline / RC、Plasma 6.9
  dev/beta、Qt 6.12 dev/beta、KF6 master、Gear 26.12 beta を含む
- **昇格順は Unstable → Testing → Stable**。逆流させない
- Stable は LTS ブランチのため、Testing の最新版をそのまま取り込むのではなく、
  検証済みの修正を LTS へバックポートする。LTS ポイントリリースも
  Unstable / Testing で先行検証した同等の変更を確認してから適用する
- `core/linux` はチャンネルごとに系列が異なる。その他の `core/` / `main/` は
  原則共有し、必要になったものだけ分岐させる
- `desktop/` は Qt / KF6 / Plasma / Gear の系列ごとに分岐する
- チャンネル切り替えは大規模なアップグレードになる。`zpkg upgrade -p` の
  差分、`upgrade_warning`、ダウングレード確認を必須にする
- レシピ数・バージョンがチャンネルで異なるため、リリースマニフェストの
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

### L3: Qt(Stable 6.8 LTS / Testing 6.11 / Unstable 6.12 dev)(約 12)

`icu` / `qtbase` / `qtdeclarative` / `qtsvg` / `qtwayland` /
`qtshadertools` / `qt5compat` / `qttools` / `qtimageformats` /
`qtpositioning` / `qtlocation` / `qtmultimedia`(任意)

- `qtbase` は Wayland クライアント、OpenGL、fontconfig、DBus を有効化
- X11 は初版では無効(`-no-xcb`)。XWayland 導入時に再有効化を検討
- Qt 6.8 / 6.11 と既存 OpenSSL 4.0.1 の互換性は実装時に configure で確認する
- Stable は Qt 6.8 LTS、Testing は Qt 6.11、Unstable は Qt 6.12 dev/beta を使う
- QtWebEngine は入れない(Help Center などの一部機能は後回し)

### L4: KDE Frameworks(Stable 6.18 / Testing 6.32 / Unstable 6.33/master)(約 40)

ECM と Tier 1〜3 のサブセット。Stable は KF6 6.18、Testing は 6.32、
Unstable は 6.33 / master を使う。Plasma 6.6 が必要とするものを基準に絞る。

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

### L5: Plasma(Stable 6.6 LTS / Testing 6.8 / Unstable 6.9 dev)(約 28)

`libplasma` / `plasma-activities` / `plasma-activities-stats` /
`plasma-wayland-protocols` / `kdecoration` / `kscreen` / `kscreenlocker` /
`kwin` / `kpipewire` / `layer-shell-qt` / `plasma-workspace` /
`plasma-desktop` / `plasma-integration` / `plasma5support` /
`qqc2-desktop-style` / `breeze` / `breeze-icons` / `systemsettings` /
`kinfocenter` / `kde-cli-tools` / `kmenuedit` / `kglobalacceld` /
`kactivitymanagerd` / `plasma-nm` / `plasma-pa` / `powerdevil` /
`polkit-kde-agent` / `xdg-desktop-portal-kde`

- Stable は Plasma 6.6 LTS、Testing は 6.8 系、Unstable は 6.9 dev/beta を使う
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

### 11.1 M43 の実装状況(2026-11-19)

build VM の chroot でビルド・インストールまで確認した。

- **セッション**: linux-pam 1.7.3 / elogind 257.16 / polkit 128 / duktape 2.7.0。
  `initscripts` r17 が elogind/polkit の OpenRC サービスと polkitd アカウントを持つ。
  chroot で `loginctl show-seat seat0` と polkitd の D-Bus 登録を確認
- **Wayland**: wayland 1.25.0 / wayland-protocols 1.49 / libxkbcommon 1.13.2 /
  xkeyboard-config 2.45。`wayland-scanner` と `xkbcli compile-keymap` を確認
- **入力・DRM**: libdrm 2.4.134 / libevdev 1.13.4 / mtdev 1.1.7 /
  libinput 1.32.0 / pixman 0.46.4。`libinput` の udev ルールを確認
- **フォント**: libpng 1.6.59 / libjpeg-turbo 3.2.1 / freetype 2.15.0 /
  harfbuzz 15.1.0 / fontconfig 2.18.3 / DejaVu 2.37。`fc-list` / `fc-match` を確認
- **グラフィックス**: libglvnd 1.7.0 + Mesa 26.2.7(virgl / softpipe、LLVM なし、
  Vulkan なし)。EGL 1.5 / OpenGL ES 3.1(softpipe)の初期化とコンテキスト生成を確認
- **Qt**: qtbase 6.8.5(xcb/GLX 無効、EGL + OpenGL ES 2、OpenSSL/ICU 無効)、
  qtshadertools 6.8.5、qtdeclarative 6.8.5。`QT_QPA_PLATFORM=offscreen` +
  software backend で QML サンプルが起動(`QML_OK 6.8.5 320 200`)
- **メタ**: `plasma-meta` / `kde-applications` は依存先を記録した骨格のみ。
  中身は M44 / M45 で追加する

| # | 内容 | 完了条件 |
|---|---|---|
| M42 | 設計調査(本ドキュメント) | バージョン・依存・メタ分離・チャンネル方針・PoC 手順の確定 |
| M43 | 基盤(PAM/elogind/polkit/Wayland/Mesa/フォント/Qt6)+ メタレシピの骨格 | Qt6 QML サンプルが headless で起動。DRM/seat の単体確認 |
| M44 | KF6 + KWin + Plasma 最小 + `plasma-meta` | QEMU で `startplasma-wayland` が起動し、パネル/デスクトップを確認 |
| M45 | フル Plasma(PLM/音声/NM/電源/設定)+ `kde-applications` | 実装済み(2026-11-20 QEMU 実走行、PLM は 6.6 へ) |
| M46 | 配布物(イメージ/ISO/実機/LTS 移行) | 実機 GPU で起動、Stable LTS / Testing 最新安定 / Unstable 挑戦版を配布 |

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
| チャンネル間のレシピ分岐(core/linux + desktop) | チャンネル切替時の大規模更新・保守二重化 | 分岐を core/linux と desktop に限定し、他は共有。LTS / 最新 / 挑戦版の差分を文書化 |
| KDE Gear の LTS が無い | stable のアプリが古くなる | Qt 6.8 で動く最新(25.04.3)を固定し、次期 LTS で更新 |
| Plasma 6.8 の Wayland 専用化 | 将来の移行で X11 が消える | 6.6 LTS の間に Wayland を完成させる |
| 再現性の低下 | ビルド差 | CMake の埋め込みパス/時刻を調査し、後段で対応 |

## 13. 未決事項

- PAM を最初から `core` に置くか、PoC では `desktop` に限定するか
- PLM を最初から使うか、コンソール起動で検証してから追加するか
- XWayland を初版に含めるか、Wayland ネイティブのみで始めるか
- 音声を libpulse 経由にするか、PipeWire の PulseAudio 互換のみで始めるか
- `kde-applications` の essential セットに何を含めるか(フルセットはサブメタへ)
- Stable の Gear を 25.04.3 で固定してよいか(25.08 以降は Qt 6.9 要求)
- Unstable の Plasma 6.9 beta / Linux 7.4-rc をどのタイミングで取り込むか
- デスクトップ入りイメージを既存イメージと分けるか、別 ISO にするか

M44 で確定したもの: **PAM は `core`**、**XWayland は初版から同梱**、
**PLM は M45 まで保留**(コンソール PAM ログインから `startplasma-wayland`)、
**音声は PipeWire 導入まで plasma-pa を入れない**。残りは M45 / M46 で決める。

## 14. M44 実装結果(2026-11-20)

### 実装した範囲

- **Qt 6.8.5**: qtbase / qtdeclarative / qtwayland / qtsvg / qttools /
  qt5compat / qtpositioning / qtlocation / qtsensors / qtshadertools。
  qtbase は xcb・EGL/OpenGL ES 2・OpenSSL ランタイムロードでビルドした
- **KF6 6.18.0**: ECM、KConfig/KCoreAddons/KIO/KCMUtils/KRunner/KWallet/
  KPackage/KDeclarative/KNewStuff/KSvg/… と、attica / qca / libsecret /
  libcanberra / hunspell / qrencode / libwacom / libgudev などの依存
- **Plasma 6.4.5**: layer-shell-qt、kwayland、kdecoration、plasma5support、
  plasma-activities(-stats)、libplasma、libkscreen、libksysguard、
  kglobalacceld、kwin、kscreenlocker、milou、plasma-workspace、
  plasma-desktop、plasma-integration、breeze、qqc2-breeze-style、aurorae、
  kscreen、systemsettings、kactivitymanagerd
- **X11 / フォント / Xwayland**: libxshmfence 1.3.3、libfontenc 1.1.8、
  libXfont2 2.0.7、xkbcomp 1.4.7、Xwayland 24.1.9。ksmserver は
  Wayland セッションでも xcb QPA を強制するため、Xwayland は必須
- **PAM ログイン**: `linux-pam` を `desktop` から `core` へ移し、
  shadow を `--with-libpam` で再ビルド(shadow 4.20.2-r2)。`/etc/pam.d` に
  login/su/passwd/chsh/chfn/newusers/chpasswd と system-auth を用意した
- **Mesa 26.2.7**: `platforms=wayland,x11` と `gallium-drivers=virgl,softpipe`。
  Mesa 26 は X11 プラットフォームを有効にしないと DRI megadriver (`dril`) を
  作らないため、Wayland 専用でも x11 を有効にしている。これで
  `virtio_gpu_dri.so` / `kms_swrast_dri.so` / `swrast_dri.so` が入る

### QEMU での確認

- 36G MBR イメージ、`virtio-vga`、TCG、`noapic` で起動
- tty1 の PAM ログインで elogind セッション `c2`(Seat=seat0)が作られることを確認
- `dbus-run-session -- startplasma-wayland` から
  `kwin_wayland --drm` → `Xwayland` → `ksmserver` → `plasmashell` が起動し、
  パネル(アプリケーションランチャー、タスクマネージャー、システムトレイ、
  時計)とデスクトップを QMP `screendump` で確認した
- QEMU の GPU は virgl なしの `virtio-vga` のため、検証では
  `LIBGL_ALWAYS_SOFTWARE=1` / `MESA_LOADER_DRIVER_OVERRIDE=kms_swrast` を使った。
  virgl 用の `virtio_gpu_dri.so` も導入済みで、`virtio-vga-gl` + `egl-headless`
  では KWin が EGL 1.5 / GL 2.0 コンテキストを作るところまで確認している

### 実装中に判明した必須条件

1. **PAM 対応 login が必要** — PAM 非対応の login では elogind セッションが
   作られず、KWin が DRM を取得できない(`Could not determine the active
   graphical session`)
2. **seat0 のセッションが必要** — シリアル ttyS0 のセッションは Seat が空で
   DRM を取得できない。tty1 のグラフィカル seat で起動する
3. **kactivitymanagerd が必要** — 無いと plasmashell が
   `Aborting shell load: The activity manager daemon is not running` で終了する
4. **Xwayland と xkbcomp が必要** — ksmserver は xcb を強制し、Xwayland が
   無いと DBus に登録されない。Xwayland は起動時に xkbcomp を呼ぶ
5. **kcm_style の起動フックを外した** — `kcminit` phase 0 の kcm_style が
   `krdb` の `xrdb` 呼び出しで戻らず、startplasma が停止する。style KCM 自体は
   System Settings から利用できる。xrdb 経路の修正は M45 で行う
6. **Mesa の DRI megadriver** — `-Dplatforms=wayland` だけでは `dril` が
   ビルドされず、EGL が DRI ドライバを見つけられない

### M45 へ送るもの

- kirigami-addons(kickoff の QML モジュール)と plasma-pa(音量アプレット)
- Plasma の壁紙パッケージ、UDisks2、Plasma Login Manager、PipeWire/WirePlumber
- Xwayland の GLX(Mesa の libGL / gl.pc が未導入のため `-Dglx=false`)
- kcm_style の xrdb ハング修正と、その後の kcminit フック復帰
- PAM 化に伴う SSH / doas / コンソールログインの回帰テスト

### レシピ数

M44 完了時点で各チャンネル **core 77 + main 87 + desktop 169 = 333**。
stable / testing / unstable の 3 チャンネルで同じツリーを維持している。
`linux-pam` が core へ移ったため、stage3 r13 は base の依存閉包に
PAM が加わり 55 パッケージ / 976 MiB になった(r12 は 54)。

## 15. M45 実装結果(2026-11-20)

### 実装した範囲

- **音声** — `alsa-lib 1.2.16`、`libpulse 17.0`(クライアントのみ)、
  `libsndfile 1.2.2`、`pipewire 1.6.7`、`wireplumber 0.5.19`、
  `pulseaudio-qt 1.7.0`、`plasma-pa 6.4.5`。PipeWire は XDG autostart
  (`/etc/xdg/autostart/wireplumber.desktop` → `zignos-pipewire-session`)から
  `pipewire` + `pipewire-pulse` + WirePlumber を起動する。QEMU の
  `intel-hda` + `hda-duplex` で `pactl` の既定 sink と `wpctl` の
  Built-in Audio を確認した。カーネル r6 で `CONFIG_SOUND=m` / `CONFIG_SND=m`、
  HDA(Realtek/Analog/HDMI)、USB Audio、virtio-snd、dummy をモジュール化
- **NetworkManager** — `networkmanager 1.58.1-r5` で `-Dpolkit=true`、
  `plasma-nm 6.4.5`、`modemmanager 1.24.2` + `modemmanager-qt 6.18.0`。
  `nmcli device status` で eth0 接続、plasma-nm のトレイアイコンを確認
- **電源** — `upower 1.91.5`、`powerdevil 6.4.5`。system bus が messagebus で
  動くため D-Bus アクティベーションでは root に setuid できず、`upower` を
  OpenRC サービスとして root で起動する。`upower -d` と powerdevil の起動を確認
- **アプリ/設定** — `kirigami-addons 1.7.0`、`plasma-workspace-wallpapers`、
  `polkit-kde-agent-1`、Konsole / Dolphin / KCalc / Filelight 25.04.3。
  `plasma-meta` を実コンポーネントに更新し、`kde-applications` は 4 アプリに絞った
- **GLX** — `libglvnd` を X11/GLX 有効で再ビルド、Mesa 26.2.7-r2 を
  `-Dglx=dri` + `libXxf86vm` で再ビルド、Xwayland 24.1.9-r1 を `-Dglx=true` に。
  Xwayland 上で小さな GLX プログラムを実行し **GLX 1.4** を確認
- **kcm_style** — `xrdb 1.2.2` を追加し、plasma-workspace r2 で
  `kcm_style_init.so` を復帰。M44 の xrdb ハングは再現せず、Plasma が通常起動
- **PAM/OpenRC** — linux-pam r2 に `system-login` / `system-local-login` を追加。
  initscripts r20 に SDDM 用アカウント。コンソール PAM ログイン、SSH の
  パスワードログイン、`doas` の回帰を確認
- **イメージ生成** — `make-image.sh` の tar exclude を `./sys` などルート直下に
  アンカー。`--exclude=sys` が `/usr/include/sys` を消してインストール先で
  コンパイル不能になる問題を修正

### グラフィカルログイン(PLM / SDDM)

**Plasma Login Manager は Plasma 6.6 以降にしか存在せず、Qt 6.10 / KF6 6.22 を
要求する。** 現在の Qt 6.8.5 / KF6 6.18 / Plasma 6.4.5 ではビルドできない。
SDDM 0.21 は Qt 6 + elogind でビルドし、`/etc/init.d/sddm` と
`CompositorCommand=kwin_wayland --drm` の設定を用意したが、QEMU では
Wayland greeter が起動直後に終了し、ログイン画面を出せなかった。
M45 は **コンソール PAM ログイン + `startplasma-wayland`** を正式手順とし、
グラフィカルログインは M46 の Plasma 6.6 移行時に PLM で再検証する。
SDDM レシピは experimental として `desktop/sddm` に残す。

### M45 の確認結果

- tty1 の PAM ログインで elogind セッション `c1`(seat0)が作られる
- `startplasma-wayland` → KWin(DRM)→ Xwayland → ksmserver → plasmashell
- 壁紙、パネル(Kickoff / タスクマネージャー / トレイ / 時計)をスクリーンショットで確認
- Konsole / Dolphin / KCalc / Filelight を Wayland セッションで起動
- `pactl info` が PipeWire 1.6.7 の PulseAudio サーバーに接続し、
  HDA の Analog Stereo sink を列挙
- `nmcli` で eth0 接続、plasma-nm のトレイアイコン
- UPower デーモンと powerdevil の起動、`upower -d`
- Xwayland GLX 1.4

### M46 へ送るもの

- Plasma 6.6 LTS(Qt 6.10 / KF6 6.22)への移行と Plasma Login Manager
- SDDM Wayland greeter の再検証(6.6 で不要になる想定)
- UDisks2 と Kate / Ark / Gwenview / Okular / Spectacle / KWalletManager /
  kio-extras
- デスクトップ入りイメージ/ISO、実機 GPU、PipeWire の Bluetooth/RTKit 連携

### レシピ数

M45 完了時点で各チャンネル **core 77 + main 87 + desktop 195 = 359**
(3 チャンネル合計 1077)。

## 16. M46 実装結果(UDisks2 + KDE アプリ、2026-11-20 進行中)

M45 のデスクトップに、リムーバブルメディア用の UDisks2 と KDE アプリを追加した。
M46 全体のうち、デスクトップ入りイメージ/ISO、実機 GPU、Plasma 6.6/PLM は
次の増分に残している。

### UDisks2

`udisks2 2.10.2` は libblockdev の part / fs / loop / swap / mdraid / crypto /
nvme プラグインを必須とする。このため次のスタックを追加した。

- `libatasmart 0.19` — ATA S.M.A.R.T.
- `libblockdev 3.2.2` — part(libfdisk)/ fs(libmount, blkid, ext2fs)/ loop /
  swap / mdraid(bytesize)/ crypto(cryptsetup)/ nvme(libnvme)
- `cryptsetup 2.8.8` — OpenSSL backend、内蔵 Argon2。SSH token /
  verity / integrity / asciidoc は無効
- `lvm2 2.03.44` — libdevmapper のため。systemd / SELinux / readline /
  lvmpolld / libaio / libnvme 連携は無効
- `libnvme 1.16.2` — JSON / keyutils / OpenSSL / D-Bus / io_uring / docs /
  tests / examples 無効
- `json-c 0.19`、`keyutils 1.6.3`、`libbytesize 2.12`

`udisks2` は systemd unit / tmpfiles を無効にし、D-Bus activation
(`org.freedesktop.UDisks2`)で起動する。`post_install` で
`/var/lib/udisks2` を作成。chroot で `StartServiceByName` が成功し、
`udisksctl status` が応答することを確認した。`plasma-meta` に `udisks2` を
追加した。

### KDE アプリ

- **Ark 25.04.3** — `libarchive 3.8.11` を追加。KF6DocTools はツリーに無いため、
  CMakeLists から DocTools 必須指定と `doc/` を外してビルド
- **Kate 25.04.3** — KF6TextEditor 6.18.0 / QtSpeech 6.8.5 を追加。
  DocTools は optional
- **Gwenview 25.04.3** — `exiv2 0.28.9`、`lcms2 2.16`、
  `kImageAnnotator 0.7.2`、`kColorPicker 0.3.1`。後者 2 つはタグが Qt5 既定の
  ため、Qt6 対応 master スナップショットを `BUILD_WITH_QT6=ON` でビルド
- **Okular 25.04.3** — `poppler 25.04.0`(Qt6 frontend のみ)。DocTools /
  Wallet / Spectre / KExiv2 / DjVu / EPub / Mobipocket / Discount / Phonon /
  PlasmaActivities / TTS は `FORCE_NOT_REQUIRED_DEPENDENCIES` で無効化
- **KWalletManager 25.04.3** — `BUILD_DOC=OFF`

`kde-applications` は Konsole / Dolphin / KCalc / Filelight / Kate / Ark /
Gwenview / Okular / KWalletManager の 9 アプリに更新(r2)。各アプリは
`--version` と `QT_QPA_PLATFORM=offscreen` で起動を確認した。

### デスクトップ入りイメージ(QEMU 検証)

M46 のスタックを載せた **BIOS/MBR の検証用イメージ**を作成し、QEMU で起動した。

- イメージ: `/var/tmp/zignos-m46.img`(16 GiB  sparse、実使用 8.8 GiB、
  ext4、GRUB 2.14、`zignos-m46` ホスト名)
- 構築: build VM の開発 chroot(`/mnt`)から `make-image.sh` で生成。
  **開発ツールを含む検証用**で、配布用のクリーンイメージではない
- 起動: GRUB → kernel 7.1.8 + initramfs → OpenRC → dbus / elogind / polkit /
  NetworkManager / sshd / upower が起動
- tty1 の PAM ログイン(`test`、`video` グループ)→ elogind セッション
  c1(Seat=seat0)→ `LIBGL_ALWAYS_SOFTWARE=1 MESA_LOADER_DRIVER_OVERRIDE=kms_swrast`
  付き `dbus-run-session -- startplasma-wayland` で KWin / plasmashell が起動し、
  壁紙とパネルを QMP `screendump` で確認
- `udisksctl status` が `vda`(virtio)と `sr0`(QEMU DVD-ROM)を列挙し、
  UDisks2 の D-Bus 起動が実機相当の環境で動作
- Kate / Ark / Gwenview / Okular / KWalletManager のウィンドウを Plasma 上で確認。
  Gwenview は TCG の初回起動で一時的に "Not Responding" になったが、
  再起動後は正常に表示された
- 注意: 画面は idle で powerdevil により DPMS オフになるため、検証では
  powerdevil を停止するか短時間で操作する。UEFI 版、クリーンな配布用イメージ、
  ISO は次の増分

### クリーンなデスクトップイメージ(QEMU 検証)

stage3 r15 を展開しただけの root に `plasma-meta` と `kde-applications` を
binpkg からインストールし(291 パッケージ、ビルドツールなし)、
`/var/tmp/zignos-m46-clean.img` を生成した。

- イメージ: 10 GiB sparse(実使用 6.4 GiB)、ext4、GRUB 2.14(BIOS/MBR)。
  sha256 `aa7b4065927b43aaaa22f0a674dece9be3d56b0f79a0eb08dd3cb117250ae625`
- QEMU(TCG / virtio-vga / kms_swrast)で tty1 の PAM ログイン →
  `startplasma-wayland` を実行し、壁紙・パネル・時計(フォント描画)を確認。
  Kate / Ark / Dolphin のウィンドウ、`udisksctl status`(`vda` / `sr0`)も動作した
- 初回起動は QML キャッシュ生成のため TCG で 1〜2 分かかる。2 回目以降は速い

クリーンな root を起動して初めて、開発 chroot では見えなかった実行時依存の
欠落が見つかった。いずれもレシピの依存関係を修正し、クリーン root の
ELF 3,582 ファイルを走査して未解決 soname が 0 になったことを確認した。

- **libltdl** — libcanberra の PulseAudio backend が `libltdl.so.7` を要求。
  `libtool` を `--enable-ltdl-install` でビルドし、`libcanberra` が依存
- **Xwayland** — `kwin` の依存に `xwayland` が無く、KWin が Xwayland の起動を
  待ち続けて plasmashell が起動しなかった。`kwin` に `xwayland` を追加
- **xkbcomp** — Xwayland がキーマップ生成に `xkbcomp` を実行するため、
  `xwayland` の依存に追加
- **フォント** — DejaVu が無く全 UI 文字が豆腐になった。`plasma-meta` に
  `dejavu-fonts` を追加し、`fc-cache -f` を post_install で実行
- **日本語フォント** — DejaVu は CJK 非対応のため、IPAex Gothic / Mincho を
  `ipaex-fonts` として追加し `plasma-meta` から依存。`fc-match :lang=ja` が
  `IPAexGothic` を返し、Kate で日本語ファイルが正しく表示されることを確認
- **shared-mime-info** — MIME データベースが無く、KService が
  `Service type not found` を大量に出していた。`shared-mime-info 2.4` を
  `desktop/` に追加して `kservice` から依存し、`update-mime-database` を
  post_install で実行。Dolphin がファイル種別とアイコンを正しく表示することを
  確認した
- **KF6/Plasma の依存** — `kiconthemes` → `breeze-icons`、
  `breeze` → `frameworkintegration`、`kwin` → `kglobalacceld` / `qttools`、
  `plasma-workspace` → `kunitconversion`、`libksysguard` → `lm-sensors`、
  `python3` → `mpdecimal`
- `kglobalacceld` は起動しても `org.kde.kglobalaccel` を KWin が既に所有して
  いるため終了する(Plasma 6.4 では KWin がグローバルショートカットを提供)。
  パッケージ自体は KWin がリンクする `libKGlobalAccelD` のために必要

### 次の増分へ

- **Spectacle** — OpenCV(core/imgproc)と XCB-util 群を要求するため保留
- **kio-extras** — 任意依存が多いため保留
- **配布用イメージ/ISO** — クリーン root の BIOS イメージは確認済み。
  UEFI 版、ISO、初回セットアップ(ユーザー作成)は次の増分
- **Plasma 6.6 LTS + PLM** — Qt 6.10 / KF6 6.22 への移行
- **実機 GPU** — Intel / AMD での KWin 検証

### レシピ数

M46 完了時点で各チャンネル **core 77 + main 98 + desktop 205 = 380**
(3 チャンネル合計 1140)。

## M47: チャンネル別デスクトップスタック

M47 では stable / testing / unstable のパッケージ系列を実際に分岐させた。
デスクトップの目標は次のとおり。

| | Qt | KF6 | Plasma | KDE Gear | Mesa |
|---|---|---|---|---|---|
| stable | 6.8.5 (LTS) | 6.18 | 6.4.5 | 25.04.3 | 26.2.7 |
| testing | 6.11.3 | 6.32 | 6.8.3 | 26.08.3 | 26.3.1 |
| unstable | 6.11.3 | 6.32 | 6.8.3 | 26.11.80 beta | 26.3.1 |

KF6 6.33、Plasma 6.9、Qt 6.12 は Plasma 6.9 と組み合わせる前提のため、
unstable ではまだ採用しない。Qt 6.12 を入れた検証では KWin 6.8.3 が
`libgallium` 内で segfault した(Qt 6.11 でビルドした KWin でも同じ)。
Mesa main snapshot(27.0.0-devel)も同じ `sp_find_cached_tile` で落ちたため、
unstable の Mesa は Testing と同じ 26.3.1 にフォールバックした。
Plasma 6.9 が公開されたら KF6 6.33 / Plasma 6.9 / Qt 6.12 を同時に
Unstable → Testing の順で昇格する。現時点の unstable の差分は
Linux 7.4-rc3 と Gear 26.11.80 beta で、デスクトップの QEMU 検証は
実 GPU または Plasma 6.9 投入時に再開する。

### Unstable のビルド検証

- Linux 7.4-rc3 は QEMU で起動確認済み(`uname -r`)
- Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 / Gear 26.11.80 beta / Mesa 26.3.1 を
  ビルドし、unstable root の ELF 3,900 超を走査して未解決 soname 0
- Gear 26.11.80 の 9 アプリは `--version` で起動確認
- QEMU の KWin は softpipe の `sp_find_cached_tile` で segfault するため、
  デスクトップセッションの目視確認は Testing 側で行った

### Testing スタックの QEMU 検証

QEMU(TCG、`virtio-vga`、`kms_swrast`)で tty1 の PAM ログインから
`startplasma-wayland` を実行し、次を確認した。

- 壁紙、パネル(ランチャー、タスクマネージャー、システムトレイ、時計)、
  KRunner(Alt+Space)、Dolphin、Kate が表示され、操作できる
- `udisksctl status` が `vda`(virtio)と `sr0`(QEMU DVD-ROM)を列挙する
- Testing root の ELF 3,882 ファイルを走査し、未解決 soname は 0

### Testing スタックで追加したレシピ

- **Union 6.8.3** — Plasma 6.8 のスタイルエンジン。CSS / PlasmaSVG 入力
  プラグインは無効化し、Rust CSS parser と ryml への依存を避けた
- **libkexiv2 26.08.3** — Plasma の画像壁紙プラグインが EXIF を読むため
- **libssh 0.12.2** — Konsole の SSH 設定解決。KDE Gear 26.08 で必須になった
- **qtkeychain 0.16.0** — plasma-nm が Wi-Fi / VPN の秘密を保存するため
- **kholidays 6.32 / knighttime 6.8.3** — plasma5support と KWin の新依存
- **vulkan-headers / vulkan-loader 1.4.369** — KWin の Vulkan バックエンド
- **shared-mime-info 2.4** — Dolphin の種別表示(M46 から)

### 6.4 → 6.8 移行で判明した問題

- **SOVERSION の変更** — Plasma 6.8 で `libPlasma.so.6 → .8`、
  `libPlasmaActivities.so.6 → .7`、`libprocesscore.so.10 → .11` に上がる。
  6.4 のまま残った plasma-desktop / plasma-integration / plasma-nm /
  plasma-pa / powerdevil / systemsettings / qqc2-breeze-style /
  polkit-kde-agent-1 と plasma5support を `zpkg install -f` で作り直した
- **空の plasmoid ディレクトリ** — Plasma 6.8 は同梱アプレットをコンパイル
  済みプラグインに移したため、6.4 のパッケージディレクトリだけが残ると
  kpackage が metadata 不在で既定パネルを作れない。`plasma-desktop` の
  post_install で metadata を持たないディレクトリを削除する
- **DRM のグループ** — eudev は `card0` を `root:video 0660` にするが、
  `/etc/group` に `video` が無いと実質 root 専用になり、非 root の KWin が
  `failed to open /dev/dri/card0: Permission denied` で出力を掴めない。
  initscripts r22 で `video` / `render` / `input` / `audio` などの標準
  グループを追加した
- **ロック画面の認証** — `unix_chkpwd` に setgid が無く、`/etc/shadow` が
  root 専用だったため、非 root で動く kscreenlocker のパスワード認証が
  必ず失敗した。shadow r3 の post_install で `unix_chkpwd` を
  `root:shadow 2711` にし、`/etc/shadow` / `/etc/gshadow` を
  `root:shadow 0640` にした。initscripts r23 で `shadow` グループ
  (GID 42)を追加し、make-stage3.sh でも同じパーミッションを保証する
- **Konsole** — Gear 26.08 で libssh が必須。**Ark** — `BUILD_DOC=OFF` に
  変更(26.08 で doc の扱いが変わった)

### レシピ数(M47)

stable は **core 77 + main 100 + desktop 205 = 382**、
testing / unstable は **core 77 + main 102 + desktop 209 = 388**。

## M48: グラフィカルログイン(SDDM / PLM)

M48 で SDDM を全チャンネル、Plasma Login Manager を testing / unstable に
追加した。`plasma-meta` は両方をインストールするが、**サービスはどちらか
一方だけ**を有効にする。

```sh
# SDDM を使う場合
rc-update add sddm default
rc-service sddm start

# PLM を使う場合 (testing / unstable)
rc-update add plasmalogin default
rc-service plasmalogin start
```

両方を同時に有効にしない。切り替えるときは先に片方を
`rc-service ... stop` / `rc-update del ... default` する。

### greeter の構成

- **SDDM 0.21.0-r6** — Qt 6 / elogind / `NO_SYSTEMD=ON`。Wayland greeter は
  `kwin_wayland --drm`。`sddm` ユーザー(620)と `/var/lib/sddm` は
  initscripts と post_install が用意する
- **PLM 6.8.3-r1** — 上流の systemd user unit を使わず、
  `/usr/libexec/zignos-plasmalogin-greeter` が `dbus-run-session` の下で
  `kwin_wayland` と `plasma-login-greeter` を起動する。`plasmalogin`
  ユーザー(621)、PAM、`/var/lib/plasmalogin` はパッケージが用意する
- **D-Bus ポリシー** — `org.freedesktop.DisplayManager.conf` は initscripts
  r25 が所有する。SDDM / PLM は自前のコピーを削除する
- **カーソル** — `XCURSOR_THEME=breeze_cursors` を既定にする。ZIGNOS には
  汎用の `default` カーソルテーマが無いため、未設定だと KWin が
  `Failed to load cursor theme "default"` を出す
- **補助グループ** — SDDM / PLM の helper は root の ambient groups を
  セッションへ渡さないようパッチしてある。これが無いと greeter と
  ユーザーセッションに gid 0(root)が混入する

### VT と console getty

SDDM 0.21 は `MinimumVT` を廃止し、最初の空き VT を使う。`console`
getty が tty1 を掴んでいて greeter が `HELPER_TTY_ERROR` になる場合は、
tty1 を空ける:

```sh
rc-update del console default
rc-service console stop
```

シリアルコンソール(ttyS0)は残る。PLM は `PLASMALOGIN_INITIAL_VT=7` で
VT7 を使うため、tty1 の getty と衝突しない。

### QEMU での検証状況

SDDM / PLM とも、daemon 起動、PAM による greeter セッション作成、KWin の
DRM 起動までを QEMU で確認した。しかし `virtio-vga` + `kms_swrast` の
Mesa softpipe では、透過ウィンドウを合成する段階で KWin が
`libgallium` の `sp_find_cached_tile` で segfault する(Mesa 26.2.7 と
26.3.1 の両方)。これは greeter の QML や PAM の問題ではなく、QEMU の
ソフトウェア GL に固有の不具合である。実 GPU、または softpipe 修正後の
QEMU で greeter の表示とログインを再検証する。

なお、通常の Plasma ユーザーセッション(不透明なデスクトップ)は同じ
Mesa でも動作する。M47 の Testing デスクトップ検証はこの経路で行った。

### stage3 r18

M48 の initscripts r25 / shadow r3 を含む stage3 r18 を生成した。
57 パッケージ / 978 MiB、sha256
`85f5329a28301f094c228057f1c4e556ed95ab36a3e2867bd6aab853f333d329`。
QEMU で起動し、PAM の root ログイン、`video` / `render` / `shadow` /
`sddm` グループ、`org.freedesktop.DisplayManager.conf` を確認した。

## M50: Spectacle / kio-extras

M46 で保留した Spectacle と kio-extras を追加した。Spectacle は
Plasma のリリースに含まれるため stable 6.4.5 / testing・unstable 6.8.3、
kio-extras は KDE Gear なので 25.04.3 / 26.08.3 / 26.11.80 を使う。

### Spectacle

- **stable 6.4.5** — `OpenCV 4.14.0` の core / imgproc のみを要求する。
  OpenCV は `BUILD_LIST=core,imgproc`、コーデック/GUI/Python/IPP 無効で
  最小構成にする。Qt 6.8.5 / KF6 6.18 でビルド。メイン target も
  `KF6::PrisonScanner` をリンクするため、Prison 6.18 を scanner 有効で
  再ビルドし、ZXing-cpp 1.4.0(BitMatrix / MultiFormatWriter)を追加する。
  テストは `BUILD_TESTING=OFF` では無効化されないため、CMakeLists の
  `add_subdirectory(tests)` を `if(BUILD_TESTING)` で囲む
- **testing / unstable 6.8.3** — OpenCV は不要になり、代わりに
  `KQuickImageEditor 0.7.0.1` と `Tesseract 5.5.4` を要求する。
  KQuickImageEditor は `Highway 1.4.0` を使う。OCR 用に
  `tessdata`(tessdata_fast の eng / jpn / jpn_vert / osd)を追加し、
  Tesseract は `-DTESSDATA_PREFIX=/usr/share` で
  `/usr/share/tessdata` を既定のデータ位置にする
- **PrisonScanner** — Spectacle は `KF6::PrisonScanner` を要求する。
  Prison は ZXing が見つからないと scanner をビルドしないため、
  stable は Prison 6.18 + ZXing-cpp 1.4.0、testing / unstable は
  Prison 6.32 + ZXing-cpp 3.1.1 を `WITH_MULTIMEDIA=ON` でビルドする。
  stable の Spectacle 6.4.5 はテスト target も scanner をリンクするため、
  テストを `BUILD_TESTING` でガードする
- **録画** — KPipeWire は FFmpeg / libva を要求する。`ffmpeg 8.0.1` を
  `--disable-autodetect --disable-programs` で共有ライブラリのみ、
  `libva 2.24.1` を DRM/Wayland バックエンドで追加した。ソフトウェア
  VP8/VP9/H.264 エンコーダ(libvpx / openh264)は未導入のため、録画は
  VAAPI のある GPU か、エンコーダ追加後に利用する

### kio-extras

stable 25.04.3 / testing 26.08.3 / unstable 26.11.80。`BUILD_DOC=OFF`、
`WITH_LIBPROXY=OFF` でビルドする。追加される worker は archive / fish /
info / man / thumbnail / recentlyused / activities / 検索など。
Samba / MTP / AFC / NFS はライブラリが無いため無効。testing / unstable は
libssh があるため SFTP worker もビルドする。stable は KF6 の DNSSD が
必須なので `kdnssd 6.18.0` を追加した。

### ビルド確認

testing では Spectacle 6.8.3-r2 と kio-extras 26.08.3-r2 をビルド・
インストールし、`spectacle --version`、`ldd` の KPipeWire /
PrisonScanner / Tesseract / ZXing、worker の配置を確認した。
stable も Spectacle 6.4.5-r2 と kio-extras 25.04.3-r1 をビルド・
インストールし、`spectacle --version` 6.4.5、OpenCV core/imgproc /
PrisonScanner のリンク、archive / fish / info / man / thumbnail の
worker を確認した。GUI での撮影・録画・OCR 操作は実 GPU 環境で確認する。

`kde-applications` は Spectacle と kio-extras を含む 11 アプリになった
(stable r3、testing / unstable r4)。

### レシピ数(M50)

stable は **core 77 + main 100 + desktop 212 = 389**、
testing / unstable は **core 77 + main 102 + desktop 220 = 399**。
