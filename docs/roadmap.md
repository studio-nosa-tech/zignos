# ZIGNOS ロードマップ

マイルストーンごとに完了条件を明記する。進捗はこのファイルのチェックボックスで管理する。
M2 以降の各節は**実走行の記録**(実走行で判明した修正を含む)でもある。現状サマリは
[README.md](../README.md) の「ステータス」も参照。

> 各マイルストーン節の数値・構成は**その時点の記録**。パッケージ数やベース構成は
> 以後のマイルストーンで変わっている(現在は M50 の節と下の「現在のシステム」が正)。

## 現在のシステム(2026-11-21)

- **GUI: M50 完了** — Stable / Testing / Unstable の系列を分岐。Stable は
  Linux 6.18.64 LTS / Qt 6.8.5 LTS / KF6 6.18 / Plasma 6.4.5 / Gear 25.04.3 /
  Mesa 26.2.7、Testing は Linux 7.3.5 / Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 /
  Gear 26.08.3 / Mesa 26.3.1、Unstable は Linux 7.4-rc3 / Gear 26.11.80 beta。
  Qt 6.12 / KF6 6.33 / Plasma 6.9 は Plasma 6.9 と同時に移行する。
  Testing デスクトップは QEMU でパネル・壁紙・KRunner・Dolphin・Kate・
  UDisks2 まで確認し、未解決 soname 0。M50 で Spectacle と kio-extras を追加
  (設計・実装結果: `docs/desktop-kde.md`)
- **base.list 38 トップレベル**。**stage3 r20 は 67 パッケージ / 約 1.1 GiB**(2026.11.21-alpha、
  sha256 `9409ff1920365585d56692c32c2d8ebaab98ae662a7d580dd21d1315a6f8e937`)。initscripts r26
  (`/etc/zpkg/sync.conf` と base-accounts)、zpkg 0.3.2(自己更新のソース同梱・
  新規依存の先行導入)、git 2.56.1-r1 を反映し、QEMU で起動・PAM ログインを確認した。レシピツリーは
  **stable 389(core 77 + main 100 + desktop 212)/
  testing・unstable 399(core 77 + main 102 + desktop 220)**
- 起動: BIOS/MBR または UEFI/GPT → GRUB 2.14 → kernel 7.1.8 + initramfs(busybox) → OpenRC 0.64.1 → eudev 3.3.0 → serial/VGA ログイン(shadow / PAM)
- カーネル: x86_64_defconfig + `x86_64-generic.config`(起動系・HDA/USB/virtio-snd 音声はモジュール、GPU/WiFi/追加 NIC もモジュール)。root は initramfs が `root=UUID=` で解決
- ネットワーク: **ベースには含まない**(Gentoo 流の opt-in)。`zpkg install dhcpcd openssh` の後 `rc-update add dhcpcd boot` / `rc-update add sshd default`
- NetworkManager 1.58.1 は main から任意導入。polkit 認証を有効化し、`zpkg install plasma-nm` で KDE のトレイ/KCM から操作できる。WiFi は `networkmanager-wifi`
- 無線: wpa_supplicant 2.12 + iw(libnl、D-Bus 制御 IF)を main/ から任意インストール。WiFi ドライバはカーネルモジュール、firmware は `main/linux-firmware`
- サービス: ベースが有効化するのは udev(eudev)/ console(ttyS0)/ console-vga(tty1) のみ。mdev はフォールバックとして同梱するが無効。デスクトップでは dbus/elogind/polkit を default で有効化し、UPower は専用の OpenRC サービス、PipeWire/WirePlumber は Plasma の XDG autostart から起動する
- 運用: ベースは toolchain + coreutils + zpkg + tzdata + eudev + inetutils/procps。main/ には 100–102 パッケージ(エディタ / SSH / man / git / curl / wget / doas、M30 の CLI ツール、M31 の GnuPG・cron・firewall・デバッガ等、M34 の NetworkManager/nmtui、M46 のストレージ/グラフィックスライブラリ、M47 の Vulkan / libssh / qtkeychain)があり、任意インストール。desktop/ は 211–220 パッケージ
- zpkg: DB schema 2・world/upgrade・USE フラグ(package.use/IUSE)・フック(ldconfig 自動)・トランザクション・slots・binpkg リポジトリ・レシピ同期(`zpkg sync`)・依存アトム解決(バージョン制約 / provides / conflicts / 逆依存 / USE 制約)・Ed25519 署名(index / レシピ manifest / ロールバック・期限)・bubblewrap ビルド隔離(ro root / namespace / capability / network)・再現可能ビルド(SOURCE_DATE_EPOCH / ビルドログ / provenance / SPDX 2.3 SBOM / `--repro-check`)・リリースチャンネル(stable/testing/unstable)・upgrade の差分表示/新規依存の先行導入/全ビルド後インストール/整合性チェック・リリースマニフェスト(ビルドごとの release.json)
- bootstrap: stage0/1(cross toolchain、メンテナ専用)→ stage2 フェーズ1(bootstrap core)→ **フェーズ2(base.list 全量)**。/usr は完全に zpkg 管理
- リリースモデル: **ローリングリリース**(design-bootstrap.md)。更新は `zpkg upgrade` と `build-system.sh`

| # | マイルストーン | 状態 | 目安 |
|---|---|---|---|
| M0 | リポジトリ骨格 + 設計ドキュメント | 完了 | - |
| M1 | zpkg v0 完成 | 完了(2026-11-15) | 2–3 週 |
| M2 | ベースシステム全レシピ化 + 自動 bootstrap | 完了(2026-11-15 実走行) | 2–3 週 |
| M3 | 起動イメージ(kernel + init + rootfs) | 完了(2026-11-15 QEMU 実走行) | 1 週 |
| M4a | init 本格化: OpenRC 導入 | 完了(2026-11-15 QEMU 実走行) | - |
| M4b | 実用化: installer・自己インストール・login 運用 | 完了(2026-11-16 実走行) | 継続 |
| M5 | ネットワーク + SSH(dhcpcd・openssh) | 完了(2026-11-16 実走行) | - |
| M6 | ユーザー管理 + SSH 硬化(installer が wheel ユーザー作成) | 完了(2026-11-16 実走行) | - |
| M7 | 特権昇格(doas デフォルト / sudo は main) | 完了(2026-11-16 実走行) | - |
| M8 | 常用ツール拡充 + seed 方式 | 完了(2026-11-16 実走行) | - |
| M9 | zpkg v0.9(DB schema 2・world/upgrade) | 完了(2026-11-16 実走行) | - |
| M10 | zpkg USE フラグ | 完了(2026-11-17 実走行) | - |
| M11 | zpkg package.use/IUSE + レシピフック | 完了(2026-11-17 実走行) | - |
| M12 | zpkg トランザクション | 完了(2026-11-17 実走行) | - |
| M13 | base.list 一本化 + ローリングリリース方針 | 完了(2026-11-17) | - |
| M14 | レシピ 18 個追加 + stage2 の base.list 化 | 完了(2026-11-17 実走行) | - |
| M15 | linux-headers レシピ化(/usr 完全 zpkg 管理) | 完了(2026-11-17 実走行) | - |
| M16 | man ページ環境(groff/man-db/man-pages) | 完了(2026-11-17 実走行) | - |
| M17 | meson レシピ化 + upgrade --newuse | 完了(2026-11-17 実走行) | - |
| M18 | chrony(NTP 同期) | 完了(2026-11-17 実走行) | - |
| M19 | binpkg リポジトリ対応(mkindex + BINREPO) | 完了(2026-11-17 実走行) | - |
| M20 | slots 共存(name@slot レコード) | 完了(2026-11-17 実走行) | - |
| M21 | CLI ツール 13 個追加(tree/jq/zip/unzip/…) | 完了(2026-11-17 実走行) | - |
| M22 | WiFi スタック(libnl/wpa_supplicant/iw)+ D-Bus + HW 情報ツール | 完了(2026-11-17 実走行) | - |
| M23 | 実機インストール準備(install.md・NVMe/PARTUUID・VGA) | 完了(2026-11-17) | - |
| M24 | initramfs + UEFI + 汎用カーネル(モジュール/kmod) | 完了(2026-11-17 実走行) | - |
| M25 | stage3 tarball(Gentoo 流の chroot ベース) | 完了(2026-11-17 実走行) | - |
| M26 | fastfetch ブランディング + CMake + zpkg ジャーナル高速化 | 完了(2026-11-18 実走行) | - |
| M27 | zpkg の emerge 風フェーズ表示(Building/Installing) | 完了(2026-11-18 実走行) | - |
| M28 | 最小ベース(base.list 32/依存込み 54)+ efibootmgr | 完了(2026-11-18 実走行) | - |
| M29 | grub の bios/uefi USE フラグ + efibootmgr 条件付き依存 | 完了(2026-11-18 実走行) | - |
| M30 | CLI ツール 26 個追加(ネットワーク/ビルド/圧縮/監視) | 完了(2026-11-18 実走行) | - |
| M31 | 実用システムツール 20 個追加(tzdata/GnuPG/cron/logrotate/nftables/…) | 完了(2026-11-18 実走行) | - |
| M32 | mdev → eudev 3.3.0 + udev サービス(initscripts r14) | 完了(2026-11-18 BIOS 起動) | - |
| M33 | base に inetutils/procps(hostname/ifconfig/sysctl) | 完了(2026-11-18 BIOS 起動) | - |
| M34 | NetworkManager 1.58.1 + nmtui を main に追加 | 完了(2026-11-19 実走行) | - |
| M35 | zpkg sync(レシピツリーの同期) | 完了(2026-11-19 実走行) | - |
| M36 | zpkg 依存解決(アトム / バックトラック / 逆依存) | 完了(2026-11-19 実走行) | - |
| M37 | パッケージ署名と検証(Ed25519 / index / recipes) | 完了(2026-11-19 実走行) | - |
| M38 | ビルド環境の隔離(bubblewrap / ro root / network) | 完了(2026-11-19 実走行) | - |
| M39 | 再現可能なビルド(SOURCE_DATE_EPOCH / log / provenance / SBOM) | 完了(2026-11-19 実走行) | - |
| M40 | リリースチャンネルと安全な upgrade(zpkg 0.2.0) | 完了(2026-11-19 実走行) | - |
| M41 | リリース情報の一元管理(release.json / 配布物の自動生成) | 完了(2026-11-19 実走行) | - |
| M42 | KDE Plasma 6 (Wayland) 設計(plasma-meta/kde-applications 分離・3段階チャンネル) | 設計完了(2026-11-19) | - |
| M43 | デスクトップ基盤(PAM / elogind / Wayland / Mesa / フォント / Qt6) | 完了(2026-11-19 実走行) | - |
| M44 | KF6 + KWin + Plasma 最小(Xwayland / kactivitymanagerd / PAM login) | 完了(2026-11-20 QEMU 実走行) | - |
| M45 | フル Plasma(音声 / NetworkManager / 電源 / アプリ / GLX) | 完了(2026-11-20 QEMU 実走行) | - |
| M46 | 配布物(イメージ/ISO/実機/LTS 移行)+ UDisks2 / KDE アプリ | 進行中(2026-11-20 UDisks2・アプリ拡張まで) | - |
| M47 | チャンネル別デスクトップスタック | 完了(2026-11-21 QEMU 検証) | - |
| M48 | SDDM / Plasma Login Manager | 完了(2026-11-21、greeter の実 GPU 目視のみ残り) | - |
| M49 | レシピ同期の git 化 | 完了(2026-11-21) | - |
| M50 | Spectacle / kio-extras | 完了(2026-11-21) | - |
| M51 | zpkg の自己更新と新規依存の自動導入 | 完了(2026-11-21) | - |

次の候補: **M48 の残り(実 GPU での greeter 目視)** / M47 の残り(実 GPU での Unstable 検証・Qt 6.12 / Plasma 6.9 移行・Mesa main) / 配布用 ISO・UEFI / 実機 GPU・WiFi / リリースマニフェストの CI 連携 / ストレージ系(LUKS/LVM/XFS/Btrfs) / 公式署名鍵の運用と binpkg リポジトリの公開 / 最小依存ビルドルート / 完全な固定ビルドルート / resource limit / SAT solver(複数バージョン・スロットを含む完全解)。

## M25: stage3 tarball(2026-11-17 完走)

- [x] **`make-stage3.sh`** — `$ZIGNOS_ROOT` をコピーし、base.list に無いパッケージ(ツール類)と
  linux/grub を `zpkg remove` で外して tar.xz に固める。**base.list − linux/grub = 86
  パッケージ / 2.1 GiB**。DB・world と中身が一致する
- [x] **中身** — glibc/gcc/binutils/bash/coreutils/zpkg/openrc/initscripts/kmod/python3/
  perl/openssh/dbus/wpa_supplicant などビルド可能なベース。usr-merged(`/bin`,`/sbin`,
  `/lib` は symlink)、**root はロック**、fstab/resolv.conf の雛形、
  `/usr/share/zignos/recipes` 同梱、`/etc/zignos-stage3` にビルド情報
- [x] **除外** — カーネル、initramfs、モジュール、GRUB、`/boot` の中身、マシン固有情報
  (machine-id・ホスト鍵・root パスワード)。unowned の `core.img` も除去
- [x] **検証(2026-11-17)** — 2.1 GiB tarball を展開 → `zignos-enter.sh` で chroot →
  `zpkg list` 86 → `zpkg install linux grub`(binpkg から 1m38s)→ **88 パッケージ、
  `/boot/vmlinuz` 13MB + `initramfs.img` 1.3MB、EFI モジュール 601、grub-mkstandalone 動作**
- [x] **`docs/stage3.md`** — Gentoo 流の手順(ディスク準備 → 展開 → chroot → zpkg →
  fstab(UUID)→ GRUB(BIOS/UEFI)→ 初回設定)。seed/イメージ/installer との違いも記載
- [x] **GitHub Release `ZIGNOS-2026.11.17-alpha` 公開** — `studio-nosa-tech/zignos` に
  stage3 を公開。GitHub の 1 ファイル 2 GiB 制限のため
  **part-01/02(1000MiB)+ part-03(151MiB)+ sha256** の 4 アセットに分割。
  Private リポジトリのため Organization メンバーのみ閲覧可

## M26: fastfetch ブランディング + CMake(2026-11-18 完走)

- [x] **`core/cmake 4.5.0`** — fastfetch のビルドに CMake >= 3.21 が必要。`./bootstrap` で
  自己完結ビルド(OpenSSL・ccmake・テスト無効、追加ビルド依存なし)。**base.list 89 パッケージ**
- [x] **`main/fastfetch 2.71.0`** — CMake ビルド。`ENABLE_IMAGE_LOGO=OFF`(sixel/kitty/chafa は
  使わない)、`BUILD_FLASHFETCH=OFF`、Lua/libzfs 無効。66 ファイル。実行時リンクは libc/libm のみ
- [x] **ネオンオービットロゴ** — ユーザー作成の PNG(白 Z + 紫の軌道リング + スパークル)を
  chafa で **47x15 の ANSI トゥルーカラー**に変換し `/usr/share/zignos/fastfetch/logo.txt` として同梱。
  透過処理(輝度→アルファ)で黒背景を消し、端末の背景色に馴染ませる。元 PNG も同梱
- [x] **`/etc/fastfetch/config.jsonc`** — `file-raw` ロゴ(width 47/height 15)、キー色 magenta、
  OS/Host/Kernel/Uptime/Init System/Packages/Shell/Terminal/CPU/GPU/Memory/Disk/Local IP + colors
- [x] **`/etc/os-release` を initscripts r10 で提供** — `NAME=ZIGNOS`,
  `PRETTY_NAME="ZIGNOS 2026.11.17-alpha"`。fastfetch の os モジュールが ZIGNOS と表示する
- [x] **Packages 行** — fastfetch は zpkg を知らないため command モジュールで
  `zpkg list | wc -l` を表示(実測 105)
- [x] **表示確認** — chroot 内 `fastfetch` で 15 行のロゴ + 情報が桁揃えで表示されることを確認
- [x] **zpkg ジャーナルの高速化** — install のパス一覧を毎ファイル `journal.json` へ書き直す
  方式は O(n²) で、cmake(4381 ファイル)に **13 分**かかっていた。追記専用の
  `journal.log`(1 行 1 イベント、fsync 付き、クラッシュ時は途中行を無視)に変更し **49 秒**へ。
  旧形式のジャーナルも引き続き読める


## M27: zpkg の emerge 風フェーズ表示(2026-11-18 完走)

ビルド/インストールが「どのパッケージの何の最中か」分からないという指摘を受け、
Portage(emerge)風のフェーズ行を入れた。

- [x] **事前サマリ** — 処理前に「These are the packages that will be installed, in order:」として
  `[i] name-version` + `(dependency)` + `USE="flags"` を並べ、最後に
  `Total: N packages (T targets, D dependencies)` を出す。USE は `iuse` を基準に
  `flag` / `-flag` 表記(有効フラグのみならず無効も見える)。`-p` はこの一覧だけ出して終了
- [x] **Building** — `>>> Building fastfetch-2.71.0-r2` をビルドスクリプトの前に、
  `>>> Built ... (66 files) in 1m2s` を後に出す。ビルドスクリプトの出力はそのまま流す
- [x] **Installing** — `>>> Installing (1 of 2) fastfetch-2.71.0-r2`(実際に処理する
  パッケージだけを数える)。binpkg から入れるときは `... (binpkg)` を付け、Building は出さない。
  完了で `>>> Installed ...`
