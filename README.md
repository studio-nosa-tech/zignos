# ZIGNOS

> Beyond the Limits.

独自系 Linux ディストリビューション。ゼロからビルドし、ソースベースのパッケージ管理(zpkg)を持つ**ローリングリリース**の実用ディストリを目指します。

## 現在できること(2026-11-20 時点)

- **最小ベースシステム** — glibc 2.44 / gcc 16.2.0 / linux 7.1.8-r6 / OpenRC 0.64.1 / zpkg 0.2.0
  - Gentoo の `@system` 相当。ツールチェーン・起動・ログイン・パッケージ管理だけを入れ、
    エディタ / SSH / ネットワーククライアント / WiFi / ドキュメントは `zpkg install` で後から
  - `base.list` のトップレベルは 37 個。依存と makedepends は zpkg が自動で解決する
- **起動から運用まで**: GRUB(BIOS/UEFI)→ OpenRC → シリアル/VGA ログイン(shadow / PAM)
  - `zignos-install` で実ディスクへ自己インストール(BIOS/UEFI 実走行合格済み)
  - サービスは opt-in: `zpkg install openssh && rc-update add sshd default` のように自分で有効化
  - 特権昇格: ベースは `su` のみ。`doas` / `sudo` は main/ から好みで
- **デスクトップ(KDE Plasma 6 / Wayland)** — `desktop/` から任意導入。チャンネルで系列が分かれる
  - Stable は Qt 6.8.5 LTS / KF6 6.18 / Plasma 6.4.5 / Gear 25.04.3、
    Testing は Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 / Gear 26.08.3、
    Unstable は Linux 7.4-rc3 と Gear 26.11.80 beta
  - `plasma-meta`(KWin / plasmashell / systemsettings / plasma-nm / plasma-pa /
    powerdevil / 壁紙 / kirigami-addons / polkit エージェント / **UDisks2**)と
    `kde-applications`(Konsole / Dolphin / KCalc / Filelight / **Kate / Ark /
    Gwenview / Okular / KWalletManager**)
  - PipeWire + WirePlumber の音声、NetworkManager の polkit 認証、UPower による
    電源管理、UDisks2 によるリムーバブルメディア、Xwayland(GLX 1.4)を含む。
    ログインは SDDM(全チャンネル)または Plasma Login Manager
    (testing / unstable)。どちらか一方だけを有効にする
  - 導入例: `zpkg install plasma-meta kde-applications` →
    `rc-update add networkmanager default` / `rc-update add upower default` →
    `rc-update add sddm default`(PLM なら `rc-update add plasmalogin default`)
- **zpkg**: ソースベース PM。依存解決(バージョン制約・provides/conflicts・逆依存・USE 制約のバックトラック)・sha256 検証・binpkg キャッシュ・`world`/`upgrade`・USE フラグ(条件付き依存)・レシピフック(post_install 等 + ldconfig 自動更新)・**トランザクション**(失敗時ロールバック、クラッシュ復旧は `zpkg recover`)・**レシピ同期**(`zpkg sync`、stage3/tarball/URL から原子的に更新)・**Ed25519 署名**(index/レシピ manifest)・**bubblewrap ビルド隔離**(ro root / namespace / capability / network)・**再現可能ビルド**(SOURCE_DATE_EPOCH / ビルドログ / provenance / SPDX 2.3 SBOM / `--repro-check`)・**リリースチャンネル**(stable/testing/unstable)・**安全な upgrade**(差分表示 / 新規依存の先行導入 / 全ビルド後インストール / 整合性チェック / `--prune`)・**リリースマニフェスト**(ビルドごとの `release.json`)
- **リリース情報は機械可読な `release.json` に一元化**。stage3 の SHA-256・パッケージ一覧・バージョン・起動検証をビルドごとに生成し、サイトと配布物が同じデータを参照する
- **レシピツリーの HEAD が常に現在のリリース**。`zpkg sync` + `zpkg upgrade`(システム)と `build-system.sh`(base.list 全量・冪等)で追従する