- [x] **その他の書式統一** — `>>> Skipping foo-1.0 (already installed)`、
  `>>> Would install/build foo-1.0`(pretend)、`>>> Packed binpkg <path>`、
  `>>> Removing (1 of 2) foo` / `>>> Removed foo`
- [x] **色** — stdout が端末のときだけ緑(`NO_COLOR` / `TERM=dumb` で無効)。ログ・パイプは
  ANSI なし。`elapsed` と `useColor` に回帰テスト
- [x] **実走行確認** — chroot で which のソースビルド(Building → Built 3s → Packed →
  Installing → Installed)、tree の binpkg インストール、pretend、remove、NO_COLOR を確認
- [x] **zpkg レシピ r5** で source snapshot を取り込み


## M28: 最小ベース + efibootmgr(2026-11-18 完走)

「base.list に無駄なソフトが多すぎる。Gentoo のように最低限だけ入れ、大半は手動で」
という方針に合わせてベースを組み直した。

- [x] **base.list を Gentoo の @system 相当へ** — トップレベル 32 個 / 依存込み 54 パッケージ。
  残したのは toolchain(glibc/gcc/binutils/make/linux-headers)、POSIX ツール
  (bash/coreutils/sed/grep/gawk/diffutils/findutils/tar/gzip/xz/bzip2/m4/patch/file/pkgconf)、
  起動とログイン(busybox/openrc/initscripts/util-linux/shadow/e2fsprogs/kbd/linux/grub)、
  パッケージ管理(zpkg/ca-certificates)、UEFI ESP 用 dosfstools だけ。
  エディタ・SSH・DHCP・WiFi・D-Bus・chrony・man・git/curl/wget・perl/python/cmake・
  doas/sudo は main/ からの任意インストール(依存と makedepends は zpkg が自動で解決する)
- [x] **initscripts r11** — runlevel リンクを mdev / console / console-vga だけに。
  sshd/dhcpcd/dbus/chronyd の自動有効化をやめ、`zpkg install` 後の `rc-update add` を
  install.md に記載(サービススクリプト自体は同梱したまま)
- [x] **make-stage3 の allowed セットを依存クロージャに** — トップレベルのみの base.list でも
  「ビルド可能な stage3」を維持するため、chroot 内の `zpkg depends` で閉包を計算。
  linux/grub と、linux 専用の bison/bc/elfutils/kmod/initramfs を除いた **47 パッケージ**
- [x] **efibootmgr 18 + efivar 39(main/)** — efibootmgr は efivar(libefivar/libefiboot)に依存。
  efivar 39 は GCC 16 の `-Werror`(discarded-qualifiers)で落ちるため `ERRORS=` で無効化し、
  既定の lib64 を `LIBDIR=/usr/lib` に。efibootmgr は popt を使わない本体だけをビルドして
  インストール(efibootdump/eficonman は popt 必須のため入れない)
- [x] **zignos-install** — 実行中のイメージに efibootmgr があれば UEFI NVRAM エントリを
  自動作成(無ければ従来どおりリムーバブル `\EFI\BOOT\BOOTX64.EFI` で起動)。SSH の
  案内は sshd の有無で出し分け
- [x] **検証(2026-11-18)** — ツリーを 54 パッケージへ剪定 → BIOS/UEFI イメージとも
  **BOOT CHECK PASSED**(`ZIGNOS-BOOT-OK 7.1.8`)、stage3 は **47 パッケージ**で生成成功


## M29: grub の bios/uefi USE フラグ(2026-11-18 完走)

- [x] **core/grub r2** — `iuse` に `bios`(i386-pc)と `uefi`(x86_64-efi)を宣言。
  有効なフラグのプラットフォームだけを configure/make する。**未指定なら両方**を
  ビルド(イメージ生成の従来動作と互換)。不要になったプラットフォームのモジュールは
  アップグレード時の prune で消える
- [x] **条件付き依存 `uefi?efibootmgr`** — `zpkg use --package grub uefi` にすると
  `zpkg install grub` が main/efibootmgr(+efivar)を依存として自動インストールする。
  bios のみでは入らない。zpkg の USE 条件付き依存(M10)をブートローダーに適用した形
- [x] **zignos-install** — ファームウェアに合うモジュール一式が無い場合に停止し、
  `zpkg use --package grub uefi`(または bios)+ `zpkg install -f grub` を案内
- [x] **検証(2026-11-18)** — chroot で 3 通りをビルド:
  uefi のみ 797 ファイル(efivar/efibootmgr が依存で入る)/ bios のみ 813 ファイル
  (efibootmgr は入らない)/ 両方 1415 ファイル。USE 変更で旧プラットフォームの
  owned ファイルが prune されることも確認。両プラットフォーム構成で BIOS/UEFI
  イメージとも **BOOT CHECK PASSED**(7.1.8)


## M45: フル Plasma(音声 / NetworkManager / 電源 / アプリ / GLX)(2026-11-20 QEMU 実走行)

Plasma 6.4.5 のセッションに、PipeWire 音声、plasma-nm、powerdevil/UPower、
KDE アプリと壁紙を追加した。QEMU(virtio-vga / TCG / `-cpu max` / intel-hda)で
tty1 の PAM ログイン → `startplasma-wayland` を実行し、壁紙・パネル・
Konsole / Dolphin / KCalc / Filelight・音量・ネットワーク・電源トレイを確認した。
詳細は `docs/desktop-kde.md` の第 15 節。

- [x] **音声** — `alsa-lib 1.2.16` / `libpulse 17.0`(クライアントのみ)/
  `libsndfile 1.2.2` / `pipewire 1.6.7` / `wireplumber 0.5.19` /
  `pulseaudio-qt 1.7.0` / `plasma-pa 6.4.5`。PipeWire は XDG autostart
  (`zignos-pipewire-session`)から `pipewire` + `pipewire-pulse` + WirePlumber を
  起動し、`pactl` の既定 sink と `wpctl` の HDA デバイスを確認。カーネル r6 で
  `CONFIG_SND*`(HDA / USB / virtio-snd)をモジュールとして有効化
- [x] **NetworkManager** — `polkit` を有効化した `networkmanager 1.58.1-r5`、
  `plasma-nm 6.4.5`、`modemmanager 1.24.2` + `modemmanager-qt 6.18.0`。
  `nmcli` で eth0 接続、plasma-nm のトレイアイコンを確認
- [x] **電源** — `upower 1.91.5` + OpenRC `upower` サービス、`powerdevil 6.4.5`。
  D-Bus アクティベーションは system bus が messagebus で root に setuid できない
  ため、root で動く init スクリプトを同梱した。`upower -d` と powerdevil の
  起動を確認
- [x] **設定・アプリ** — `kirigami-addons 1.7.0`、`plasma-workspace-wallpapers`、
  `polkit-kde-agent-1`、Konsole / Dolphin / KCalc / Filelight 25.04.3。
  `plasma-meta` を実コンポーネントに更新し、`kde-applications` はこの 4 アプリに
  絞った。kickoff の QML(kirigami-addons)ロードを確認
- [x] **Xwayland GLX** — `libglvnd` を X11/GLX 有効で再ビルドし、Mesa を
  `-Dglx=dri` + `libXxf86vm` で再ビルド。Xwayland を `-Dglx=true` にして
  Xwayland 上で **GLX 1.4** を確認
- [x] **kcm_style** — `xrdb 1.2.2` を追加し、plasma-workspace r2 で kcminit
  フックを復帰。xrdb ハングは再現せず、Plasma が通常起動することを確認
- [x] **PAM / OpenRC** — linux-pam r2 に `system-login` / `system-local-login` を
  追加。initscripts r20 に SDDM 用アカウントを追加。コンソール PAM ログイン、
  SSH パスワードログイン、`doas` の回帰を確認
- [x] **イメージ生成の修正** — `make-image.sh` の tar exclude をルート直下に
  アンカー(`./sys` 等)。`--exclude=sys` が `/usr/include/sys` も消して
  インストール先でコンパイル不能になる問題を修正
- [x] **stage3 r15 / 2026.11.20-alpha** — 55 パッケージ / 976 MiB
  (base closure 65)。linux-pam r3(`system-login` / `system-local-login`)と
  initscripts r20 を反映し、`D:\zignos-stage3\` に配置。SHA-256 は
  `0f54ff44cae3491b77282583bbf326667d1f603bc24116c8283895723feeaac0`
- [ ] **PLM / SDDM** — Plasma Login Manager は Plasma 6.6 以降(Qt 6.10 /
  KF6 6.22)でのみ提供されるため、Qt 6.8.5 の M45 では採用できない。
  SDDM 0.21 をレシピ化し Wayland greeter 設定も用意したが、QEMU では
  greeter が起動直後に終了し画面を出せなかった。M45 はコンソール PAM
  ログイン + `startplasma-wayland` とし、グラフィカルログインは M46 の
  6.6 移行時に PLM で再検証する
- [ ] **UDisks2 / 追加アプリ** — UDisks2 と Kate / Ark / Gwenview / Okular /
  Spectacle / KWalletManager / kio-extras は M46 へ

M45 完了時点で各チャンネル **core 77 + main 87 + desktop 195 = 359** レシピ。

## M46: UDisks2 + KDE アプリ拡張(2026-11-20 進行中)

M45 のデスクトップに、リムーバブルメディア用の UDisks2 と KDE アプリを追加した。
M46 全体(デスクトップ入りイメージ/ISO、実機 GPU、Plasma 6.6/PLM)は次の増分。

- [x] **UDisks2 スタック** — `libatasmart 0.19`、`libblockdev 3.2.2`
  (part / fs / loop / swap / mdraid / crypto / nvme)、`udisks2 2.10.2`。
  UDisks2 は暗号・NVMe・mdraid プラグインを必須とするため、
  `cryptsetup 2.8.8`(OpenSSL backend、内蔵 Argon2)、`lvm2 2.03.44`
  (libdevmapper)、`libnvme 1.16.2`、`json-c 0.19`、`keyutils 1.6.3`、
  `libbytesize 2.12` を追加した。`/usr/lib64` 問題を避けるため、各レシピで
  `--libdir=/usr/lib` を明示
- [x] **UDisks2 の起動確認** — chroot で `org.freedesktop.UDisks2` の
  D-Bus activation が成功(`StartServiceByName` → 1)し、`udisksctl status` が
  応答することを確認。`plasma-meta` に `udisks2` を追加
- [x] **Ark** — `libarchive 3.8.11` を追加し、Ark 25.04.3 をビルド。
  KF6DocTools はツリーに無いため、Ark の CMake から DocTools 必須指定と
  `doc/` を外してビルド(アプリ本体には影響なし)
- [x] **Kate** — Kate 25.04.3 + KF6TextEditor 6.18.0 / QtSpeech 6.8.5。
  DocTools は optional のためそのままビルド
- [x] **Gwenview** — `exiv2 0.28.9`、`lcms2 2.16`、`kImageAnnotator 0.7.2`、
  `kColorPicker 0.3.1` を追加。後者 2 つはタグが Qt5 既定のため、
  Qt6 対応 master スナップショットを `BUILD_WITH_QT6=ON` でビルド
- [x] **Okular** — `poppler 25.04.0`(Qt6 frontend のみ、LCMS/OpenJPEG/
  TIFF/NSS/GPGME 無効)を追加。DocTools / Wallet / Spectre / KExiv2 /
  DjVu / EPub / Mobipocket / Discount / Phonon / PlasmaActivities / TTS は
  `FORCE_NOT_REQUIRED_DEPENDENCIES` で無効化
- [x] **KWalletManager** — 25.04.3(`BUILD_DOC=OFF`)
- [x] **メタ更新** — `kde-applications` は Konsole / Dolphin / KCalc /
  Filelight / Kate / Ark / Gwenview / Okular / KWalletManager の 9 アプリ、
  `plasma-meta` は UDisks2 を含む。r2 に更新
- [x] **確認** — Kate / Ark / Gwenview / Okular / KWalletManager の
  `--version` と `QT_QPA_PLATFORM=offscreen` 起動を確認
- [x] **デスクトップ入り検証イメージ** — `/var/tmp/zignos-m46.img`
  (BIOS/MBR、16 GiB sparse、実使用 8.8 GiB)を `/mnt` から生成。QEMU で
  GRUB → OpenRC → tty1 PAM ログイン → `startplasma-wayland`(kms_swrast)を
  実行し、壁紙・パネル、Kate / Ark / Gwenview / Okular / KWalletManager、
  `udisksctl status`(vda / sr0)を確認。開発ツールを含む検証用
- [x] **クリーンなデスクトップイメージ** — stage3 r15 の root に
  `plasma-meta` / `kde-applications` を binpkg からインストールし
  (291 パッケージ、ビルドツールなし)、`/var/tmp/zignos-m46-clean.img`
  (BIOS/MBR、10 GiB sparse、実使用 6.4 GiB)を生成。QEMU で壁紙・パネル・
  時計、Kate / Ark / Dolphin、`udisksctl status` を確認。クリーン root で初めて
  見つかった実行時依存の欠落(libltdl、xwayland、xkbcomp、DejaVu、
  breeze-icons、frameworkintegration、kglobalacceld、qttools、
  kunitconversion、lm-sensors、mpdecimal)をレシピに反映し、
  3,582 ELF ファイルの未解決 soname が 0 になったことを確認
- [x] **shared-mime-info** — MIME データベースが無く KService が
  `Service type not found` を出していたため、`shared-mime-info 2.4` を追加。
  `kservice` から依存し、post_install で `update-mime-database` を実行。
  Dolphin がファイル種別とアイコンを表示することを確認
- [x] **日本語フォント** — IPAex Gothic / Mincho を `ipaex-fonts` として追加し、
  `plasma-meta` から依存。`fc-match :lang=ja` が IPAexGothic を返し、
  Kate で日本語ファイルが正しく表示されることを確認
- [ ] **Spectacle** — OpenCV(core/imgproc)と XCB-util 群を要求するため次の増分へ(M50 で stable 6.4.5 + OpenCV を追加済み)
- [ ] **kio-extras** — 任意依存が多いため次の増分へ(M50 で 25.04.3 を追加済み)
- [ ] **配布用イメージ/ISO、実機 GPU、Plasma 6.6/PLM** — 次の増分

M46 第1増分完了時点で各チャンネル **core 77 + main 98 + desktop 205 = 380** レシピ
(3 チャンネル合計 1140)。

## M47: Stable / Testing / Unstable の系列分岐(2026-11-21 完了)

- [x] **zpkg のチャンネル安全化** — binpkg の `.meta.json` にチャンネルを記録し、
  `LoadBinpkg` は選択中チャンネルと異なる binpkg を再利用しない。依存の版が
  違えば同じレシピ・同じ版でもバイナリは別物になるため。binrepo の index にも
  channel / recipe digest を含め、同一版でレシピが変わった場合は upgrade で
  `KindRebuild` にする
- [x] **カーネル / Mesa** — Stable 6.18.64 LTS、Testing 7.3.5、Unstable 7.4-rc3。
  Mesa は Stable 26.2.7 / Testing 26.3.1 / Unstable は main snapshot を試したが、
  QEMU の softpipe で KWin が `sp_find_cached_tile` で落ちたため 26.3.1 に戻した
- [x] **Testing デスクトップ** — Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 /
  Gear 26.08.3。QEMU でパネル・壁紙・KRunner・Dolphin・Kate、
  `udisksctl status`(vda / sr0)を確認し、未解決 soname 0
- [x] **Unstable デスクトップ** — Gear 26.11.80 beta の 9 アプリをビルド。
  Qt 6.12 / KF6 6.33 / Plasma 6.9 は Plasma 6.9 と同時に移行するため、
  現時点では Testing と同じ Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 を使う。
  KWin の QEMU softpipe 検証は未完了(実 GPU 待ち)
- [x] **移行修正** — Union / libkexiv2 / libssh / qtkeychain / kholidays /
  knighttime / Vulkan を追加。Plasma 6.8 の SOVERSION 変更に伴う 6.4 パッケージの
  再ビルド、空 plasmoid ディレクトリの掃除、`video` / `render` / `shadow`
  グループ、`unix_chkpwd` の setgid と `/etc/shadow 0640 root:shadow`
- [x] **stage3 r17** — 57 パッケージ / 978 MiB、sha256
  `ccc76332b62ae2fb075008ef03f58a66ad5f17d21bbdaff4c0904c61ff6d0192`。
  QEMU で起動・PAM ログイン・video グループを確認

M47 完了時点で **stable 382(core 77 + main 100 + desktop 205)**、
**testing・unstable 388(core 77 + main 102 + desktop 209)** レシピ。

## M48: SDDM 全チャンネル + Plasma Login Manager(2026-11-21)

- [x] **SDDM を全チャンネルへ** — SDDM 0.21.0-r6 を stable / testing /
  unstable の `plasma-meta` 依存に追加。stable は Qt 6.8.5、testing /
  unstable は Qt 6.11.3 のビルドルートで binpkg を生成した。
  `sddm` ユーザー / グループ(620)は initscripts、`/var/lib/sddm` の
  所有権は post_install が設定する
- [x] **PLM を testing / unstable へ** — `plasma-login-manager` 6.8.3-r1 を
  追加。上流は systemd user unit で greeter を起動するため、OpenRC 用に
  `dbus-run-session` → `kwin_wayland` → `plasma-login-greeter` の
  wrapper に置き換えた。init スクリプト、PAM、`plasmalogin` ユーザー
  (621)、`/var/lib/plasmalogin` をパッケージで用意する
- [x] **共通 D-Bus ポリシー** — SDDM と PLM が同じ
  `org.freedesktop.DisplayManager.conf` を所有して衝突していたため、
  initscripts r25 に移した。両パッケージは自前のコピーを削除する
- [x] **greeter の補助グループ漏れを修正** — SDDM / PLM の helper は
  root で起動した際の ambient groups をそのままセッションへ渡すため、
  OpenRC では greeter とユーザーセッションに `root`(gid 0)が混入していた。
  helper のパッチで ambient groups を無視し、`getgrouplist()` の
  ユーザーグループ(`video` / `render` など)だけを使う
- [x] **greeter 環境** — PLM wrapper は `dbus-run-session` でセッション
  バスを用意し、`XCURSOR_THEME=breeze_cursors` を既定にする。SDDM の
  `GreeterEnvironment` にも同じカーソル設定を追加した
- [x] **SDDM の VT** — SDDM 0.21 は `MinimumVT` を廃止し、最初の空き VT
  を使う。`console` getty が tty1 を掴んでいる環境で greeter が
  `HELPER_TTY_ERROR` になる場合は `rc-update del console default` で
  tty1 を空ける。PLM は `PLASMALOGIN_INITIAL_VT=7` で VT7 を使う
- [ ] **QEMU での greeter 目視** — SDDM / PLM とも daemon・PAM セッション・
  KWin 起動までは確認したが、QEMU の `virtio-vga` + `kms_swrast` では
  KWin が Mesa softpipe の `sp_find_cached_tile` で segfault する
  (Mesa 26.2.7 / 26.3.1 の両方)。実 GPU または softpipe 修正後に
  greeter の表示とログインを再検証する

M48 の binpkg はチャンネル別キャッシュで生成した:
`/var/cache/zpkg-stable`(SDDM)、`/var/cache/zpkg-testing` /
`/var/cache/zpkg-unstable`(SDDM + PLM)。

- [x] **stage3 r18** — 57 パッケージ / 978 MiB、sha256
  `85f5329a28301f094c228057f1c4e556ed95ab36a3e2867bd6aab853f333d329`。
  QEMU で起動し、PAM の root ログイン、initscripts r25 / shadow r3、
  `video` / `render` / `shadow` / `sddm` グループ、
  `org.freedesktop.DisplayManager.conf` を確認した

## M49: レシピ同期の git 化(2026-11-21)

- [x] **zpkg 0.3.1** — `zpkg sync --git` / `RECIPEGIT=1` を追加。置換先の
  `.zpkg-git` に commit を記録し、`git ls-remote` のリモート HEAD と比較する。
  同じなら何も取得せず `Recipe tree is up to date`。変わったときだけ
  shallow clone して検証後に原子的に置換する。`--branch` / `RECIPEBRANCH`
  でブランチを指定できる
- [x] **initscripts r26** — 既定の `/etc/zpkg/sync.conf` を同梱し、
  `RECIPEURL=https://github.com/studio-nosa-tech/zignos-recipes`、
  `RECIPEGIT=1`、`RECIPEBRANCH=main`、`RECIPEALLOWUNSIGNED=1` を設定。
  `/etc/passwd` / `/etc/group` はパッケージで上書きせず、
  `/usr/share/zignos/base-accounts/` のテンプレートから post_install が
  不足エントリだけを追記する(既存ユーザーを消さない)
- [x] **git を base に追加** — `base.list` に `git`。git recipe は
  `NO_INSTALL_HARDLINKS=1` で builtin を symlink にし、hardlink/copy による
  約 3 GiB の重複を避ける
- [x] **stage3 r20** — 67 パッケージ / 約 1.1 GiB、sha256
  `9409ff1920365585d56692c32c2d8ebaab98ae662a7d580dd21d1315a6f8e937`。
  QEMU で起動し、git 2.56.1-r1 / zpkg 0.3.1-r4 / sync.conf /
  base-accounts / sddm グループを確認した
- [ ] **private リポジトリ** — `zignos-recipes` は現在 private。既定 URL を
  使う stage3 では git の credential helper か SSH 鍵が必要。一般配布時は
  リポジトリの公開、または read-only トークンの配布方法を決める

## M50: Spectacle / kio-extras(2026-11-21)

M46 から残していた Spectacle と kio-extras を全チャンネルに追加した。

- [x] **Spectacle stable 6.4.5** — OpenCV 4.14.0 を core/imgproc のみでビルド。
  Qt 6.8 / KF6 6.18 / Plasma 6.4.5 の API に合わせる。`KF6::PrisonScanner` の
  ため Prison 6.18 を scanner 有効で再ビルドし、ZXing-cpp 1.4.0
  (BitMatrix / MultiFormatWriter)を追加
- [x] **Spectacle testing / unstable 6.8.3** — Qt 6.11 / KF6 6.32 用。
  KQuickImageEditor 0.7.0.1(Highway 1.4.0 使用)と Tesseract 5.5.4 /
  Leptonica 1.87.0 を追加。Prison 6.32 は Spectacle が要求する
  `KF6::PrisonScanner` のため ZXing-cpp 3.1.1 と `WITH_MULTIMEDIA=ON` で再ビルド
- [x] **OCR データ** — tessdata_fast の eng / jpn / jpn_vert / osd を
  `tessdata` として追加。`tesseract --list-langs` で確認
- [x] **kio-extras** — stable 25.04.3 / testing 26.08.3 / unstable 26.11.80。
  archive / fish / info / man / thumbnail / recentlyused / 検索などの worker を
  インストール。Samba / MTP / AFC / NFS / libproxy は未導入のため無効。
  testing / unstable は libssh があるため SFTP もビルド
- [x] **KPipeWire の録画依存** — FFmpeg 8.0.1(共有ライブラリのみ、
  `--disable-autodetect` で外部コーデック無効)と libva 2.24.1
  (DRM/Wayland)を追加。KPipeWire 6.4.5 / 6.8.3 が configure を通る
- [x] **ビルド確認** — testing / unstable は Spectacle 6.8.3-r2 と
  kio-extras r2 をビルド・インストールし、`spectacle --version` と `ldd` で
  KPipeWire / PrisonScanner / Tesseract / ZXing の解決を確認。
  stable も Spectacle 6.4.5-r2 と kio-extras 25.04.3-r1 をビルド・
  インストールし、OpenCV core/imgproc と PrisonScanner のリンク、
  archive / fish / info / man / thumbnail などの worker 配置を確認した
- [x] **メタ** — `kde-applications` に Spectacle / kio-extras を追加
  (stable r3、testing / unstable r4)
- 残り: 実機 GPU での撮影・録画・OCR の GUI 操作確認。ソフトウェア
  VP8/VP9/H.264 エンコーダ(libvpx / openh264)は未導入のため、
  VAAPI の無い環境では録画エンコーダを追加する必要がある

レシピ数: stable **389**(core 77 + main 100 + desktop 212)、
testing / unstable **399**(core 77 + main 102 + desktop 220)。

## M51: 自己更新と新規依存の自動導入(2026-11-21)

- [x] **zpkg 0.3.2** — `zpkg` レシピがソースアーカイブ
  `zignos-zpkg-0.3.2.tar.xz` を recipe ディレクトリに同梱し、
  bootstrap 専用の `/sources/zignos-zpkg` が無い通常システムでも
  自己更新をビルドできるようにした。0.3.1 から 0.3.2 への
  `zpkg upgrade zpkg` を chroot で確認し、0.3.2 への置き換えと
  整合性チェックが成功した
- [x] **新規依存の先行インストール** — `zpkg upgrade` は計画の
  `KindInstall`(新しく必要になった依存)を先にビルド・インストールし、
  その後でアップグレード対象を全ビルド→インストールする。新しい
  makedepends を必要とするパッケージのビルドが、依存未導入で失敗しない。
  合成パッケージ consumer 0.9→1.0 + newtool と、initscripts r27 の
  git 依存で確認した
- [x] **initscripts r27** — 既定の `/etc/zpkg/sync.conf` が git モードの
  ため、`git` を initscripts の依存に追加。0.3.2 の新規依存導入で
  git が自動インストールされることを確認
- 0.2.0 → 0.3.0 の更新は既知の非対応経路として扱い、修正しない
  (ユーザー指示)。今後の 0.3.x 以降の更新を対象にする

## M44: KF6 + KWin + Plasma 最小(2026-11-20 QEMU 実走行)

Qt 6.8.5 / KF6 6.18.0 / Plasma 6.4.5 のデスクトップスタックを実装し、
QEMU の virtio-gpu 上で `startplasma-wayland` からパネルとデスクトップまで
起動できることを確認した。詳細は `docs/desktop-kde.md` の第 14 節。

- [x] **Qt / KF6 / Plasma** — qtbase/qtdeclarative/qtwayland/qt5compat/qttools/
  qtpositioning/qtlocation/qtsensors/qtshadertools、ECM と KF6 6.18 の
  依存一式、Plasma 6.4.5 の KWin / plasma-workspace / plasma-desktop /
  plasma-integration / breeze / systemsettings / kscreenlocker /
  kactivitymanagerd などを追加。stable の Plasma は Qt 6.8 LTS で動く
  6.4.5 に固定した(6.6 系は Qt 6.10 / KF6 6.22 要求)
- [x] **PAM ログイン** — `linux-pam` を `desktop/` から `core/` へ移動し、
  shadow を `--with-libpam` で再ビルド(4.20.2-r2)。`/etc/pam.d` の
  login/su/passwd/chsh/chfn/newusers/chpasswd と system-auth を追加。
  コンソールログインが elogind セッション(Seat=seat0)になり、KWin が
  DRM を取得できるようになった
- [x] **Xwayland / XKB** — Xwayland 24.1.9、xkbcomp 1.4.7、libXfont2 2.0.7、
  libfontenc 1.1.8、libxshmfence 1.3.3 を追加。ksmserver は Wayland でも
  xcb QPA を強制するため Xwayland が必須。Xwayland は xkbcomp 無しでは
  起動直後に落ちる
- [x] **Mesa の DRI ドライバ** — Mesa 26 は `-Dplatforms=wayland` だけでは
  DRI megadriver (`dril`) をビルドしない。`platforms=wayland,x11` と
  `gallium-drivers=virgl,softpipe` にして `virtio_gpu_dri.so` /
  `kms_swrast_dri.so` / `swrast_dri.so` を導入した
- [x] **kactivitymanagerd** — plasmashell の起動に必須。無いと
  `Aborting shell load: The activity manager daemon is not running` で終了する
- [x] **kcminit の回避** — kcm_style の phase 0 フックが krdb の xrdb 呼び出しで
  戻らず startplasma が停止するため、`kcm_style_init.so` をインストールしない
  (style KCM 自体は System Settings で利用可能)。恒久修正は M45
- [x] **QEMU 検証** — 36G MBR イメージ / virtio-vga / TCG / noapic。
  tty1 の PAM ログイン → `dbus-run-session -- startplasma-wayland` →
  KWin (DRM) → Xwayland → ksmserver → plasmashell を起動し、QMP
  `screendump` でパネル(ランチャー / タスクマネージャー / トレイ / 時計)と
  デスクトップを確認。GPU はソフトウェア GL (`kms_swrast`)
- [x] **WiFi 実機対応** — 実機の Intel Wireless-AC 8260 (`8086:24f3`)で
  NetworkManager から WiFi に繋げない問題を調査。カーネル設定には
  `CONFIG_IWLWIFI=m` / `CONFIG_IWLMVM=m` があり、原因は stage3 に
  **linux-firmware と wpa_supplicant が入っていない**ことだった。
  `main/networkmanager-wifi` メタ(NetworkManager + wpa_supplicant + iw +
  linux-firmware)を追加し、install.md の手順とトラブルシューティングを更新。
  linux r5 で WiFi ドライバの設定アサートも追加
- [x] **stage3 r13(2026.11.20-alpha)** — M44 と PAM 対応を含む 55 パッケージ /
  976 MiB。`linux-pam` と `/etc/pam.d` を同梱。2026-11-20 に生成・展開検証済み
- [x] **M45 へ送ったもの** — kirigami-addons(kickoff)、plasma-pa(音量)、
  壁紙パッケージ、Plasma Login Manager、PipeWire/WirePlumber、Xwayland の GLX、
  kcm_style の xrdb 修正。PLM は 6.6 へ延期し、SDDM 0.21 はレシピのみ用意

## M42: KDE Plasma 6 (Wayland) デスクトップ設計(メタ分離・3段階チャンネル)(2026-11-19)

最初のデスクトップ環境として KDE Plasma 6 を Wayland で導入するための設計調査。
M42 時点の `desktop/` は 0 パッケージで、依存・OpenRC 統合・PoC 手順を確定した。

- [x] **設計メモ** — `docs/desktop-kde.md`。目標/非目標、バージョン固定、
  アーキテクチャ、依存インベントリ、OpenRC/PAM、QEMU PoC、フェーズ計画、リスク
- [x] **メタパッケージ分離** — `desktop/plasma-meta`(Plasma セッション)と
  `desktop/kde-applications`(KDE Gear アプリ)に分ける。`plasma-meta` は
  アプリを含めず、`kde-applications` は Plasma 本体に依存しない。
  将来は `kde-applications-{utilities,graphics,...}` のサブメタへ分割する
- [x] **チャンネル方針** — stable は **Linux 6.18 LTS + KDE Plasma 6.6 LTS**、
  testing は **Linux 7.3 + Plasma 6.8 の最新安定版**、unstable は
  **Linux 7.4-rc/mainline + Plasma 6.9 dev/beta** の挑戦的な構成にする。
  `core/linux` と `desktop/` は系列が分岐し、その他の `core` / `main` は共有。
  変更は必ず **Unstable → Testing → Stable** の順に検証し、Stable は LTS へ
  バックポートする
- [x] **LTS 基盤** — Plasma 6.6.7 LTS / Qt 6.8.5 LTS / KF6 6.18 / Wayland 1.25 /
  Mesa 26.2.7 / elogind 257.16 / Linux-PAM 1.7.3 / polkit 128 /
  PipeWire 1.6.7 / WirePlumber 0.5.19 / Plasma Login Manager 6.6.7 を候補に固定。
  KDE Gear は LTS が無いため、stable は Qt 6.8 で動く 25.04.3、
  testing は 26.08.0、unstable は 26.12 beta を固定する
- [x] **KWin と seat** — KWin 6 は libseat/seatd を使わず logind API に依存する。
  OpenRC では elogind が必須で、seatd との併用はしない
- [x] **PAM の課題** — 現在の shadow / util-linux / openssh / sudo は PAM 無効。
  PoC では PAM を `desktop/` に限定し、製品化時に `core` へ昇格して
  認証系を再ビルドする方針を記録。**M44 で `linux-pam` を core へ移し、
  shadow を PAM 対応にした**(SSH/doas の回帰テストは M45)
- [x] **カーネル** — DRM/KMS と virtio-gpu、入力は既存。音声(`CONFIG_SND*`)が
  未設定のため、PipeWire の前に HDA/USB/virtio-snd を追加する
- [x] **QEMU 調査** — QEMU 10.0.13 で `virtio-vga-gl` / `virtio-gpu-gl-pci` /
  `virtio-keyboard-pci` / `virtio-tablet-pci` / `egl-headless` が利用可能。
  ホスト EGL は GBM/surfaceless の llvmpipe で動作
- [x] **容量の課題** — build VM の root 98G が 100%(空き 896M)、`/var/tmp` 36G、
  `/mnt` 空き 12G。M43 着手前に古い成果物の整理か 200G への拡張が必要
- [x] **M43-1: セッション基盤** — `linux-pam 1.7.3`、`elogind 257.16`、
  `polkit 128`、`duktape 2.7.0`、`python-jinja2 3.1.6` / `python-markupsafe 3.0.3`
  を `desktop/` に追加。`initscripts` r17 に elogind/polkit の OpenRC サービスと
  polkitd アカウントを追加。VM の chroot でビルド・インストールし、
  `elogind` の起動、`loginctl show-seat seat0`、polkitd の D-Bus 登録を確認
- [x] **M43-2: グラフィックス基盤** — `wayland 1.25.0` / `wayland-protocols 1.49` /
  `libxkbcommon 1.13.2` / `xkeyboard-config 2.45`、`libdrm 2.4.134` /
  `libevdev 1.13.4` / `mtdev 1.1.7` / `libinput 1.32.0` / `pixman 0.46.4`、
  `libpng 1.6.59` / `libjpeg-turbo 3.2.1` / `freetype 2.15.0` / `harfbuzz 15.1.0` /
  `fontconfig 2.18.3` / `dejavu-fonts 2.37`、`libglvnd 1.7.0` + `mesa 26.2.7`
  (virgl / softpipe、LLVM なし)、`qtbase 6.8.5` / `qtshadertools 6.8.5` /
  `qtdeclarative 6.8.5` を追加。chroot で EGL 1.5 + OpenGL ES 3.1(softpipe)の
  コンテキスト生成と、offscreen + software backend での QML 起動
  (`QML_OK 6.8.5`)を確認
- [x] **M43-3: メタレシピ骨格** — `plasma-meta`(KWin / plasma-workspace /
  plasma-desktop / systemsettings / plasma-nm / plasma-pa / powerdevil / PLM など)
  と `kde-applications`(Dolphin / Konsole / Kate / Ark / Gwenview / Okular /
  Spectacle / KCalc / Filelight / KWalletManager / kio-extras)を追加。
  マーカーファイル方式で、中身のコンポーネントは M44 / M45 で追加する