## すぐ試す(QEMU)

```bash
# ビルド済みイメージを起動(シリアルコンソール)
qemu-system-x86_64 -machine accel=tcg -m 1G \
  -drive file=zignos-rootfs.img,format=raw,if=virtio \
  -netdev user,id=net0,hostfwd=tcp:127.0.0.1:2222-:22 \
  -device virtio-net-pci,netdev=net0 -nographic

# コンソールログイン: root / zignos
# SSH: zpkg install openssh && rc-update add sshd default (ベースには含まない)
```

起動後のパッケージ操作:

```bash
zpkg search vim        # レシピツリー(/usr/share/zignos/recipes 同梱)から検索
zpkg info linux        # 導入済みメタデータとレシピの版
zpkg install <pkg>     # ビルドしてインストール(トランザクション)
zpkg sync --from zignos-stage3-<new>.tar.xz  # レシピツリーを更新
zpkg upgrade           # world をレシピの最新版へ
zpkg recover           # 中断されたトランザクションの修復
```

実ディスクへのインストールは起動後に `zignos-install /dev/vdX`。

## リポジトリ構成(studio-nosa-tech org 配下・すべて Private)

| リポジトリ | 内容 |
|---|---|
| [zignos](https://github.com/studio-nosa-tech/zignos) | プロジェクトトップ(このリポジトリ): ロードマップ・設計ドキュメント |
| [zpkg](https://github.com/studio-nosa-tech/zpkg) | パッケージマネージャ本体(Go、単一静的バイナリ) |
| [zignos-recipes](https://github.com/studio-nosa-tech/zignos-recipes) | レシピツリー(stable 389 / testing・unstable 399。core 77 / main 100–102 / desktop 212–220) |
| [zignos-build](https://github.com/studio-nosa-tech/zignos-build) | bootstrap・base.list・イメージ/seed 作成・QEMU テストのスクリプト群 |

## ドキュメント

- [roadmap.md](docs/roadmap.md) — マイルストーン M0–M47 の記録と次の課題
- [install.md](docs/install.md) — 実機インストールガイド(stage3 既定。ディスク準備・chroot・UEFI GRUB/efibootmgr・WiFi・カーネル設定)
- [stage3.md](docs/stage3.md) — stage3 tarball のリファレンス(中身・ビルド・配布・注意点)
- [releases/2026.11.20-alpha.md](docs/releases/2026.11.20-alpha.md) — 現行ローカルビルド(stage3 r15 / M45 / WiFi)
- [releases/2026.11.19-alpha.md](docs/releases/2026.11.19-alpha.md) — 公開済み alpha リリースノート
- [releases/2026.11.17-alpha.md](docs/releases/2026.11.17-alpha.md) — 初回 alpha リリースノート
- [release-manifest.md](docs/release-manifest.md) — リリースマニフェスト(release.json)の仕様
- [design-pkg.md](docs/design-pkg.md) — zpkg 設計(レシピ形式・DB schema 2・USE・フック・トランザクション・署名)
- [signing.md](docs/signing.md) — パッケージ署名と検証(Ed25519・trusted key・ロールバック)
- [sandbox.md](docs/sandbox.md) — ビルド環境の隔離(bubblewrap・ro root・network)
- [reproducibility.md](docs/reproducibility.md) — 再現可能なビルド(SOURCE_DATE_EPOCH・ログ・provenance・SBOM)
- [channels.md](docs/channels.md) — リリースチャンネル(stable/testing/unstable)と upgrade の安全性
- [desktop-kde.md](docs/desktop-kde.md) — KDE Plasma 6 (Wayland) デスクトップの設計・M43 基盤・M44 実装結果
- [design-system.md](docs/design-system.md) — システム設計(init・コンソール/SSH・特権昇格・カーネル方針)
- [design-bootstrap.md](docs/design-bootstrap.md) — bootstrap 設計(seed 方式・ローリングリリース・base.list)
- [env.md](docs/env.md) — 開発環境構築ガイド + ビルド VM の運用メモ

## コミュニティ

- [Discord](https://discord.gg/YSVZM5jH75) — 短い質問・雑談
- [フォーラム (GitHub Discussions)](https://github.com/studio-nosa-tech/zignos/discussions) — 検索できる Q&A・要望
- [Issue](https://github.com/studio-nosa-tech/zignos/issues) — 不具合報告

## ステータス(詳細は [roadmap.md](docs/roadmap.md))

- **M0–M4b**(2026-11-15/16): bootstrap 自動化・zpkg 自家ホスト・QEMU 起動・OpenRC・GRUB イメージ・installer 自己インストール — 完走
- **M5–M8**(2026-11-16): dhcpcd + SSH・doas デフォルト + sudo は main・installer のユーザー作成と SSH 硬化・常用ツール + seed 方式 — 完走
- **M9–M12**(2026-11-16/17): zpkg v0.9 → 進化(DB schema 2・world/upgrade・USE・package.use/IUSE・フック・トランザクション) — 完走
- **M13–M21**(2026-11-17): base.list 一本化 + ローリング方針明記・レシピ 39 個追加 + stage2 の base.list 化・linux-headers レシピ化(/usr 完全 zpkg 管理)・man ページ環境・meson + `upgrade --newuse`・chrony・binpkg リポジトリ対応・slots 共存 — 完走
- **M22**(2026-11-17): WiFi スタック(wpa_supplicant/iw/libnl)+ D-Bus system bus + HW 情報ツール(lshw/dmidecode/smartmontools)・initscripts r4 — 完走
- **M23**(2026-11-17): 実機インストールガイド(install.md)・SystemRescue 推奨・NVMe/PARTUUID・VGA サービス — 完走
- **M24**(2026-11-17): initramfs(busybox + root=UUID)・UEFI(GPT/ESP + BOOTX64.EFI)・汎用カーネル(x86_64_defconfig + モジュール + kmod) — 完走(BIOS/UEFI のイメージ起動・インストーラ e2e 合格)
- **M25**(2026-11-17): stage3 tarball(base − linux/grub = 86 pkg / 2.1 GiB)。chroot → `zpkg install linux grub` で完成させる Gentoo 流のベース — 完走(chroot + カーネル導入を実走行確認)。**[ZIGNOS-2026.11.17-alpha](https://github.com/studio-nosa-tech/zignos/releases/tag/ZIGNOS-2026.11.17-alpha) として公開**
- **M26**(2026-11-18): fastfetch 2.71.0 + CMake 4.5.0 を公式レポジトリへ。ネオンオービットロゴを ANSI アート化して同梱(`fastfetch` で ZIGNOS ブランディング)。`/etc/os-release` 追加(initscripts r10)。zpkg の install ジャーナルを追記ログ化し、cmake(4381 ファイル)のインストールが 13 分 → 49 秒 — 完走
- **M27**(2026-11-18): zpkg の出力を emerge 風に。インストール前に対象パッケージと USE フラグの一覧 + Total 件数を表示。`>>> Building` / `>>> Installing (i of n)` / `>>> Installed` / `>>> Skipping` / `>>> Removing`。端末では緑、ログではプレーン — 完走
- **M28**(2026-11-18): ベースを最小化(base.list 32 / 依存込み 54、stage3 47)し、サービスは opt-in に。`main/` に efibootmgr 18 + efivar 39 を追加し、UEFI インストーラは efibootmgr があれば NVRAM エントリを登録 — 完走
- **M29**(2026-11-18): grub に `bios` / `uefi` USE フラグ。選んだプラットフォームだけをビルドし、`uefi` は efibootmgr を条件付き依存で自動導入(未指定は両方)— 完走
- **M30**(2026-11-18): main/ に CLI ツール 26 個追加(iputils/ethtool/mtr/nmap/whois/iperf、automake/libtool/ccache/sqlite/fzf/lua、7zip/lz4/brotli/pigz/pv/nnn/entr、btop/wireguard-tools/age/restic/zsh/moreutils、xxhash)— 完走
- **M31**(2026-11-18): 実用システムツール 20 個追加。tzdata は base、残り 19 個は main(GnuPG 2.5.24 + libgcrypt 等 6 ライブラリ)、cronie、logrotate、nftables、cpio、lm-sensors、screen、gdb、sshfs(+glib/fuse3)。crond / nftables の OpenRC サービスを initscripts r12 に追加。base 33 / 依存込み 55、stage3 48 / 967 MiB — 完走
- **M32**(2026-11-18): mdev から **eudev 3.3.0** へ移行。udev サービスを sysinit に追加し、mdev はフォールバックとして残して無効化。eudev は kmod/blkid 連携、hwdb.bin 生成、ネットワーク名はカーネル名のまま(`net.ifnames=0` 相当)。initscripts r14。base 34 / 依存込み 57、stage3 51 / 974 MiB。BIOS イメージで **BOOT CHECK PASSED**、udev 起動とログインを確認 — 完走
- **M33**(2026-11-18): 起動サービス用の基本コマンドを base に追加。`inetutils 2.8`(hostname/ifconfig。ping は iputils と競合するため無効)と `procps 4.0.7`(sysctl/ps/top)。hostname/loopback/sysctl サービスが正常起動。base 36 / 依存込み 59、stage3 53 / 976 MiB。BIOS イメージで **BOOT CHECK PASSED** — 完走
- **M34**(2026-11-19): **NetworkManager 1.58.1** を main に追加。OpenRC/非 systemd 構成(session tracking・journald・systemd units・polkit・SELinux・audit・ModemManager・PPP・OVS・firewalld・concheck・CLAT を無効)、`nmcli` / `nmtui` と OpenRC サービスを同梱。依存の **libndp 1.9**、nmtui 用の **newt 0.52.25 / slang 2.3.3** も追加。chroot で dbus + NM を起動し `nmcli general/device status` を確認 — 検証済み
- **M35**(2026-11-19): **`zpkg sync`** を追加。stage3 tarball / レシピ tarball / ディレクトリ / URL からレシピツリーを取得し、`core` / `main` を検証してから原子的に置換(失敗時は旧ツリー維持)。`--from` / `--dest` / `-n`、`ZPKG_RECIPE_URL` / `/etc/zpkg/sync.conf` に対応。テスト・chroot 実走行済み — 検証済み
- **M36**(2026-11-19): **zpkg の依存解決を刷新**。バージョン制約(`>=foo-1.2` 等)・条件付き依存・USE 制約(`foo[ssl]` / `foo[-ssl]` / `foo[ssl?]`)をパースする `internal/depspec` と、provides / conflicts / インストール済み状態を考慮する決定的バックトラックの `internal/resolve` を追加。`virtual/foo` の provider 選択と world 記録、`zpkg depends -r` の逆依存、`remove` の逆依存ガード(`-f` で強制)、search の provides 対応。SAT solver は将来課題 — 検証済み
- **M37**(2026-11-19): **パッケージ署名と検証**。Ed25519 の detached signature で binrepo の `index.json`(schema 2: generation / expires / keyid / manifest_sha256)とレシピツリーの `recipes.manifest` を署名。`zpkg key generate/import/list/remove`、`sign` / `verify` / `sign-recipes`、`mkindex --key`、`sync` の署名検証を追加。信頼済み鍵は `/etc/zpkg/trusted.d`、ロールバック対策は `$ZPKG_DB/.security.json`、期限は既定 +90 日。`meta.json` に origin / 署名鍵 / generation を記録。署名なしは既定で拒否し、開発時のみ `--allow-unsigned`。公式鍵は未生成のため現行配布物は未署名 — 検証済み
- **M38**(2026-11-19): **ビルド環境の隔離**。bubblewrap 0.13.1 を base に追加し、`build` を ro root・work のみ rw・tmpfs マスク・PID/IPC/UTS namespace・capability 制限・環境 allowlist で実行。`SANDBOX=auto/require/off` と `--no-sandbox`、ネットワークは既定許可で `ZPKG_BUILD_NET=0` により `--unshare-net`、レシピの `build_network` で上書き。`zignos-enter.sh` は private mount namespace + root bind mount で stage3 chroot でも bwrap を動かす。build env の fingerprint を記録。`shadow` / `iputils` / `doas` / `eudev` / `openssl` / `linux` を実際にサンドボックス内でビルド — 検証済み
- **M39**(2026-11-19): **再現可能なビルド**。`SOURCE_DATE_EPOCH`(既定 2000-01-01)・KBUILD 変数・`PYTHONHASHSEED=0`・`umask 022` を build に渡し、binpkg の tar/gzip mtime を固定。work dir をパッケージ単位にし、`--clean` と `--repro-check`(2 回ビルドの manifest 比較)を追加。ビルドログを既定で `$ZPKG_CACHE/logs/` に保存。`provenance.json`(recipe digest / sources / toolchain / 全 build 環境 / artifact hash / log hash)と SPDX 2.3 SBOM(per-package + system)を生成し、`zpkg provenance` / `sbom` / `log` で参照できる。`core/zpkg` は `-trimpath`、initramfs は決定的に生成。zpkg r11 / stage3 r11(54 パッケージ / 977 MiB)— 検証済み
- **M40**(2026-11-19): **リリースチャンネルと安全な upgrade**。レシピツリーを `stable` / `testing` / `unstable` に再構成し、`make.conf` の `CHANNEL=` と `zpkg channel` で選択。`zpkg upgrade` は変更一覧・依存差分・孤立パッケージ・破壊的変更の警告を表示し、全パッケージのビルド成功後にインストール、完了後に整合性チェックを行う。ダウングレードは `--allow-downgrade` と確認、孤立は `--prune`。stage3/イメージは stable のみ同梱し、testing/unstable は `zpkg sync` で追加。zpkg 0.2.0 / stage3 r12(54 パッケージ / 977 MiB)— 検証済み
- **M41**(2026-11-19): **リリース情報の一元管理**。ビルドごとに `release.json` を生成し、stage3 の SHA-256・54 パッケージの一覧とバージョン・zpkg / kernel / GRUB・ベース closure・レシピ数・ビルド日・ソースコミット・起動検証・配布物を記録。`release.json` / `make-stage3.sh` の配布物自動生成・`qemu-test.sh` の起動結果記録・サイトの単一データ参照を追加。リリース名 2026.11.19-alpha / initscripts r15 — 検証済み
- **M42**(2026-11-19): **KDE Plasma 6 (Wayland) デスクトップ設計**。`desktop/plasma-meta`(Plasma 本体)と `desktop/kde-applications`(KDE アプリ)のメタ分離、stable は Linux 6.18 LTS + Plasma 6.6 LTS、testing は Linux 7.3 + Plasma 6.8 の最新安定版、unstable は Linux 7.4-rc + Plasma 6.9 dev/beta の挑戦的な構成にするチャンネル方針を策定。変更は Unstable → Testing → Stable の順に検証する。elogind + PAM + polkit、Wayland、Mesa、PipeWire、Plasma Login Manager の依存インベントリとフェーズ計画も記載。KWin 6 は logind API 依存で seatd 非対応、PAM がベースに無いこと、カーネル音声設定が無いこと、ビルド VM の容量不足を設計上の課題として記録 — 設計完了
- **M43**(2026-11-19): **デスクトップ基盤完了**。`linux-pam 1.7.3` / `elogind 257.16` / `polkit 128` / `duktape 2.7.0` / Jinja2、Wayland 1.25 / wayland-protocols 1.49 / libxkbcommon 1.13 / xkeyboard-config 2.45、libdrm / libevdev / mtdev / libinput / pixman、libpng / libjpeg-turbo / freetype / harfbuzz / fontconfig / DejaVu、libglvnd 1.7.0 + Mesa 26.2.7(virgl / softpipe、LLVM なし)、Qt 6.8.5(qtbase / qtshadertools / qtdeclarative)を `desktop/` に追加。`initscripts` r17 に elogind/polkit の OpenRC サービスと polkitd アカウントを追加。chroot で elogind の起動・`loginctl show-seat seat0`・polkitd の D-Bus 登録、EGL 1.5 + OpenGL ES 3.1(softpipe)、QML offscreen(`QML_OK 6.8.5`)を確認。`plasma-meta` / `kde-applications` のメタ骨格も追加。desktop 31 / 各チャンネル 193 レシピ
- **M44**(2026-11-20): **KF6 + KWin + Plasma 最小完了**。Qt 6.8.5 / KF6 6.18.0 / Plasma 6.4.5(KWin・plasma-workspace・plasma-desktop・systemsettings・kactivitymanagerd ほか)、Xwayland 24.1.9 / xkbcomp 1.4.7 / libXfont2 / libfontenc / libxshmfence、Mesa の DRI megadriver(`virtio_gpu` / `kms_swrast` / `swrast`)を追加。`linux-pam` を core へ移して shadow を PAM 対応にし、コンソールログインが elogind の seat0 セッションになることを確認。QEMU(virtio-vga / TCG / noapic)で `startplasma-wayland` → KWin(DRM)→ Xwayland → ksmserver → plasmashell を起動し、パネルとデスクトップをスクリーンショットで確認。desktop 169 / 各チャンネル 333 レシピ。kickoff(kirigami-addons)・音量(plasma-pa)・壁紙・UDisks2・PLM・PipeWire は M45
- **M44 後の WiFi 修正 + stage3 r13**(2026-11-20): 実機の Intel Wireless-AC 8260 で WiFi が認識されない問題を調査。カーネルは `CONFIG_IWLWIFI=m` / `CONFIG_IWLMVM=m` で、原因は stage3 に linux-firmware と wpa_supplicant が無いことだった。`main/networkmanager-wifi`(NetworkManager + wpa_supplicant + iw + linux-firmware)を追加し、`linux` r5 に WiFi ドライバの設定アサートを追加。**stage3 r13 / 2026.11.20-alpha(55 パッケージ / 976 MiB)** を生成し、PAM・zignos-fstab/root-rw・networkmanager-wifi レシピを含むことを展開検証済み
- **M45**(2026-11-20): **フル Plasma 完了**。PipeWire 1.6.7 / WirePlumber 0.5.19 / plasma-pa、NetworkManager の polkit 化 + plasma-nm、UPower 1.91.5 + powerdevil、kirigami-addons / 壁紙 / polkit-kde-agent、Konsole / Dolphin / KCalc / Filelight 25.04.3 を追加。カーネル r6 で HDA / USB / virtio-snd を有効化し、PipeWire は XDG autostart から pipewire + pipewire-pulse + WirePlumber を起動。libglvnd/Xwayland の GLX を有効化して GLX 1.4 を確認。plasma-workspace r2 で kcm_style フックを復帰。QEMU(virtio-vga / TCG / `-cpu max`)で壁紙・パネル・各アプリ・音量/ネットワーク/電源トレイを確認。PLM は Plasma 6.6 以降のため M46 へ。**stage3 r15 / 2026.11.20-alpha(55 パッケージ / 976 MiB)** を生成し、linux-pam r3 / initscripts r20 を反映。desktop 195 / 各チャンネル 359 レシピ
- **M46(進行中、2026-11-20)**: **UDisks2 と KDE アプリ拡張**。`libatasmart 0.19` / `libblockdev 3.2.2`(part/fs/loop/swap/mdraid/crypto/nvme)/ `udisks2 2.10.2` を追加し、cryptsetup 2.8.8 / LVM2 2.03.44 / libnvme 1.16.2 / json-c 0.19 / keyutils 1.6.3 / libbytesize 2.12 を整備。chroot で `org.freedesktop.UDisks2` の D-Bus 起動と `udisksctl status` を確認。`libarchive 3.8.11` + Ark、Kate、Gwenview(Exiv2 / LCMS2 / kImageAnnotator / kColorPicker)、Okular(Poppler 25.04.0)、KWalletManager を追加し、各 `--version` を確認。`kde-applications` は 9 アプリ、`plasma-meta` は UDisks2 を含む。**main 98 / desktop 205 / 各チャンネル 380(合計 1140)**。BIOS/MBR の検証イメージ `zignos-m46.img`(16 GiB sparse / 実使用 8.8 GiB)を QEMU で起動し、Plasma の壁紙・パネル、Kate / Ark / Gwenview / Okular / KWalletManager、`udisksctl status` を確認。さらに stage3 r15 から **ビルドツールを含まないクリーンな BIOS イメージ** `zignos-m46-clean.img`(10 GiB sparse / 実使用 6.5 GiB、291 パッケージ)を生成し、QEMU で壁紙・パネル・時計と Kate / Ark / Dolphin・UDisks2 を確認。日本語フォント(IPAex)を追加して日本語表示も確認。クリーン root で見つかった libltdl / xwayland / xkbcomp / DejaVu / KF6・Plasma の欠落依存をレシピに反映し、`shared-mime-info 2.4` を追加して Dolphin のファイル種別表示を確認(Spectacle・kio-extras、UEFI/ISO、Plasma 6.6/PLM は次の増分)
- **M47**(2026-11-21): **Stable / Testing / Unstable の系列分岐**。Stable は Linux 6.18.64 LTS / Qt 6.8.5 / KF6 6.18 / Plasma 6.4.5 / Gear 25.04.3 / Mesa 26.2.7、Testing は Linux 7.3.5 / Qt 6.11.3 / KF6 6.32 / Plasma 6.8.3 / Gear 26.08.3 / Mesa 26.3.1、Unstable は Linux 7.4-rc3 / Gear 26.11.80 beta(Qt 6.12・KF6 6.33・Plasma 6.9 は Plasma 6.9 と同時に移行)。Union / libkexiv2 / libssh / qtkeychain / kholidays / knighttime / vulkan-headers / vulkan-loader を追加し、Plasma 6.8 の SOVERSION 移行、6.4 の空 plasmoid ディレクトリ掃除、`video` / `render` / `shadow` グループ、`unix_chkpwd` の setgid と `/etc/shadow 0640 root:shadow` を修正。zpkg は binpkg のチャンネル照合を追加。Testing デスクトップは QEMU でパネル・壁紙・KRunner・Dolphin・Kate・UDisks2(vda / sr0)を確認し、未解決 soname 0。**stage3 r17 / 2026.11.21-alpha(57 パッケージ / 978 MiB、sha256 `ccc76332b62ae2fb075008ef03f58a66ad5f17d21bbdaff4c0904c61ff6d0192`)** を生成し、QEMU で起動・PAM ログイン・video グループを確認。レシピは stable 382 / testing・unstable 388
- **M48**(2026-11-21): **SDDM 全チャンネル + PLM(testing / unstable)**。SDDM 0.21.0-r6 を stable / testing / unstable の `plasma-meta` に追加し、stable は Qt 6.8.5、testing / unstable は Qt 6.11.3 のビルドルートで binpkg を生成。`plasma-login-manager` 6.8.3-r1 は systemd user unit の代わりに `dbus-run-session` + `kwin_wayland` + `plasma-login-greeter` の OpenRC wrapper で起動し、PAM・`plasmalogin` ユーザー・VT7 を用意する。共通の `org.freedesktop.DisplayManager.conf` は initscripts r25 へ移動。SDDM / PLM の helper が root の ambient groups をセッションへ渡し、greeter とユーザーに gid 0 が混入する問題をパッチで修正した。SDDM 0.21 の `MinimumVT` 廃止に合わせて VT の扱いを整理。QEMU では両 greeter の daemon・PAM セッション・KWin 起動まで確認したが、`kms_swrast` の Mesa softpipe が `sp_find_cached_tile` で KWin を落とすため、greeter の目視は実 GPU 待ち。**stage3 r18 / 2026.11.20-alpha(57 パッケージ / 978 MiB、sha256 `85f5329a28301f094c228057f1c4e556ed95ab36a3e2867bd6aab853f333d329`)** を生成し、QEMU で起動・PAM root ログイン・グループ・D-Bus ポリシーを確認した
- **M49**(2026-11-21): **レシピ同期の git 化**。zpkg 0.3.1 に `sync --git` を追加し、`.zpkg-git` の commit と `git ls-remote` のリモート HEAD を比較。変更がなければ取得せず、変わったときだけ shallow clone して原子的に置換する。initscripts r26 は `/etc/zpkg/sync.conf` に既定の GitHub リポジトリ(`studio-nosa-tech/zignos-recipes`)・`RECIPEGIT=1`・`RECIPEBRANCH=main` を同梱し、`/etc/passwd` / `/etc/group` を上書きしない安全なアカウントマージ(post_install)に変更した。base に git を追加し、git の builtin は symlink 化して 3 GiB の重複を回避。**stage3 r20 / 2026.11.20-alpha(67 パッケージ / 約 1.1 GiB、sha256 `9409ff1920365585d56692c32c2d8ebaab98ae662a7d580dd21d1315a6f8e937`)** を生成し、QEMU で git / zpkg 0.3.1 / sync.conf を確認した。`zignos-recipes` は public のため、既定 URL から未認証で取得できる
- **M50**(2026-11-21): **Spectacle / kio-extras**。stable は Spectacle 6.4.5 + OpenCV 4.14.0(core/imgproc のみ)、testing / unstable は Spectacle 6.8.3 + KQuickImageEditor 0.7.0.1(Highway 1.4.0)+ Tesseract 5.5.4 / Leptonica 1.87.0。OCR 用に tessdata_fast(eng / jpn / jpn_vert / osd)を `tessdata` として追加。Spectacle が要求する `KF6::PrisonScanner` のため、stable は Prison 6.18 + ZXing-cpp 1.4.0、testing / unstable は Prison 6.32 + ZXing-cpp 3.1.1 を `WITH_MULTIMEDIA=ON` でビルド。kio-extras は stable 25.04.3 / testing 26.08.3 / unstable 26.11.80 で、archive / fish / info / man / thumbnail / recentlyused / 検索などの worker を追加(Samba / MTP / AFC / NFS は未導入のため無効)。KPipeWire の録画依存として FFmpeg 8.0.1(共有ライブラリのみ)と libva 2.24.1(DRM/Wayland)を追加。`kde-applications` は 11 アプリ。**stable 389(core 77 + main 100 + desktop 212)/ testing・unstable 399(core 77 + main 102 + desktop 220)**
- **M51**(2026-11-21): **zpkg の自己更新と新規依存の自動導入**。`zpkg` 0.3.2 のレシピにソースアーカイブ `zignos-zpkg-0.3.2.tar.xz` を同梱し、bootstrap 専用の `/sources/zignos-zpkg` が無い通常システムでも `zpkg upgrade zpkg` がビルドできるようにした(0.3.1→0.3.2 を chroot で確認)。`zpkg upgrade` は新しく必要になった依存(`KindInstall`)を先にビルド・インストールしてから、アップグレード対象を全ビルド→インストールするように変更。新しい makedepends を必要とするビルドが依存未導入で失敗しない。initscripts r27 で既定の git モード `sync.conf` に必要な `git` を依存に追加し、自動導入を確認。0.2.0→0.3.0 の更新は既知の非対応経路として修正しない(ユーザー指示)
- **次**: 実 GPU での greeter / Spectacle の撮影・録画・OCR 目視・M47 の残り(Unstable 検証・Qt 6.12 / Plasma 6.9 移行・Mesa main)・配布用 ISO・UEFI 版・実機 GPU・WiFi の実機確認・ストレージ系(LUKS/LVM/XFS/Btrfs)・公式署名鍵の運用と binpkg リポジトリの公開・最小依存ビルドルート・完全な固定ビルドルート・resource limit・SAT solver・upgrade のセット全体ロールバック・チャンネル単位 sync