- [x] **M43 後の修正** — インストール後に `/` が read-only になる問題
  (`/etc/fstab` の root UUID 不一致で OpenRC の root remount が失敗)。
  `initscripts` **r18** に `/usr/sbin/zignos-fstab`(マウント情報から fstab を
  生成)と boot の `root-rw` サービス(ro なら実デバイスで remount + 警告)を
  追加。stage3 の fstab 雛形と `install.md` / `stage3.md` に注意と復旧手順を
  記載。QEMU で不正 UUID のまま rw 起動することを確認
- [x] **M44: KF6 + KWin + Plasma 最小** — QEMU で `startplasma-wayland` を確認
- [x] **M45: フル Plasma** — 音声(PipeWire/WirePlumber/plasma-pa)、
  NetworkManager(plasma-nm)、電源(UPower/powerdevil)、設定、KDE アプリ、
  Xwayland GLX。PLM は Plasma 6.6 以降のため M46 へ
- [ ] **M46: 配布物** — デスクトップ入りイメージ/ISO、実機 GPU、次期 LTS 移行

## M41: リリース情報の一元管理(2026-11-19 検証)

ビルドごとに機械可読な **リリースマニフェスト** `release.json` を生成し、
サイト・ダウンロードページ・リリースノート・インストールガイドが同じデータを
参照するようにした。リリース名は **2026.11.19-alpha**。

- [x] **`release-manifest.py`** — schema 1 の JSON を生成。stage3 の
  revision / filename / size / SHA-256 / package_count / packages、zpkg、
  kernel、GRUB、base のトップレベルと closure、レシピ数、ビルド日、
  ソースコミット、起動検証、配布物を記録。`record-boot` と `validate` も持つ
- [x] **`make-stage3.sh`** — `release.conf` から release / revision を決定し、
  パッキング後に `release.json` と `.sha256` を生成。stage3 の DB は
  schema 2 以前の `version` のみのレコードにも対応
- [x] **配布物の自動生成** — 全チャンネルのレシピ tarball と zpkg バイナリを
  ビルド時に生成し、SHA-256 を manifest の `artifacts` に記録
- [x] **`qemu-test.sh`** — BIOS / UEFI の起動結果を `record-boot` で JSON に
  記録。記録失敗で起動試験を落とさない
- [x] **`publish-release.sh`** — manifest を検証し、`releases/` と
  サイトの `src/data/release.json` へ同じバイト列を配置
- [x] **サイト** — `{{stage3.package_count}}` などのトークンをビルド時に
  マニフェストから置換。`/releases.json` と `/releases/current/` を追加し、
  ダウンロード・ニュース・about・what-is も同じデータを参照
- [x] **initscripts r15** — `/etc/os-release` を `ZIGNOS 2026.11.19-alpha` に更新
- [x] **テスト** — 生成・旧 DB レコード・record-boot・validate の 4 unittest。
  シェルスクリプトの構文と shellcheck を確認
- [x] **stage3 r12** — 54 パッケージ / 977 MiB、zpkg 0.2.0、
  kernel 7.1.8-r4、GRUB 2.14-r2。同梱レシピは stable のみで、
  チャンネルの二重コピーも修正
- [ ] **起動検証の実測** — 今回は BIOS / UEFI / 実機とも `not-tested`。
  次回のイメージビルドで `qemu-test.sh check` の結果を manifest に反映する
- [ ] **CI 連携** — 現状はリリース時に `publish-release.sh` を手で実行する。
  ビルドからサイト公開までを自動化するのは将来

## M40: リリースチャンネルと安全な upgrade(zpkg 0.2.0)

ローリングリリースの破壊的変更に備え、レシピツリーを **stable / testing /
unstable** の3チャンネルに分け、`zpkg upgrade` を「何が変わるかを見せてから
実行する」コマンドにした。zpkg は **0.1.0 → 0.2.0**。

- [x] **ツリー構造** — `zignos-recipes/{stable,testing,unstable}/{core,main,desktop}`。
  初期状態は3チャンネル同一(162 レシピ/チャンネル、合計 486)。変更は
  unstable → testing → stable の順に昇格。内容変更時は必ず revision を上げる
- [x] **チャンネル選択** — `/etc/zpkg/make.conf` の `CHANNEL=`(既定 stable)、
  `ZPKG_CHANNEL`、`--channel`。`zpkg channel` で表示・永続切替。
  `$ZPKG_ROOT/usr/share/zignos/recipes/<channel>/{core,main,desktop}` を
  自動探索し、M39 以前のフラットツリーは stable として受理
- [x] **sync** — チャンネルツリーの検証・統計表示・archive prefix 検出に対応。
  `Recipe tree: 486 recipes (stable 76/86, testing 76/86, unstable 76/86)`。
  stage3 は stable のみ同梱し、testing/unstable は sync で追加
- [x] **upgrade の計画** — `internal/upgrade`。upgrade / rebuild / downgrade /
  new dependency、依存と makedepends の追加・削除・制約変更、孤立パッケージ、
  `upgrade_warning`、主要パッケージのメジャー版本変更、新 conflict、slot 変更、
  チャンネル変更を表示
- [x] **確認とダウングレード** — 通常は `Proceed? [Y/n]`。ダウングレードは
  `--allow-downgrade` が無ければ `[y/N]` の専用確認、あれば省略。`--yes` は
  通常確認を省略。非対話では `--yes` 必須
- [x] **全ビルド → インストール** — 計画した全パッケージを先に build/pack し、
  1つでも失敗すればシステムは無変更。インストールはパッケージ単位の
  トランザクションで、失敗時はそのパッケージだけロールバック。再実行で再開、
  クラッシュは `zpkg recover`
- [x] **整合性チェック** — 更新後に world/ターゲットを再解決し、closure の
  DB・manifest(パス・種類・symlink target・版)を検証。`--verify` は全ファイルの
  sha256 も照合。成功チャンネルを `$ZPKG_DB/.channel` に記録
- [x] **孤立パッケージ** — 以前の依存 closure にあり新しい closure で不要になった
  slot 0 のパッケージだけを対象に、既定は一覧表示。`--prune` で依存されていない
  ものだけ削除し、依存されているものは kept と表示。world 外の無関係な
  パッケージは対象にしない
- [x] **zbuild 側** — `bootstrap.sh` / `stage2.sh` / `build-system.sh` /
  `make-stage3.sh` / `make-image.sh` が `CHANNEL`(既定 stable)に対応。
  stage3/イメージは選択チャンネルだけを
  `/usr/share/zignos/recipes/<channel>` に同梱し、`make.conf` に CHANNEL を書く
- [x] **zpkg 0.2.0** — レシピ version を 0.2.0(revision 0)に変更。usage と
  provenance のフォールバックも 0.2.0。0.1.0-r11 からの upgrade を実走行で確認
- [x] **テスト** — config(既定/make.conf/env/legacy/TreeRoot)、sync(channel
  tree/legacy/mixed/archive prefix)、upgrade plan(actions/deps/警告/孤立)、
  integrity(欠落/種別/hash)、channel コマンド。`go test ./...` / `go vet ./...` 通過
- [x] **実走行** — VM の合成チャンネルツリーで stable 1.0 → testing 2.0 の差分表示・
  更新・整合性 OK、依存追加/削除、孤立の `--prune`、ダウングレードの確認と
  `--allow-downgrade`、ビルド失敗時に無変更、`--verify` の hash 検出、
  フラットツリーの legacy fallback を確認
- [x] **zpkg 0.2.0 / stage3 r12** — 54 パッケージ / 977 MiB。stable のみ同梱、
  `/etc/zpkg/make.conf` は `CHANNEL=stable`
- [ ] **セット全体のロールバック** — 現状はビルド全成功後にインストールし、
  失敗時はパッケージ単位で戻す。全パッケージを1トランザクションで巻き戻す
  仕組みは将来
- [ ] **チャンネル単位の sync** — 現状はツリー全体を置換する。1チャンネルだけを
  追加・更新するコマンドは将来
- [ ] **同一版数のチャンネル切替** — 内容が同じ version+revision のままなら
  upgrade では再インストールされない(revision 運用で回避)

## M39: 再現可能なビルド(2026-11-19 検証)

同じレシピ・ソース・ビルド環境から同じ成果物を目指すため、入力と出力を記録し、
binpkg の時刻を固定し、2 回ビルドの manifest 比較を実装した。

- [x] **SOURCE_DATE_EPOCH** — 既定 `946684800`(2000-01-01T00:00:00Z)。
  `ZPKG_SOURCE_DATE_EPOCH` → `SOURCE_DATE_EPOCH` → `/etc/zpkg/build.conf` の順。
  build 環境へ `SOURCE_DATE_EPOCH` / `KBUILD_BUILD_TIMESTAMP` /
  `KBUILD_BUILD_USER=zignos` / `KBUILD_BUILD_HOST=zignos-build` /
  `PYTHONHASHSEED=0` を渡し、時刻を埋め込むビルドを固定する
- [x] **umask 022** — サンドボックス/直接ビルドとも、bash の wrapper
  (`umask 022; exec "$0" "$@"`)経由でレシピを実行する
- [x] **binpkg の正規化** — gzip header と tar の全エントリ(dir/link/file)の
  `ModTime` を SOURCE_DATE_EPOCH に固定し、AccessTime/ChangeTime をゼロに。
  所有者・モード・内容・順序はビルドのまま(setuid 等を壊さない)
- [x] **work dir** — `build/<name>` から `build/<name>-<version>[-rN][-opts]` に
  変更し、バージョン間の HOME/GOCACHE/GOPATH 混入を防ぐ。`--clean` で work
  全体を削除。`--repro-check` は 2 回目の前に自動 clean
- [x] **ビルドログ** — 既定で `$ZPKG_CACHE/logs/<base>.log`。package / recipe /
  recipe digest / SOURCE_DATE_EPOCH / sandbox / network / started / build script
  を先頭に書き、stdout/stderr を tee。失敗時も残る。`BUILD_LOG=0` /
  `ZPKG_BUILD_LOG=0` で無効。sha256 を provenance に記録
- [x] **provenance** — `internal/provenance` が `provenance.json`(schema 1)を
  生成。package / recipe(repo・dir・全ファイルの digest・署名 key/generation)/
  sources(URL・file・sha256・size)/ build(USE・CFLAGS・MAKEOPTS・sandbox・
  network・epoch・started/finished・origin)/ toolchain(gcc/binutils/glibc/make/
  bash/go/zpkg/bubblewrap)/ dependencies / build_dependencies / environment
  (インストール済み全パッケージと hash)/ artifact(filename・sha256・size・
  manifest_sha256)/ log(path・sha256)。DB と binpkg sidecar(`.build.json`)に保存
- [x] **SPDX 2.3 SBOM** — `internal/spdx`。per-package は artifact の SHA-256、
  purl(`pkg:generic/zignos/<name>@<version>`)、runtime は `DEPENDS_ON`、
  makedepends は `BUILD_DEPENDENCY_OF`、toolchain は `BUILD_TOOL_OF`。
  system SBOM は合成 `SPDXRef-System-zignos` に全パッケージを `CONTAINS`。
  `creationInfo.created` は per-package が SOURCE_DATE_EPOCH、system が生成時刻。
  DB の `sbom.json` と binpkg の `.spdx.json` に保存
- [x] **CLI** — `zpkg provenance <pkg>` / `zpkg sbom <pkg>` /
  `zpkg sbom --system [-o <file>]` / `zpkg log [-p] <pkg>`。`zpkg info` は
  recipe digest・SOURCE_DATE_EPOCH・ログ・SBOM の有無を表示
- [x] **再現性検証** — `zpkg build --repro-check` が 2 回ビルドし、destroot の
  manifest(Kind/Path/Hash/Link)を比較。差分は path ごとに表示して失敗。
  一致時は `Reproducible: <pkg> (manifest matches, artifact <sha256>)`。
  binpkg のバイト一致は保証せず、hash の差は注記する
- [x] **レシピ修正** — `core/zpkg` を `go build -trimpath -buildvcs=false` に
  (r11)。`core/initramfs` は `find | sort`・mtime 正規化・`gzip -n` で
  initramfs を決定的に生成(r3)
- [x] **テスト** — provenance(recipe digest / environment / write-read)、
  SPDX(必須フィールド・SPDXID 一意性・relationship 参照整合性・system)、
  tar/gzip mtime、depComponents、diffEntries、config(build.conf / epoch 検証)。
  `go test ./...` / `go vet ./...` 通過
- [x] **実走行** — VM の ZIGNOS chroot で小レシピを `--repro-check` で 2 回
  ビルドして manifest 一致・binpkg バイト一致を確認。乱数レシピでは差分を
  検出して失敗。`ZPKG_SOURCE_DATE_EPOCH=1000000000` で tar/gzip の mtime が
  変わること、`--clean` が work を消すこと、`BUILD_LOG=0` でログが無いこと、
  実パッケージ(zlib / zpkg)で provenance・ログ・SBOM が生成されることを確認。
  system SBOM は 120 パッケージ + 合成 system で参照整合性を検証
- [x] **zpkg r11 / stage3 r11** — 54 パッケージ / 977 MiB。zpkg 0.1.0-r11 と
  新しいレシピツリーを同梱。zlib/zpkg の provenance・SBOM も収録
- [ ] **完全な固定ビルドルート** — 現状の sandbox はインストール済みシステム
  全体(読み取り専用)が見える。makedepends だけの root は次段階
- [ ] **全レシピのバイト一致保証** — 上流が時刻・ホスト名・パスを埋め込む
  ビルド(kernel / perl / openssl 等)は SOURCE_DATE_EPOCH とレシピ修正で
  改善するが、manifest 比較は内容の一致まで。tar のバイト一致は保証しない
- [ ] **ライセンス情報** — レシピに license メタデータがないため SBOM は
  `NOASSERTION`。レシピ形式に license を追加するのは将来

## M38: ビルド環境の隔離(2026-11-19 検証)

レシピの build スクリプトを bubblewrap のサンドボックス内で実行するように
した。root は読み取り専用、書き込みはパッケージの work ディレクトリだけ、
プロセスとネットワークは namespace で分離する。

- [x] **bubblewrap 0.13.1** — `core/bubblewrap` を追加し、base.list に同梱。
  meson で SELinux/man/tests/completion を無効化。libcap に依存
- [x] **カーネル namespace** — `x86_64-generic.config` に
  `CONFIG_NAMESPACES` / `UTS_NS` / `IPC_NS` / `PID_NS` / `NET_NS` / `USER_NS` を
  追加し、linux build の必須シンボル検査にも追加
- [x] **`internal/sandbox`** — bwrap 引数の構築、環境 allowlist、auto/require/off。
  root は `--ro-bind / /`、work のみ `--bind`、`/tmp` 等は tmpfs、
  `/etc/ssh` / `/etc/zpkg` / WiFi 設定等をマスク、`/etc/shadow` 等は `/dev/null`。
  PID/IPC/UTS namespace、hostname `zignos-build`
- [x] **capability 制限** — `CAP_CHOWN` / `CAP_FOWNER` / `CAP_DAC_OVERRIDE` /
  `CAP_FSETID` / `CAP_SYS_CHROOT` のみ。`CAP_SYS_ADMIN` なし
- [x] **環境変数** — `os.Environ()` を継承せず allowlist。`HOME` / `GOCACHE` /
  `GOPATH` は work 配下。proxy 系のみ引き継ぐ
- [x] **ネットワーク** — 既定は許可(`BUILD_NET=1`)。`ZPKG_BUILD_NET=0` で
  `--unshare-net`。レシピの `build_network`(`1`/`0`)がグローバルを上書き。
  `age` / `fzf` / `restic` は `1`
- [x] **auto/require/off** — `auto` は bwrap 不在/利用不可時に警告して直接ビルド、
  `require` は失敗、`off` は無効。`--no-sandbox` も追加。bwrap の起動前検査
  (`sandbox.Check`)で chroot など pivot_root 不能な環境を検出
- [x] **chroot 対応** — `zignos-enter.sh` が private mount namespace を作り、
  root を bind mount してから chroot するようにした。stage3 のディレクトリ
  chroot でもサンドボックスが動く。素の `chroot` は auto で直接ビルドに
  フォールバック
- [x] **レシピ修正** — `core/shadow` の `touch /usr/bin/passwd` を destroot 内に
  変更(読み取り専用 `/usr` で失敗する唯一のレシピ)
- [x] **ビルド環境の記録** — インストール済み `name@slot-version` の sha256 と
  件数を `meta.json` / binpkg sidecar に記録し、`zpkg info` に
  `build: bwrap, network on, env N packages` を表示
- [x] **bootstrap** — stage2 は bwrap 導入前のため `ZPKG_SANDBOX=off`。
  base 構築後は base の bubblewrap を使う
- [x] **テスト** — sandbox 引数/環境/モード、recipe の `build_network` の
  ユニットテスト。VM の ZIGNOS chroot で攻撃スクリプト
  (`/usr` 書き込み拒否、`/etc/shadow` マスク、`/proc` / `/dev` / chroot / work 利用可)、
  ネットワーク拒否とレシピ上書き、`shadow` / `iputils`(setuid) / `doas`(chown) /
  `eudev`(destroot バイナリ実行) / `openssl` / `linux`(カーネル + initramfs)の
  実ビルドを確認。`go test ./...` / `go vet ./...` 通過
- [x] **zpkg r10 / stage3 r10** — 54 パッケージ / 977 MiB。bubblewrap 同梱
- [ ] **最小依存ビルドルート** — サンドボックス内はインストール済みシステム全体
  (読み取り専用)。makedepends だけの root は次段階
- [ ] **resource limit / hook の隔離** — CPU/メモリ/ディスク制限、
  `post_install` / `post_remove` のサンドボックス化は将来

## M37: パッケージ署名と検証(2026-11-19 検証)

binpkg リポジトリの index とレシピツリーに Ed25519 署名を付け、trusted key /
ロールバック / 期限で検証する仕組みを追加した。外部の GPG や暗号ライブラリには
依存しない。

- [x] **鍵管理** — `zpkg key generate/import/list/remove`。PKCS#8 PEM の秘密鍵
  (0600 要求)と PKIX PEM の公開鍵。key ID は公開鍵の SHA-256(64 hex)。
  信頼済み鍵は `/etc/zpkg/trusted.d/*.pub`。TOFU はしない
- [x] **detached signature** — `<file>.sig` に schema / algorithm / keyid /
  signature を持つ JSON envelope。署名対象はファイルの実バイト列
- [x] **binrepo index** — `index.json` を schema 2 にし、`generation` / `expires` /
  `keyid` / 各エントリの `manifest_sha256` を追加。`mkindex --key` で署名し、
  `keys/<keyid>.pub` も出力。`packages/` 配置にも対応
- [x] **検証** — 署名、期限、generation、package sha256、manifest sha256 を検証。
  改ざん・期限切れ・ロールバック・不一致はハードエラー(ソースビルドへ
  黙ってフォールバックしない)。index/signature は毎回 fresh 取得
- [x] **レシピツリー** — `sign-recipes` が全 regular file の path / sha256 / size /
  mode を `recipes.manifest` に列挙して署名。`sync` はステージングツリーの
  署名・全ファイル・余計なファイルを検証してから置換
- [x] **ロールバック・期限** — `$ZPKG_DB/.security.json` に最後に受理した
  generation / SHA-256 / keyid を保存。世代の巻き戻しと同一世代のすり替えを拒否。
  `expires` の既定は +90 日。`ZPKG_ALLOW_UNSIGNED` は署名が無い場合だけ、
  `ZPKG_ALLOW_EXPIRED` は期限だけを許可する
- [x] **出所の追跡** — `meta.json` に `origin` / `origin_repo` / `origin_keyid` /
  `origin_generation` / `origin_index_sha256` / `origin_pkg_sha256` を記録し、
  `zpkg info` で表示。source build はレシピツリーの署名者も記録
- [x] **テスト** — 鍵生成・署名・改ざん・別鍵、ロールバック、期限、レシピの
  追加/削除/改ざん、`--allow-unsigned` の境界(壊れた署名は不可)、fresh fetch、
  binrepo の署名付き install をユニット/統合テストで確認。`go test ./...` /
  `go vet ./...` 通過
- [x] **実走行** — VM 上で一時鍵を使った binrepo install、index 改ざん・世代
  巻き戻し・期限切れ・package sha 不一致の拒否、署名付きレシピツリーの sync と
  改ざん拒否を確認
- [x] **zpkg r9 / stage3 再生成** — 53 パッケージ / 977 MiB。公式鍵はまだ生成せず、
  現行配布物は未署名のため `zpkg sync --allow-unsigned` が必要であることを docs に明記
- [ ] **公式署名鍵の運用** — 秘密鍵の生成・保管、公開鍵の配布、binpkg リポジトリの公開
- [ ] **GPG/OpenPGP 対応** — envelope の `algorithm` を拡張して将来追加

## M36: zpkg の依存解決 — アトム・バックトラック(2026-11-19 検証)

依存を名前だけで DFS していた方式を、パッケージアトムと決定的バックトラックに
置き換えた。パッケージ数が増えても制約・仮想パッケージ・競合を扱える。

- [x] **アトムパーサ `internal/depspec`** — バージョン制約(`>=`, `<=`, `>`, `<`, `=`,
  `!=`)、条件付き依存(`flag?pkg` / `!flag?pkg`)、USE 制約(`foo[ssl]` / `foo[-ssl]` /
  `foo[ssl?]`)、provides の `virtual/foo[-ver]` をパース。単体テスト付き
- [x] **リゾルバ `internal/resolve`** — 直接レシピ + provides 候補を「インストール済み
  → 直接名 → 名前順」で試す決定的バックトラック。バージョン / USE 制約と conflicts
  (選択済み + インストール済み)を検査し、失敗時は別候補へ戻る。結果は依存が先の
  トポロジカル順、循環はエラー
- [x] **provides の実用化** — `virtual/foo` を install すると provider を選び、world には
  provider を記録。`meta.json` に `provides` / `conflicts` を保存
- [x] **conflicts の実用化** — インストール前と解決時の両方で競合を検出
- [x] **逆依存** — `zpkg depends -r <pkg>` がインストール済み DB の `depends` /
  `builddepends` を provides 込みで照合。`zpkg remove` は逆依存があると停止し
  `-f` で強制できる
- [x] **optional dependencies / USE 連携** — 条件付き依存をリゾルバ内で評価し、
  依存先の USE 制約も候補選択に反映
- [x] **search** — provides も検索対象に
- [x] **テスト** — 単体(パース / バージョン順序 / provides / バックトラック / USE 制約 /
  条件 / インストール済み conflict)と CLI 統合(逆依存と remove ガード / virtual target
  の install と world 記録)。`go test ./...` / `go vet ./...` 通過
- [x] **実レシピ確認** — chroot で `zpkg depends networkmanager`、`zpkg depends -r glib`
  (networkmanager / sshfs)、`zpkg remove glib` の拒否を確認
- [x] **zpkg r8 / stage3 再生成** — 新しい zpkg をビルド環境へインストールし、stage3 を
  53 パッケージ / 976 MiB で再生成。同梱 zpkg 0.1.0-r8 とレシピ r8 を確認
- [ ] **SAT solver** — 将来課題。候補選択は `internal/resolve` に分離済み

## M35: zpkg sync — レシピツリーの同期(2026-11-19 検証)

stage3 同梱のレシピツリーはスナップショットで、新しいパッケージのレシピが
見つからない(`recipe not found`)ことがあった。レシピ自体を更新する
`zpkg sync` を追加した。

- [x] **`zpkg sync [--from <src>] [--dest <dir>] [-n]`** — stage3 tarball、
  レシピ tarball、展開済みディレクトリ、HTTP(S) URL を入力にできる。stage3
  tarball では `usr/share/zignos/recipes` だけを選択展開し、rootfs 全体は
  展開しない
- [x] **原子的置換** — 新ツリーをターゲットと同じファイルシステムの一時領域で
  検証(`core` / `main` とレシピ数)してから rename で差し替える。失敗時は
  旧ツリーを維持
- [x] **既定ソース** — `--from` 省略時は `ZPKG_RECIPE_URL`、次に
  `/etc/zpkg/sync.conf` の `RECIPEURL=` を使う
- [x] **テスト** — ディレクトリ / stage3 形式 tarball / URL / dry-run /
  不完全ツリーで旧ツリーが残ること、実行ビット保持を確認
- [x] **実走行** — 新しい zpkg を chroot にインストールし、レシピ tarball から
  `zpkg sync` → `zpkg search networkmanager` が 1.58.1-r3 を返すことを確認
- [x] **zpkg レシピ r7** — 新しい zpkg バイナリを stage3 に同梱
- 残: 配布 URL の運用(署名付きレシピ tarball は M37 で対応)

## M34: NetworkManager 1.58.1 を main に追加(2026-11-19 検証)

デスクトップ/ラップトップ向けのネットワーク管理を main/ に追加した。ZIGNOS は
OpenRC で systemd を使わないため、systemd 連携をすべて無効化した構成にしている。

- [x] **`main/networkmanager 1.58.1`** — `session_tracking=no`、`systemd_journal=false`、
  systemd unit/generator のインストールなし。polkit / SELinux / audit / ModemManager /
  PPP / oFono / OpenVSwitch / teamd / firewalld / concheck / CLAT を無効化。
  crypto は null、`nmcli` / `nmtui` を同梱
- [x] **OpenRC サービス** — `/etc/init.d/networkmanager` を同梱。
  `need localmount dbus`、`after udev`、`supervise-daemon` + `--no-daemon`。
  有効化は `rc-update add networkmanager default`
- [x] **`main/libndp 1.9`** — IPv6 Neighbor Discovery ライブラリ(NetworkManager の必須依存)
- [x] **`main/newt 0.52.25` / `main/slang 2.3.3`** — nmtui の TUI ライブラリ。
  newt は Python/Tcl バインディングと GPM を無効化、slang は X11 を無効化
- [x] **依存** — glib / dbus / eudev / libndp / util-linux / readline / newt。
  WiFi を使う場合は別途 `wpa_supplicant`(main)もインストールする
- [x] **検証(2026-11-19)** — dev root で libndp / dbus / NetworkManager をビルド・
  インストール。chroot で dbus-daemon と NetworkManager を起動し、
  `nmcli general status` / `nmcli device status` が応答することを確認。
  `nmtui` のリンク(newt/slang)と起動も確認
- [x] **レシピ数** — core 75 + main 86 = 161
- 残: 実機/イメージでの Ethernet/WiFi 接続試験

## M33: base に起動ユーティリティを追加(2026-11-18 完走)

M32 の stage3 起動試験で、OpenRC の hostname / loopback / sysctl サービスが
`hostname` / `ifconfig` / `sysctl` 不在で失敗していた。最小ベースの穴を埋める。

- [x] **`inetutils 2.8-r1` を base へ** — `hostname`(hostname サービス)と
  `ifconfig`(loopback サービス)。ping/ping6/ftp/telnet/tftp/traceroute は無効化し、
  ping は従来どおり `main/iputils` が提供する(ファイル競合を回避)
- [x] **`procps 4.0.7` を base へ** — `sysctl`(sysctl サービス)、ps/top/free など
- [x] **ビルド環境の修正** — inetutils の configure は `/proc/net/dev` の有無で
  `PATH_PROCNET_DEV` を定義するため、chroot ビルド時に `/proc` がマウントされている
  必要がある。M32 のビルド時に未マウントで失敗 → `/mnt/proc` をマウントして再ビルド
- [x] **stage3 再生成** — **53 パッケージ / 976 MiB**。inetutils と procps を収録
- [x] **BIOS イメージ起動試験** — **BOOT CHECK PASSED**。プロンプトが
  `root@zignos` になり、hostname/loopback/sysctl のエラーが解消
- 残: UEFI イメージでの確認、実機での起動

## M32: mdev → eudev(2026-11-18 完走)

GUI や周辺機器の自動認識に備えて、busybox mdev から **eudev 3.3.0** に移行した。

- [x] **`core/eudev 3.3.0`** — systemd-udev 系のスタンドアロン版。`--with-net-ifnames-default=no` で
  カーネルが付けた `eth0` / `wlan0` を維持(ドキュメント・dhcpcd と整合)。SELinux / SMACK /
  TPM2 / man ページは無効、blkid と libkmod を有効化。`hwdb.bin` はビルド時に生成
- [x] **`core/gperf 3.3`** — eudev のキーワード/hwdb 生成に必要(makedepends)
- [x] **initscripts r14** — `/etc/init.d/udev` を追加し、sysinit の mdev リンクを udev に置換。
  mdev スクリプトは緊急用に同梱するが無効。udev は devfs の後、`udevd --daemon` →
  `udevadm trigger` → `udevadm settle` で coldplug する。dhcpcd/dbus/chronyd/
  wpa_supplicant/nftables の `after` も udev に更新
- [x] **base.list に eudev** — トップレベル 34 / 依存込み 57(kmod/libblkid は既存)。
  既存の devtmpfs / proc / sysfs / netlink 設定で動作し、カーネル変更は不要
- [x] **stage3 再生成** — **51 パッケージ / 974 MiB**(eudev・kmod・gperf を追加)。
  `/etc/udev/hwdb.bin`、`/usr/lib/udev/rules.d`、`/etc/runlevels/sysinit/udev` を収録
- [x] **BIOS イメージ起動試験** — **BOOT CHECK PASSED**。devfs → udev 起動 → boot/default
  の順で進み、root ログインと `uname` を確認(TCG の IO-APIC パニックは既知の再試行対象)
- 残: UEFI イメージでの確認、実機での uevent/ファームウェアロード検証

## M31: 実用システムツール 20 個追加(2026-11-18 完走)

ベースの穴(timezone / 署名 / firewall / ログ / cron)を埋め、実機運用に必要な
保守・診断ツールを追加した。tzdata は base.list に入れて全システムでタイムゾーンを
設定できるようにし、残り 19 個は main/ に置いた。

- [x] **時刻** — `tzdata 2026f`(tzcode + tzdata。`/etc/localtime` は UTC、`/usr/share/zoneinfo` を提供)。
  glibc が持つ tzselect/zdump/zic との競合を除き、データだけを所有する
- [x] **GnuPG** — `gnupg 2.5.24` + `libgpg-error 1.61` / `libgcrypt 1.12.4` /
  `libassuan 3.0.2` / `libksba 1.9.0` / `npth 1.8` / `pinentry 1.3.3`(curses/tty)。
  SQLite を有効にして keyboxd/TOFU を利用。スマートカード・TPM・dirmngr は無効
  (TLS ライブラリを入れていないため keyserver 取得は不可。署名/検証/暗号化は可)
- [x] **cron / ログ** — `cronie 1.7.2`(PAM/SELinux/audit/anacron 無効、crontab 4755)、
  `logrotate 3.22.0` + `popt 1.19`(週次・dateext・compress の既定設定)
- [x] **firewall** — `nftables 1.1.7` + `libnftnl 1.3.2`(readline CLI、JSON/xtables 無効)。
  `/etc/nftables.conf` と OpenRC サービスを同梱
- [x] **保守・診断** — `cpio 2.15`、`lm-sensors 3.6.2`、`screen 5.0.2`、
  `gdb 18.1`(Python/NLS 無効、gdbserver 同梱)、`sshfs 3.7.7` + `fuse3 3.18.3` + `glib 2.88.4`
- [x] **initscripts r12** — `crond` / `nftables` サービスを追加(どちらも opt-in)
- [x] **ビルド修正** — GCC 16 の C23 既定で壊れる cronie/cpio は `-std=gnu17`、
  nftables は libedit ではなく readline を選択、cpio の rmt と gdb の bfd/locale は
  tar/binutils と重複するため除外、fuse3 は `/dev/fuse` を作らず fusermount3 を 4755 に
- [x] **実走行(2026-11-18)** — chroot で全 19 パッケージをビルド・インストール。
  gpg の鍵生成/署名/検証、logrotate のローテーション、nft の ruleset 読み込み、
  cpio/screen/sensors/sshfs の起動を確認
- [x] **stage3 再生成** — base 33 / 依存込み 55、**stage3 48 パッケージ / 967 MiB**。
  `/usr/share/zoneinfo/Asia/Tokyo`、`/etc/localtime`、crond/nftables サービスを収録

## M30: CLI ツール 26 個追加(2026-11-18 完走)

ベースを最小のまま、実用 CLI を main/ にまとめて追加した(すべて `zpkg install`)。

- [x] **ネットワーク診断** — `iputils 20250605`(ping/arping/tracepath、ping は setuid)、
  `ethtool 7.2`(libmnl)、`mtr 0.96`(ncurses)、`nmap 7.993`(同梱 pcap/pcre/zlib、
  zenmap/ndiff/nping は無効)、`whois 5.6.6`(perl / libxcrypt)、`iperf 3.22`
- [x] **ビルド・開発支援** — `automake 1.20`(perl/autoconf)、`libtool 2.6.2`、
  `ccache 4.14.3`(xxhash。redis/http バックエンドは無効)、`sqlite 3.54.1`
  (FTS5/readline)、`fzf 0.75.0`(Go)、`lua 5.4.9`(readline)
- [x] **圧縮・ファイル操作** — `7zip 26.06`(7zz と 7z symlink)、`lz4 1.11.1`、
  `brotli 1.2.1`、`pigz 2.8`、`pv 1.12.7`、`nnn 5.3`、`entr 5.9`
- [x] **監視・セキュリティ** — `btop 1.4.8`、`wireguard-tools 1.0.20260223`(libmnl)、
  `age 1.3.2`、`restic 0.19.1`(いずれも Go ソースビルド)、`zsh 5.9.2`、
  `moreutils 0.70`(man ページは xsltproc が必要なため省略)
- [x] **依存追加** — `xxhash 0.8.3`(ccache が使用)
- [x] **実走行(2026-11-18)** — chroot に 26 パッケージをインストールし、
  ping/ethtool/mtr/nmap/whois/iperf3、automake/libtool/ccache/sqlite3/fzf/lua、
  7zz/lz4/brotli/pigz/pv/nnn/entr、btop/wg/age/restic/zsh/sponge の動作を確認
- ベースは変更なし(base.list 32 / 依存込み 54)


## M0: リポジトリ骨格(完了条件)

- [x] `studio-nosa-tech` 配下に 4 リポジトリを作成済み(`zignos` / `zpkg` / `zignos-recipes` / `zignos-build`)
- [x] 各リポジトリに骨格ファイルと設計ドキュメントを初回コミット済み
- [x] zpkg が Go モジュールとして `go build` できる

## M1: zpkg v0(完了条件)

v0 のコマンド: `zpkg build|install|remove|list|search|depends`

- [x] 依存のトポロジカルソート(循環検出含む)
- [x] ソース取得(キャッシュ付き)+ sha256 チェックサム検証(実ダウンロード + 改変検知も確認)
- [x] destroot へのビルド(`build` スクリプト実行契約の実装)
- [x] マニフェスト記録 + 競合検出 + install / remove(競合は hello-conflict フィクスチャで実証)
- [x] テストレシピ(hello / hello2 / dl-test)の install → remove が通る(2026-11-15、Windows Git Bash e2e。VM では同手順 — zpkg/README.md のクイックスタート)
- [x] `go vet` / `shellcheck`(全 15 スクリプト)クリーン

## M2: ベースシステム全レシピ化(完了条件)

土台は LFS 13.1-systemd(GCC 16.2.0 / Glibc 2.44 / Binutils 2.47 / Linux 7.1.8)。一時システム(cross ビルド)は zignos-build の stage スクリプトが担当し、**最終システムは zpkg レシピで組み立てる**。

- [x] `stage0.sh`: LFS ch4/ch5/ch6(cross toolchain + 一時ツール)を書籍忠実に実装
- [x] `stage1.sh`: ch7(chroot・essential files・追加一時ツール + ninja/meson + Go bootstrap)
- [x] `stage2.sh`: zpkg で glibc → 圧縮ライブラリ → binutils/gcc → ユーザーランド → go → zpkg 自家ホスト(core 25 レシピ)
- [x] ソース 48 ファイルの sha256 を実ダウンロードで確定し、レシピの checksums に反映
- [x] zpkg: build スクリプトへ `ZPKG_CACHE` を公開(pkgconf が meson tarball を参照)
- [x] build VM で `bootstrap.sh` が最後まで通る — **2026-11-15 完走**(26 パッケージが zpkg DB 登録、zpkg 0.1.0 自家ホスト、go 1.27.4 ソースビルド、`/etc/zignos-release` 生成)
- [ ] 残レシピの追加(e2fsprogs・util-linux 最終版・shadow などは M4 で継続)

### 実走行で修正したもの(2026-11-15、build VM suiren-zpkg)

- **bootstrap/stage 側**: preflight の `makeinfo` チェック、`$ZIGNOS_ROOT/tmp` 作成、`set -e` 安全化、symlink 冪等化(`ln -sfnv`)、essential files に `tty` 等の標準グループ追加、chroot への `resolv.conf` 提供と busybox のキャッシュシード、stage 再開モード(`all|stage1|stage2`)と vfs 再マウントガード
- **zpkg コア**: patch/diff sources は展開せず `$ZPKG_SRC` へ配置、`usr/share/info/dir` を所有権対象から除外、**ファイル置換を rename で原子的に**(実行中バイナリの ETXTBSY 回避 — 自家ホストに必須)
- **レシピ**: glibc install を `-j1`(並列 install レース)、gcc はオプション生成に mawk(gawk 5.4.1 回帰回避)、coreutils の destroot 内 `usr/sbin` 生成、busybox 1.37.0 へ更新 + TC アプレット無効化(kernel 6.8+ で CBQ UAPI 削除)+ バイナリのみインストール(coreutils と `[` 等で衝突)、go に `GOROOT_FINAL`(trimmed バイナリの GOROOT 検出)

## M3: 起動イメージ(完了条件)

- [x] Linux kernel レシピ + 最小設定(allnoconfig + qemu-x86_64 断片: virtio / ext4 / serial / BINFMT_SCRIPT / BLK_DEV)
- [x] init システム決定 — **OpenRC 本命(M4)/ busybox init(M3)/ mdev**(design-system.md 参照)
- [x] rootfs イメージ生成 + QEMU 起動 — **2026-11-15 `BOOT CHECK PASSED`**(rc.init バナー表示 + ゲストシェルが `uname -r` に応答、serial console)
- [x] 追加レシピ: `bc` / `bison`(kernel kconfig 用)/ `elfutils`(libelf — objtool 用)

### M3 実走行で修正したもの(2026-11-15)

- zpkg: `ZPKG_RECIPE_DIR` を build スクリプトへ公開(レシピがカーネルコンフィグ断片などの資産を持てる)
- kernel 断片: `BLOCK`/`BLK_DEV`(allnoconfig で Block devices メニューが消え virtio_blk が黙って落ちる)、`BINFMT_SCRIPT`(無いと `#!/bin/sh` init が ENOEXEC で起動しない)
- 追加: busybox 1.37.0(TC アプレット無効化 — kernel 6.8+ で CBQ UAPI 削除)+ バイナリのみインストール(coreutils と `[` 等で衝突するため)
- go: `GOROOT_FINAL=/usr/local/go`(trimmed バイナリの GOROOT 検出)
- make-image / qemu-test: tar exclude の `./` 照合問題、`timeout` に関数を渡せない問題、子 bash への環境変数引き渡し、bootfiles の実行権限

## M4b: 実用化(継続)

- [x] **GRUB 2.14 レシピ + パーティション済みブータブルイメージ** — make-image.sh が MBR パーティション + システムコピー + GRUB core.img 手動導入(prefix `(hd0,msdos1)/boot/grub` を grub-mkimage で明示)+ serial grub.cfg
- [x] **QEMU GRUB ブート — 2026-11-15 `BOOT CHECK PASSED`**(BIOS → GRUB → kernel → OpenRC → agetty)
- [x] **zpkg バイナリキャッシュ**(Portage buildpkg 相当): ビルド成功時に destroot を `$ZPKG_CACHE/binpkgs/<name>-<version>.pkg.tar.gz` に pack、install は一致する binpkg を再利用(`ZPKG_NO_BINPKG=1` で強制ソースビルド)。grub で実走行確認
- [x] **installer(実ディスク版)** — `zignos-install [--yes] /dev/sdX`: MBR 1パーティション + 実行中システムのコピー + GRUB 導入 + PARTUUID の fstab/grub.cfg。**2026-11-16 実走行合格**: ゲスト内で空白 8G ディスクへインストール → そのディスクを GRUB 単体起動して `TARGET-BOOT-OK 7.1.8`(ログイン込み)。イメージには `/usr/sbin/zignos-install` として同梱
- [x] initscripts の本格化 — **shadow 導入済み(2026-11-16)**: login/passwd/su/chpasswd がシリアルコンソールで動作(root/zignos で自動ログインテスト合格)、自動ログイン廃止。ca-certificates・openssh は完了(M5)
- [x] stock OpenRC サービスの依存整備 — **2026-11-15 完走: boot runlevel 16 サービス中 15 が [ ok]**(残 1: hwclock の RTC 認識 — カーネル設定は適用済み、要調査)
- [x] 追加レシピ: `procps 4.0.7`(sysctl/ps)、`kbd 2.10.0`(keymaps)、`inetutils 2.8`(ifconfig/loopback)、`autoconf 2.73`(kbd testsuite 用)、`libcap`
- [x] kernel 断片: `BINFMT_MISC`(binfmt サービス)、`RTC_CLASS`/`RTC_DRV_CMOS`/`RTC_HCTOSYS`(hwclock)
- [x] e2fsprogs: fsck.ext2/3/4 リンクを提供(--disable-fsck はフロントエンドのみ無効)、openrc は `-Duucp_group=root` で cachepath 警告解消
- [x] network/netmount サービスを runlevel から除去(未整備のため)
- [x] stray symlink `/usr/libexec/rc/console → /proc/self/mounts` を除去(save-keymaps がディレクトリ作成に失敗していた原因)
- [x] 追加レシピ(2026-11-16): `shadow 4.20.2`(yescrypt)+ `libxcrypt 4.5.2`(shadow の依存)
- [x] ca-certificates(Mozilla bundle via curl.se)— chroot 内の zpkg https fetch が TLS 検証付きで成功することを確認
- [x] openssh 方向(リモート運用)— M5 で完了(sshd + ホストからの SSH ログイン検証)
- [x] デバイス管理: **mdev 継続**を決定(比較表と判断理由は design-system.md。USB hotplug・永続命名が要る時点で eudev)
- [ ] リポジトリの公開方法(その時点で Private → Public 判断)

### M4b-3 実走行で修正したもの(2026-11-15)

- **OpenRC サービススクリプトの shebang は `#!/sbin/openrc-run` でなければならない** — `#!/bin/sh` のサービスは OpenRC が黙ってスキップする(エラーなし)。console/mdev サービスを修正して agetty が起動するようになった — 「シェルが表示されない」問題の真の原因
- **M4b(2026-11-16 追記)**: console サービスは `command_args` ではなく **`command_args_foreground`** を使う(supervise-daemon は通常の args だと stdio を /dev/null に繋ぎ、agetty が起動してもコンソールに何も出ない)。agetty の引数順は「ポート → ボーレート」(util-linux)。起動チェックは**解決済み出力のみ**をマッチする(入力エコーの誤検知排除)+ ログインフロー(root/zignos)対応、TCG の起動遅延に合わせたタイミング調整
- chroot 内 https fetch が CA 無しで TLS 失敗 → 当面はキャッシュシード運用(手動 chroot のたびに vfs 再マウントが必要な点も再確認)
- 孤立 qemu がイメージの書き込みロックを保持する問題 → 実行前の pkill(`[q]emu-system` ブラケット記法 — 素のパターンは自分自身にマッチして自殺する)
- 40G ツリーの ext4 が二度の破損を起こし `/bin` symlink 等が消失 → オフライン e2fsck + root symlink 再構築の手順確立(破損の根本原因は kill された make-image/chroot の異常終了の連鎖)

### M4b 実走行で修正したもの(2026-11-15)

- **make-image: exclude がマウントポイント自体を消していた** — `dev/proc/sys/run` を除外した結果、イメージに `/dev` 等が存在せず devtmpfs も OpenRC も全滅(ユーザー起動時の `/dev/null: No such file or directory` カスケード)。コピー後にマウントポイント(dev/proc/sys/run/tmp/opt/var/tmp/var/lib/seedrng)を再作成するよう修正
- make-image: leftover vfs マウントが tar に混入する問題(proc/sys/dev/run を除外 + 事前 unmount)、40G イメージの ext4 破損対応(e2fsck)、同一 backing file への複数 loop アタッチが page cache 不整合を起こす問題(全 detach + drop_caches を make-image 自身に組み込み)
- GRUB ブート fs: e2fsprogs 1.47+ 既定の `orphan_file`/`metadata_csum_seed` は GRUB 2.14 未対応(mkfs で機能制限)
- grub-install の loop probing は chroot 環境で誤った UUID を埋め込む → **grub-mkimage による手動 core.img + dd 導入**に変更
- qemu-test: KERNEL 未指定時は GRUB ブート(直接 kernel ブートも `KERNEL=` で残存)
- make-image: `$ZIGNOS_ROOT/dev` はホスト `/dev` の bind なので `umount $ZIGNOS_ROOT/dev/pts` がホストの devpts を外すことがある(「sudo: unable to allocate pty」)→ 自己修復ガード(mountpoint チェック + devpts 再マウント)を追加
- **hwclock 解決(2026-11-16)**: `CONFIG_RTC_CLASS` だけでは sysfs エントリしか作られず `/dev/rtc0` が無い → **`CONFIG_RTC_INTF_DEV`** を断片に追加して `Setting system clock ... [ ok ]` を確認
- **installer の実走行で修正**: `partprobe` は base system に無い(parted 未導入)→ `partx -u` に変更、対象ディスクサイズ不足(4G→8G)、**最小カーネルは `root=UUID=` を解決できない** → PARTUUID に変更(disk-id + パーティション番号は vda/sda の変更に強い)
- network サービスは未設定で除去済み

## M24: initramfs + UEFI + 汎用カーネル(2026-11-17)

- [x] **`core/initramfs`** — `zignos-mkinitramfs`(busybox + /init を cpio+gzip)と
  `/usr/lib/zignos/initramfs/init`。`root=UUID=`/`LABEL=`/`/dev/*` を busybox blkid で
  解決し、`mount -o ro` → `switch_root`。失敗時は rescue shell。`-m` でモジュール同梱
- [x] **汎用カーネル** — `x86_64_defconfig` + `core/linux/x86_64-generic.config`：
  起動系(ACPI/APIC、SATA AHCI、NVMe、USB/XHCI/storage/HID、VT/VGA/simpledrm/fbcon、
  ext4/vfat、virtio、主要 NIC)は **=y**、GPU/WiFi/追加 NIC/FS は **=m**。
  `make modules_install` + `kmod depmod`、ビルド時に `/boot/initramfs.img` を生成
- [x] **`core/kmod 34.3`** — modprobe/depmod/insmod/lsmod(libkmod)。initscripts r8:
  mdev を hotplug helper に登録、`/etc/mdev.conf` の MODALIAS ルールで自動ロード、
  `console-vga` を default runlevel に追加
- [x] **GRUB の BIOS + UEFI ビルド** — `i386-pc` と `x86_64-efi`(601 モジュール)を
  別ビルドツリーで構築し同梱(grub r1)
- [x] **イメージ** — root=UUID + initramfs に統一。`UEFI=1` で GPT(100MiB ESP +
  ext4 root)+ `grub-mkstandalone` の `BOOTX64.EFI` を生成。BIOS 版は従来の MBR + core.img
- [x] **インストーラ** — 起動ファームウェアを判定し、UEFI なら GPT+ESP
  (`/EFI/BOOT/BOOTX64.EFI`、NVRAM 登録なし)、BIOS なら MBR。grub.cfg は UUID + initrd
- [x] **QEMU テスト** — `UEFI=1` で OVMF(edk2)の pflash 起動に対応
- [x] **実走行検証(2026-11-17)**:
  - BIOS イメージ: `BOOT CHECK PASSED`、`/proc/cmdline` が `root=UUID=...`(initramfs が解決)、
    `console`/`console-vga`/`mdev`/`dbus`/`sshd`/`chronyd` started、`mdev -s` が
    `cfg80211` を自動ロード、`modprobe iwlwifi` / `modinfo i915` が動作
  - UEFI イメージ(OVMF): `BOOT CHECK PASSED`、`/sys/firmware/efi` あり、
    `simpledrm` + `fbcon` で VGA コンソール有効、GPT の `/dev/vda2` を UUID でマウント
  - **UEFI インストーラ e2e**: 12G 空ディスクへ GPT+ESP でインストール →
    `ZIGNOS-INSTALL-COMPLETE` → そのディスク単体を OVMF で起動 → `TARGET-BOOT-OK 7.1.8`
  - **BIOS インストーラ e2e**: MBR へインストール → 単体起動 → `TARGET-BOOT-OK 7.1.8`
- [x] **実走行で踏んだ罠**:
  - busybox が**動的リンク**で initramfs 内で実行不能(`/init` が ENOENT)→
    `CONFIG_STATIC=y` で静的ビルドに変更(busybox r1)
  - `busybox --install -s` のリンク先が**ビルド時の一時パス**になる → 展開ツリー内で
    `chroot "$TMP" /bin/busybox --install -s /bin` して `/bin/busybox` を指すように
  - `mke2fs` のサイズ引数は `-b` 未指定だと **1KiB 単位**(1/4 の FS を作って populate 失敗)
    → `-b 4096` を明示
  - GPT の**バックアップテーブル末尾 34 セクター**まで ext4 を広げると
    「bad geometry ... exceeds size of device」→ root パーティションと FS を
    末尾 34 セクター手前で揃える
  - make-image の `unmount_vfs` が `$ZIGNOS_ROOT/dev`(ホスト /dev の bind)経由で
    **ホストの devpts を外し、build VM の sshd を壊した** → unmount を廃止
    (tar の exclude で十分)
  - TCG で既知の `IO-APIC + timer doesn't work!` パニックが OVMF 起動でも稀に出る
    → 再試行で通る(従来どおり)

## M23: 実機インストール準備(2026-11-17)

- [x] **`docs/install.md`** — SystemRescue 13.03 を推奨 Live ISO とし、入手/検証/USB
  書き込み、方法 A(ZIGNOS USB → `zignos-install`)、方法 B(イメージ直書き + 拡張)、
  方法 C(レスキュー/chroot)、初回設定・WiFi・トラブルシューティングを記載。
  カーネル設定の参考として Gentoo ハンドブック(Configuring the Linux kernel)を紹介
- [x] **`zignos-install` の実機対応** — NVMe/eMMC のパーティション名(`nvme0n1p1`)に対応。
  grub.cfg を `console=tty0 console=ttyS0` に(timeout 5 秒)
- [x] **イメージの root=PARTUUID 化** — `make-image.sh` が MBR の disk id から PARTUUID を
  求めて grub.cfg に書く。イメージを USB/SATA/NVMe のどこへ `dd` しても起動できる
  (従来は QEMU 専用の `/dev/vda1`)。**実走行で罠**: GRUB の `boot.img` を 446 バイト
  書くと MBR disk id(オフセット 440)がゼロ上書きされ PARTUUID が壊れる → **440 バイト**
  に変更し、書き込み後に disk id と PARTUUID の一致をアサート。`BOOT CHECK PASSED`
- [x] **initscripts r6** — VGA ログイン用 `console-vga`(agetty tty1)を同梱。
  ただし現カーネルに `CONFIG_VT` が無いため **runlevel には未登録**
  (VT 追加後に `rc-update add console-vga default`)。securetty に tty1/tty2 を追加、
  `wpa_supplicant` が `/etc/conf.d/wpa_supplicant` を読むよう修正(`WPA_IFACE`)
- [ ] **実機用カーネルプロファイル** — ACPI/APIC/SATA/NVMe/USB/VT/有線・無線ドライバ。
  現行 `qemu-x86_64.config` は virtio + serial のみ(実機ブートの次作業)

## M22: WiFi スタック + D-Bus + HW 情報ツール(2026-11-17 完走)

- [x] **D-Bus 1.16.4(core、meson ビルド)** — system bus のみ(セッションバスは GUI 導入時)。
  `messagebus` アカウント(uid/gid 25)は initscripts、machine-id は `dbus-uuidgen --ensure`
  (サービスの `start_pre`)。selinux/apparmor/libaudit/systemd/x11_autolaunch は無効
- [x] **WiFi userland(main/)** — `libnl 3.12.0`(nl80211 の土台)/ `wpa_supplicant 2.12`
  (WPA2/WPA3、nl80211 + OpenSSL + D-Bus 制御 IF)/ `iw 6.17`(scan/link)。rfkill は
  util-linux が `/usr/sbin/rfkill` を提供するため**別パッケージにしない**(ビルド中に
  「already owned by util-linux」で判明 → レシピ削除)
- [x] **HW 情報ツール(main/)** — `lshw B.02.20` / `dmidecode 3.7` / `smartmontools 7.5`(smartctl)。
  実機持ち込み時の型番・メモリスロット・ディスク健全性の確認用
- [x] **linux-firmware 20261019(main/)** — kernel がロードする firmware 一式(導入 2.0 GiB、
  7794 ファイル)。tarball 1.0 GiB かつ 12G イメージの空きが ~3.9 GiB しかないため
  **base.list 外**。実機では `zpkg install linux-firmware` で導入。`make dedup` は
  rdfind 未導入のため未使用。検証: インストール → 空白入りパスを `zpkg owner` で解決 →
  削除で `/lib` が残ることまで確認
- [x] **manifest の空白パス対応** — linux-firmware に `...Intel Corp.-VALLEYVIEW C0
  PLATFORM.txt` のような空白入りファイル名があり、旧パーサ(`strings.Fields`)が
  `malformed file entry` で停止。**空白・引用符・バックスラッシュを含むパスを Go の
  クォート形式で書く**ようにし、旧形式の行も読めるよう後方互換を維持(unit test 追加)。
  インストール先は usr-merge に合わせて `/usr/lib/firmware`(kernel は `/lib/firmware`
  経由で解決)
- [x] **usr-merge 削除バグ(重大)** — linux-firmware の remove で、マニフェストの
  `dir lib` を空ディレクトリとして `os.Remove` した結果 **`/lib` シンボリックリンクが
  消え**、動的リンクのバイナリが全て `required file not found` で起動不能になった。
  ディレクトリ掃除は **Lstat で実ディレクトリと確認できたものだけ**に修正し、
  `/lib` が残る回帰テストを追加。chroot は `ln -s usr/lib /lib` で復旧
- [x] **initscripts r4** — messagebus アカウント + `init.d/dbus`(boot runlevel、
  `start_pre` で uuid 生成と `/run/dbus`)/ `init.d/wpa_supplicant`(`WPA_IFACE` で IF 指定、
  ctrl_interface は `/run/wpa_supplicant`・group wheel)。**r5 で起動試験の修正**:
  dbus に `--nofork`(fork すると supervisor が crash と誤認し多重起動)、sshd を
  supervise-daemon + `-D` に(pidfile が無く「crashed」表示だった)、wpa_supplicant は
  default runlevel から外す(wlan の無い機体で failed になるため。WiFi 機で
  `rc-update add wpa_supplicant default`)
- [x] **zpkg: upgrade 時の不要ファイル削除** — 旧マニフェストにあって新マニフェストに
  無いファイルを、内容一致(sha256/リンク先)を条件に削除。編集済みファイルは残す。
  削除は backup 経由なので失敗時ロールバック可能(unit test + `prunepkg` の
  v1→v2 e2e で確認: drop だけが消え keep は残る)
- [x] **zpkg レシピの罠** — `cp -a /sources/zignos-zpkg "$ZPKG_WORKDIR/zpkg-src"` は
  workdir に旧コピーがあると**その中へネスト**し、古い v0 バイナリを黙って再ビルド
  していた(実走行で判明)。`rm -rf` してからコピーするよう修正し revision 1 に。
  さらに bootstrap の Go は trimmed ビルドで `GOROOT` を環境からしか取らないため、
  レシピで `GOROOT=/usr/local/go` を既定にする修正(r2)
- [x] **base.list 85 パッケージ** — dbus + libnl/wpa_supplicant/iw を追加。
  カーネル側は CFG80211/MAC80211 + ドライバ + firmware が実機で別途必要(コメントに明記)
- [x] **dbus ビルドの知見** — 1.16 は autotools を削除済み(meson のみ)。`--runstatedir` は
  meson に無く、`tests` オプションも無い(`modular_tests`/`asserts`)。`modular_tests` は
  combo なので **`disabled`**(`false` は不可)
- [x] 実走行検証(2026-11-17): dbus 1.16.4 + WiFi/HW 7 パッケージをビルド・インストール、
  `dbus-uuidgen --ensure` が `/var/lib/dbus/machine-id` を生成、`wpa_supplicant v2.12` /
  `iw 6.17` / `lshw B.02.20` / `dmidecode 3.7` / `smartctl 7.5`、`zpkg list` **101**
- [x] **イメージ再生成 + ゲスト起動確認(2026-11-17)**: `BOOT CHECK`(ログイン込み)+
  `rc-service dbus status` = started(プロセスは supervise-daemon + dbus-daemon の 2 行)、
  `dbus-send ... ListNames` が success、`ss -ltn` に :22(sshd started)、
  wpa_supplicant は default runlevel に居ない(設計どおり)
- [ ] 次: 実機 WiFi 検証(kernel の CFG80211/MAC80211 + ドライバ + firmware を断片へ追加)

## M21: CLI ツール 13 個追加(2026-11-17 完走)

- [x] **main/ に 13 レシピ** — `tree 2.2.1` `jq 1.8.2` `zip 3.0` / `unzip 6.0`(Info-ZIP)/ `ncdu 1.22` `socat 1.8.1.3` `lsof 4.99.7` `strace 6.19` `libpcap 1.11.0` / `tcpdump 4.99.7` `dosfstools 4.2`(mkfs.vfat — EFI 準備)/ `pciutils 3.15.0`(pci.ids をレシピ資産として同梱)/ `sysstat 12.7.7`。base.list は据え置き(81)
- [x] 実走行で修正したもの(古いパッケージの現代環境対策が集中):
  - **tree**: タグアーカイブの man ページは `doc/tree.1`
  - **zip 3.0**: `unix/configure` のプローブが現代環境を誤検出し `-DZMEM`(glibc と競合)を注入 → **flags ファイルを事前作成**(unix/configure より新しい mtime にして make に再生成させない)
  - **unzip 6.0**: `unxcfg.h` の古式 `gmtime()/localtime()` 宣言パッチ + **`linux_noasm`**(linux ターゲットは 32bit CRC asm を x86_64 でアセンブルしてしまう)
  - **socat**: OpenSSL 4 で `ASN1_OCTET_STRING` 非透明化 → `--disable-openssl`(リレー機能には不要)
  - **strace**: kernel 7.1 で io_uring 構造体の予約フィールド名が変わった → パッチではなく **`--enable-bundled=yes`**(strace 同梱ヘッダを使う。エラーメッセージ自体が指示してくれた)
  - pciutils: pci.ids の全ミラーが VM から到達不能だったため、Debian スナップショットを**レシピ資産として同梱**(実機では `update-pciids` で更新)
- [x] 実走行検証: 13 パッケージ全ビルド・インストール(`zpkg list` 94)。tree/jq/zip/unzip/ncdu/socat/lsof/strace/tcpdump+libpcap/mkfs.vfat/**lspci(pci.ids でデコード表示)**/iostat すべて動作
- [ ] 次: 実機ブート検証、GUI 調査、binpkg リポジトリの署名(配布開始時)

## M20: slots 共存(2026-11-17 完走)

- [x] **DB レコードを `<name>@<slot>` キー化** — slot "0"(既定)は素の名前ディレクトリのまま(既存レコード移行不要)、非 0 スロットは `name@slot` で共存
- [x] **競合ルール** — 同一 name+slot は upgrade、**別スロット・他パッケージとのファイル重複はエラー**
- [x] **remove は全スロット削除**(各スロット毎にジャーナル)、`upgrade` はレシピのスロットのみ更新(他スロット温存)
- [x] **install の rec に Slot を記録** — 記録漏れがあるとスロットが素の名前に潰れる(実走行で発見・修正)
- [x] ユニットテスト: スロットキー / 共存 / クロックスロット競合 / 全スロット削除。実機 e2e: slot 0(v1.0)と slot 1(v2.0)が共存し、slot 0 を 1.5 に upgrade しても slot 1 は温存、slot 1 が slot 0 のファイルを要求すると競合で拒否
- [ ] 次: 実機ブート検証、GUI 調査、binpkg リポジトリの署名(配布開始時)

## M19: binpkg リポジトリ対応(2026-11-17 完走)

- [x] **`zpkg mkindex [dir]`** — binpkg ディレクトリから `index.json` を生成
  (schema 1: name/version/revision/usehash/arch/sha256/size/filename/deps)。
  PackBinpkg が `.meta.json` サイドカーを書くようになったため、**レシピツリーなしで**索引を作れる
- [x] **リポジトリからのインストール** — `ZPKG_BINREPO`(env)または
  `/etc/zpkg/binrepo.conf` の `BINREPO=`。ローカル binpkg キャッシュがミスした後に
  リポジトリを試す。一致条件: name/arch/version+revision/**実効 USE ハッシュ**、
  tarball は索引の sha256 と照合。違えば黙ってソースビルドにフォールバック
- [x] **配布は範囲外** — 静的ファイルサーバで十分(ユーザー方針: 開発力の現状では
  配布はやらず、対応だけしておく。コミュニティができた時点で index.json の署名などへ拡張)
- [x] ユニットテスト: 索引生成 + リポジトリ復元 + ハッシュ不一致フォールバック +
  未設定/NO_BINPKG での無効化。実機検証: pack → mkindex → 別ルートで
  `installed from binpkg`(ソースビルドなし)→ フラグを変えるとソースビルドへフォールバック
- [ ] 次: slots 共存、実機ブート検証、GUI 調査、chrony の drift 運用観察

## M18: chrony(2026-11-17 完走)

- [x] **`core/chrony 4.9` レシピ** — pool 同期 + `rtcsync`(RTC をカーネルに同期)+
  `makestep`(大きい偏りは段階補正せず飛ばす)。chrony アカウント(uid/gid 45)は
  initscripts、drift ディレクトリの chown は `post_install` フック
- [x] **initscripts r2** — chrony アカウント + `chronyd` サービス(supervise-daemon、
  `after dhcpcd`)+ default runlevel
- [x] base.list 81 パッケージ(core 68 + main 14)
- [x] 実走行検証(2026-11-17): ゲスト起動で `Starting chronyd [ ok ]`、
  **`chronyc sources` が `^* ntp-jp.vulp.ca`(同期済みマーク、Stratum 3)** —
  QEMU slirp 経由で実際に NTP 同期している。VM の時計ずれ問題の解消も期待

## M17: meson レシピ化 + `upgrade --newuse`(2026-11-17 完走)

- [x] **`core/meson` レシピ** — pip 無しのスタンドアロン導入: `mesonbuild/` を
  インタプリタの site-packages へ、`meson.py` を `/usr/bin/meson` へ、man ページも同梱
- [x] **openrc r1** — ビルド時にキャッシュから meson tarball を展開する前方式を廃止し、
  システムの `meson setup` + `ninja` に移行(`makedepends: meson ninja`)。
  `zpkg upgrade openrc` で再ビルド → `BOOT CHECK PASSED`(meson ビルド版 openrc で正常起動)
- [x] **`zpkg upgrade --newuse`** — 実効 USE フラグ(package.use 含む)がインストール時の
  `meta.useflags` と異なるパッケージを再ビルド。実機検証: フラグ変更で `rebuilding`
  → 成果物のマーカーが変化、`--newuse` 無しは up to date のまま
- [x] base.list 80 パッケージ(core 67 + main 14、desktop 0)
- 備考: build VM に `/dev/kvm` が無い(ネステッド仮想化なし)→ KVM 検証は実機持ち込み課題
- [ ] 次: chrony 等のユーザー整備(NTP — VM の時計ずれ対策)、slots 共存、binpkg リポジトリ配布

## M16: man ページ環境(2026-11-17 完走)

- [x] **man チェーン 5 レシピ** — core/: `groff 1.25.0`(troff フォーマッタ)`gdbm 1.26`(man-db のキャッシュ DB)`libpipeline 1.5.8` `man-db 2.13.2`(`--enable-cache-owner=bin`、`--with-groff`)/ `man-pages 6.20-r1`(セクション 2/3 など)
- [x] **bin アカウントを initscripts に追加**(uid/gid 1、man-db のキャッシュ所有者)+ **revision r1 へ更新**
- [x] **`zpkg upgrade initscripts` をドッグフーディング** — revision による rolling 更新が実機で初めて動作(r0→r1 再ビルド・再インストール、passwd/group のトランザクション置換)
- [x] **man-pages の crypt(3) 競合** — libxcrypt が crypt.3 を所有 → LFS と同じく `rm man3/crypt*`。古い binpkg(crypt.3 含む)が再利用されたため **revision 1 に bump**して binpkg キーを無効化 — 「レシピ内容変更 → revision を上げる」運用の実証
- [x] base.list 79 パッケージ。実走行検証: chroot + ゲスト起動で `man ls` / `man 2 open` / `man 3 printf` が整形表示
- [ ] 次: meson レシピ化(pip が無いことが障壁)、USE 変更時の自動再ビルド、slots 共存、binpkg リポジトリ配布

## M15: linux-headers レシピ化(2026-11-17 完走)

- [x] **`core/linux-headers` レシピ** — linux と同じ tarball から `make headers` + `headers_install`。stage0 が `$ZIGNOS_ROOT/usr` へ直コピーしていた kernel headers を同版数(7.1.8)で採用(adopt)
- [x] **glibc の depends に `linux-headers` を追加** — `zpkg depends glibc` は linux-headers を先に返す(新規 bootstrap の順序が依存解決で決まる)
- [x] 実走行検証(2026-11-17): 1086 ファイルを採用、`zpkg owner /usr/include/linux/version.h` → linux-headers、`zpkg list` 74、イメージ再生成 + `BOOT CHECK PASSED`
- **これで /usr 配下の全ファイルが zpkg 管理。LFS への依存は cross toolchain の「構築手順」(stage0/1 のスクリプト)だけになった**
- [ ] 残: `meson` レシピ化(pip が無いことが障壁)、man-db/man-pages、slots 共存、binpkg 配布

## M14: レシピ拡充 + stage2 の base.list 化(2026-11-17 完走)

- [x] **レシピ 18 個追加** — core/: `m4 1.4.21` `texinfo 7.3` `diffutils 3.12` `patch 2.8` `findutils 4.11.0` `gawk 5.4.1`(mpfr+readline) `gettext 1.0` `perl 5.44.0` `mpdecimal 4.0.1` `libffi 3.5.2` `python3 3.14.10` `ninja 1.13.2` `libevent 2.1.12` / main/: `wget 1.25.0` `tmux 3.5a` `htop 3.4.0` `rsync 3.5.2` `which 2.25`
- [x] **stage1 の場当たりインストールを採用(adopt)** — perl/python3/gettext/texinfo/mpdecimal/ninja は stage1 が zpkg 外に直接入れていた。同版数のレシピで `zpkg owner` が全部答える状態になり、アップデート可能に
- [x] **stage2 を base.list 化** — フェーズ1 = bootstrap core(zpkg 自家ホストまで、ハードコードのまま)+ フェーズ2 = `/sources/base.list` 全量適用(scaffold が base.list を /sources へ配布)。skip-installed で冪等
- [x] **OpenSSL 4 対応パッチ** — `python3`(`TLSv1_method` 等の fixed-version メソッドが OpenSSL 4 で削除、`OPENSSL_NO_*_METHOD` マクロも消えた → OPENSSL_VERSION_NUMBER ガード)と `wget`(`SSLv3_client_method` 同様)。両レシピとも `makedepends: patch` で自家パッチを当てる(patch パッケージのドッグフーディング)
- [x] その他の実走行修正: depends は**1行1パッケージ**(zpkg は行単位で読む)、`rsync 3.5` は optional ライブラリ欠落で abort するので `--disable-xxhash --disable-lz4 --disable-idn`
- [x] 実走行検証(2026-11-17):
  - `bootstrap.sh stage2` 完走: 18 パッケージをビルド・インストール(`zpkg list` 55 → **73**)
  - `zpkg owner /usr/bin/perl /usr/bin/python3 /usr/bin/ninja /usr/bin/msgfmt /usr/bin/makeinfo /usr/bin/find /usr/bin/awk /usr/bin/wget /usr/bin/tmux /usr/bin/rsync` 全部答える
  - `python3 -c "import ssl, ctypes, xml..."` → OpenSSL 4.0.1 で動作、イメージ起動でも tmux/wget/rsync 動作
  - `build-system.sh /mnt` → 全 73 skipping(base.list と完全一致)
- [ ] 残: `linux-headers` レシピ化(kernel headers がまだ stage0 直設置)、meson のレシピ化(openrc はキャッシュから meson tarball を直接展開)、man-db/man-pages

## M13: base.list 一本化 + ローリングリリース方針(2026-11-17)

- [x] **`zignos-build/base.list`** — ベースシステムの唯一の定義(55 パッケージ、カテゴリコメント付き)。sudo は意図的に除外(main/ のみ)
- [x] **`zignos-build/build-system.sh <root>`** — base.list をルートへ適用。レシピはルート内 `/sources/zignos-recipes` 優先 → 同梱 `/usr/share/zignos/recipes`。`-p` 対応、実行中システム(`build-system.sh /`)は chroot なしで直接 zpkg
- [x] **実機検証** — bootstrap ツリー(`/mnt`)に pretend + apply を実行: **全 55 パッケージが skipping** = ツリーが base.list と完全一致
- [x] **ローリングリリース方針を明文化** — README と design-bootstrap.md:
  - レシピツリーの HEAD が常に現在のリリース(固定版なし)
  - 更新経路: システムは `zpkg upgrade`、ビルドホスト/seed は `build-system.sh`(冪等)
  - スナップショット = レシピツリーの git タグ、seed tarball はそのバイナリ配布
- [ ] 次: stage2 の最終システム構築を base.list 経由に寄せる / `linux-headers` レシピ化(kernel headers がまだ stage0 直設置)/ seed の配布先

## M12: zpkg トランザクション(2026-11-17 完走)

- [x] **ジャーナル付き install/remove** — `$ZPKG_DB/.txn`(journal.json + backup/)。置き換え対象は backup へ移動してから配置
- [x] **Apply 失敗時のその場ロールバック** — backup から復元・作成ファイル削除。アップグレード失敗時は旧レコードを保持(`hadrecord`)
- [x] **クラッシュ復旧** — 次の zpkg 操作の冒頭 or `zpkg recover`。中断 install はロールバック、中断 remove は完了。破損ジャーナルは `.txn.corrupt` に退避
- [x] **fsync** — DB の version/meta.json/manifest を tmp+rename + fsync(ファイル+ディレクトリ)
- [x] ユニットテスト: commit / rollback / upgrade 失敗で旧レコード保持 / remove クラッシュ完了 / 未遂トランザクション無し
- [x] 実機検証(2026-11-17):
  - `zpkg recover` → `no interrupted transaction`
  - install + post_install フック正常
  - remove の途中クラッシュを再現(手で marker を消して journal を設置)→ `zpkg recover` が `completed the interrupted removal of hookpkg 1.0`、レコードと `.txn` が消滅、再 `recover` は無し
  - イメージ起動で `zpkg recover` が動作
- [ ] 次: slots 共存、並列ビルド --jobs、USE 変更時の自動再ビルド、binpkg リポジトリ index + 署名

## M11: パッケージ単位 USE + フック(2026-11-17 完走)

- [x] **package.use** — `/etc/zpkg/package.use`(`<pkg> flag -flag ...`)。実効フラグ = グローバル + パッケージトークン。binpkg のオプションハッシュもパッケージごとの実効値から計算
- [x] **IUSE 検証** — レシピの `iuse` に無いフラグを `flag?pkg` で使うとエラー(タイポ検出)
- [x] **CLI** — `zpkg use --package <pkg> [flag|-flag]...`(表示・編集)
- [x] **レシピフック** — `post_install` / `post_remove` を実行。`ZPKG_ROOT=/` は直接、bash のあるルートは chroot、空ルートはホスト実行 + `ZPKG_ROOT` 環境
- [x] **ldconfig トリガー** — install/remove 後に `<root>/usr/sbin/ldconfig` をベストエフォート実行
- [x] 実機検証(2026-11-17):
  - `use --package usetest demo` → `usetest: demo`、グローバルは空のまま
  - その状態で `depends usetest` → `usetest-dep usetest-make usetest`、`-demo` で依存が消える
  - `iuse` に無い `bogus?` → `conditional dependency uses flag "bogus", which is not in iuse`
  - `post_install` が `post_install usetest 1.0 root=... use=demo` を記録、`post_remove` も実行
  - イメージ起動で `zpkg use` / `use --package vim` が動作
- [ ] 次: トランザクション(ジャーナル/ロールバック)、slots 共存、並列ビルド、USE 変更時の自動再ビルド

## M10: zpkg の USE フラグ(2026-11-17 完走)

- [x] **options パッケージ** — `$ZPKG_ROOT/etc/zpkg/use.conf` + `make.conf`、`ZPKG_USE`/`ZPKG_CFLAGS`/`ZPKG_MAKEOPTS` の上書き(空文字でも明示すれば上書き)、`flag?pkg` の展開、オプションハッシュ
- [x] **build** — レシピへ `ZPKG_USE` / `ZPKG_CFLAGS` / `ZPKG_MAKEOPTS` を渡し、binpkg キャッシュ名にオプションハッシュを付与
- [x] **CLI** — `zpkg use [flag|-flag]...`、依存解決での条件付き依存展開、`meta.json` の `useflags` と `zpkg info` 表示
- [x] 実機検証(2026-11-17):
  - `zpkg use` 空 → `zpkg use demo` → `demo`、`zpkg use -demo` で解除
  - `depends usetest`: USE 無し → `usetest` のみ / `ZPKG_USE=demo` → `usetest-dep usetest-make usetest`
  - binpkg 名: `usetest-1.0.pkg.tar.gz`(オプション無し)/ `usetest-1.0-c906b4fc.pkg.tar.gz`(USE=demo)
  - ビルド成果物のマーカーに `demo`、インストール後の `zpkg info usetest` に `useflags: demo`
  - イメージ起動で `zpkg use` が動作
- [ ] 次: パッケージ単位の USE(`package.use`)、`IUSE` による既定値/無効フラグ検証、hooks/triggers、slots 共存

## M9: zpkg v0.9(DB schema 2・world/upgrade)(2026-11-16 完走)

- [x] **pkgdb schema 2** — `meta.json`(slot/repo/arch/installed/useflags/depends/builddepends)、tmp+rename の原子的書き込み。**v1 レコードはそのまま読める**(次の install で meta 付与)
- [x] **レシピの任意メタデータ** — `revision` / `slot` / `provides` / `conflicts` / `makedepends`。無いレシピは従来どおり(revision 0, slot "0")
- [x] **バージョン比較** `internal/version` — pkgver のセグメント比較 + `-rN`(`1.0_rc1 < 1.0 < 1.0_p1`、`1.0 == 1.0.0`)
- [x] **world** — `$ZPKG_DB/world` に明示インストールを記録。`install` は指定ターゲットのみ追加(依存は追加しない)、`--asdeps` で抑止、`remove` で除去
- [x] **新コマンド** — `upgrade [-p] [pkg...]` / `info` / `owner` / `world`、`install/build -p`(pretend)
- [x] binpkg キャッシュ名に `-rN` を追加
- [x] 実機検証(2026-11-16):
  - `zpkg info vim`(v1 レコード)→ installed 9.2.1355 / available 9.2.1355 (slot 0, repo main) / depends ncurses
  - `zpkg owner /usr/bin/vim /usr/sbin/ip /etc/passwd` → vim / iproute2 / initscripts
  - `zpkg install -f doas` → meta 付きで記録、`zpkg info doas` に slot/repo/installed、`zpkg world` に doas
  - `zpkg upgrade -p` → up to date、偽レシピ(99.0)で `doas: 6.8.2 -> 99.0 / would install`
  - イメージ起動で `zpkg info` が動作
- [ ] 次: USE フラグ + 条件付き依存 + binpkg キーへの USE ハッシュ、hooks/triggers、slots 共存(設計は `docs/design-pkg.md`)

## M8: 常用ツールの拡充 + seed 方式(LFS 依存の解消)(2026-11-16)

- [x] **main にツールを追加**: `libmnl 1.0.5` / `iproute2 6.19.0`(ip/ss/tc)/ `less 710` / `nano 9.3` / `vim 9.2.1355`(コンソール版、vi リンク付き)/ `curl 8.23.0` / `git 2.56.1`
- [x] 依存関係: iproute2→libmnl、less/nano/vim→ncurses、curl→openssl+zlib、git→curl+zlib。git の https は curl 経由(OpenSSL)
- [x] **seed 方式の導入(LFS 依存からの脱却・第一歩)**: `make-seed.sh`(現システム→tar.gz)と `zignos-enter.sh`(展開先に mount+chroot)。**cross bootstrap は seed を作るためのメンテナ専用経路**と位置づけ、利用者・開発者は seed から入って zpkg で拡張する。設計は `docs/design-bootstrap.md`
- [x] 実走行検証(2026-11-16):
  - chroot: 全ツールをビルド・インストール、`ip -V` / `less` / `nano` / `vim` / `curl` / `git --version`、`curl -sI https://example.com`(200)、`git ls-remote https://github.com/git/git` を確認
  - イメージ起動(コピー): `iproute2-6.19.0` / `less 710` / `VIM 9.2` / `curl 8.23.0 (OpenSSL 4.0.1, zlib 1.3.2)` / `git 2.56.1`
  - seed: `make-seed.sh` → `/var/tmp` に展開 → `zignos-enter.sh` で **zpkg 55 パッケージ**・`git`・`ip`・`vim` を確認、終了後に vfs マウント残存ゼロ
  - 注意: build VM の `/tmp` は tmpfs(7.9GB)。イメージ/seed は `/var/tmp` を使う(満杯になると展開が壊れる)
- [ ] `base.list` の一本化 / seed からの world rebuild / cross bootstrap の完全独立(`docs/design-bootstrap.md` の残作業)

## M7: 特権昇格(doas デフォルト + sudo は main)(2026-11-16 完走)

- [x] **doas 6.8.2(core、デフォルト)** — OpenDoas。`--without-pam`(shadow 認証)+ `--with-timestamp`(persist は `/run/doas` を使用)。4755 root:root、`/etc/doas.conf` は `permit persist :wheel`
- [x] **sudo 1.9.17p2(main、リポジトリのみ)** — configure 既定の shadow 認証。`--disable-log-client --disable-log-server` で **OpenSSL を使わない**: 1.9.17p2 の `hostcheck.c` は `ASN1_STRING` の内部構造に触れており OpenSSL 4.0 でコンパイルできない。ログ/TLS は使わないので sudo 内蔵 SHA-2 で十分。wheel 用 sudoers を同梱
- [x] **zpkg の setuid 保持** — `open(2)` は setuid/setgid を無視するため install で明示的に chmod、binpkg は `tar.FileInfoHeader` でモードを保存。これが無いと doas/sudo がただの実行ファイルになる
- [x] **レシピツリーの同梱** — イメージの `/usr/share/zignos/recipes/{core,main,desktop}` にレシピを収録し、`ZPKG_REPOS` 未設定時は zpkg が自動で検索(gentoo の `/var/db/repos` 相当)。ゲストで `zpkg search sudo` → `main sudo 1.9.17p2`、`zpkg install sudo` がレシピ同梱だけで解決することを確認
- [x] 実走行検証(2026-11-16): doas はコンソールで zuser(wheel)→`doas id`→`uid=0(root)`、sudo は chroot 内で `sudo -S id`→`uid=0(root)`(その後 sudo はイメージから除去)。清浄イメージはコピーを起動して doas 4755・テストユーザー不在を確認。ゲスト内 sudo のフルビルドは TCG で時間切れ(ビルド自体は chroot で実証済み)
- [ ] ベースシステムのパッケージ一覧が `stage2.sh` + 手動インストールに分散している → `base.list` に一本化する(再現性の課題)

## M6: ユーザー管理と SSH 硬化(完了条件 — 2026-11-16 完走)

- [x] **zignos-install が一般ユーザーを作成** — 対話時はユーザー名(既定 `zignos`)とパスワード(2回入力)を尋ねる。`--yes` は `ZIGNOS_USER` / `ZIGNOS_PASSWORD`(既定 `zignos`/`zignos`)。`useradd -m -G wheel -s /bin/bash` + `chpasswd`、wheel グループは initscripts が提供
- [x] **SSH 公開鍵の配布** — 実行中 root の `/root/.ssh/authorized_keys` があれば新ユーザーへコピー(対話時は鍵を貼り付けも可)。`~/.ssh` 700 / `authorized_keys` 600、所有者は新ユーザー
- [x] **root の SSH ログインを無効化** — sshd を `-o PermitRootLogin=no` で起動。コンソールの root は復旧用に維持
- [x] **root fs の起動時 fsck をスキップ** — initramfs 無しでは ro マウント済みの `/` を fsck できない(`/dev/vda is in use`)。イメージとインストーラの fstab を pass 0 に統一し、fsck はレスキュー環境から手動で行う
- [x] 実走行検証(2026-11-16): イメージから 8G 空ディスクへ `zignos-install --yes /dev/vdb` → `INSTALL_RC=0` → そのディスクを単体起動 → `ssh zignos@127.0.0.1` が **USER_SSH_OK**(uid=1000, wheel)、`ssh root@...` は **Permission denied**

## M5: ネットワークと SSH(完了条件 — 2026-11-16 完走)

- [x] **dhcpcd 10.5.2 レシピ + 独自 OpenRC サービス `dhcpcd`** — net-scripts を入れていないため stock の `network` サービス(modules=dhcpcd)は使えない。`supervise-daemon` + `command_args_foreground="-q -B"`、`provide net` で netmount 等の依存を満たす
- [x] **openssl 4.0.1 / openssh 10.6p2 レシピ**(openssh は openssl 依存)
- [x] **sshd サービス** — 初回起動時に ed25519 ホスト鍵を生成、`/run/sshd` を checkpath で作成。現段階は `PermitRootLogin=yes`(ユーザー管理を入れるまで)
- [x] **ベースアカウントの所有権を initscripts に集約** — `/etc/passwd`(root/sshd/nobody)と `/etc/group`(tty/sshd/utmp/nogroup 等)は initscripts レシピが提供し、openssh は触らない
- [x] **カーネル: `SECCOMP` + `SECCOMP_FILTER`** — 無いと OpenSSH 10.6 の privsep サンドボックスが `prctl(PR_SET_SECCOMP)` で EINVAL になり、sshd は「起動 [ ok ]」のまま接続直後に落ちる(クライアントには `Connection closed` としか見えない)
- [x] **zpkg: `build -f` / `install -f`** — 同一バージョンでも明示ターゲットを強制再ビルド・再インストール(依存はスキップ)
- [x] 実走行検証(2026-11-16): QEMU user-mode NIC + ポート転送でホストから `ssh -p 2222 root@127.0.0.1` → **`RESULT=SSH_OK`**、dhcpcd が `/etc/resolv.conf` に 10.0.2.3 を書き込み(eth0 は 10.0.2.15)
- [x] イメージ再生成 + `qemu-test.sh check`(ログイン込み)合格

### M5 実走行で修正したもの(2026-11-16)

- レシピ更新 → 再インストールの順序を守る。古いレシピで先に再インストールすると古いファイル所有権が再登録され、新しいパッケージが `already owned by ...` で入らない(openssh の passwd 問題)
- **root で `git pull` すると dubious ownership で失敗**し、`set -e` の無いスクリプトが古いレシピのままビルドを続ける → pull はリポジトリ所有者で実行し、ビルドスクリプトは `set -e` にする
- `KCONFIG_ALLCONFIG` は行順評価。依存先(`PROC_FS` 等)より後ろにシンボルを置き、レシピの `build` がマージ後の `.config` を grep して必須シンボルの消失を検出する
- TCG で稀に `Kernel panic - not syncing: IO-APIC + timer doesn't work!` が出る(同一イメージの再起動では再現せず)。起動テストは再試行前提で運用する
- make-image の `${stage:?}`(小文字)タイポで usr-merge 分岐が落ちる / EXIT トラップが終了コードを潰す → 両方修正

## M4a: OpenRC 導入(完了条件 — 2026-11-15 完走)

- [x] `openrc 0.64.1` レシピ(meson ビルド、-Dpam=false。0.64 は libcap 必須 → `libcap` レシピ追加)
- [x] `initscripts` レシピ: mdev/console サービス、`/sbin/init → openrc-init`、runlevel リンク(標準リンクは openrc パッケージ側が提供)
- [x] `util-linux 2.42.2`(systemd 無し構成)+ `e2fsprogs 1.47.4` レシピ
- [x] zpkg: ソース URL の `#ファイル名` fragment でキャッシュ名指定(GitHub タグ tarball 対応)
- [x] QEMU 起動 — **`BOOT CHECK PASSED`**: `OpenRC 0.64.1 is starting up` → sysinit(mdev)→ boot(root/hostname)→ default(console)→ agetty ログイン
- [x] M3 の inittab/respawn 方式からの移行完了

### M4a 実走行で修正したもの

- openrc 0.64 は meson ビルドに移行していた(make スクリプトを修正)、libcap 必須(レシピ追加)、pam boolean 既定 true(`-Dpam=false`)
- openrc パッケージが標準 runlevel リンクを同梱するようになった → initscripts は独自サービスだけに縮小
- GitHub タグ tarball の basename 問題 → zpkg に URL fragment 機能
- キャッシュミス時に chroot 内 https fetch が CA 無しで失敗する → ca-certificates レシピを M4b へ追加予定

## その後: zpkg v1 方向

同一 Go コードベースで段階拡張。USE フラグ・world・upgrade・トランザクションは
v0.9 として実装済み(M9–M12):

- slots(同名複数バージョン共存)— M20 で実装済み。複数バージョンを同時に解く機能は未対応
- SAT solver — 現在は決定的バックトラック(M36)。複数バージョン・スロットを含む完全解は将来課題
- 署名付きリポジトリの公開・鍵配布(仕組みは M37 で実装済み)
- world rebuild — `upgrade --newuse` として M17 で実装済み
- 最小依存ビルドルート — M38 はファイルシステム/プロセス/ネットワーク隔離まで。
  makedepends だけが見える overlay/manifest ベースの root は将来課題
- resource limit / hook の隔離 — CPU/メモリ/ディスク制限と
  `post_install` / `post_remove` のサンドボックス化
