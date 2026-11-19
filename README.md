# ZIGNOS

> Beyond the Limits.

独自系 Linux ディストリビューション。ゼロからビルドし、ソースベースのパッケージ管理(zpkg)を持つ**ローリングリリース**の実用ディストリを目指します。

## 現在できること(2026-11-19 時点)

- **64 パッケージ(依存込み)の最小ベースシステム** — glibc 2.44 / gcc 16.2.0 / linux 7.1.8-r4 / OpenRC 0.64.1 / zpkg 0.2.0
  - Gentoo の `@system` 相当。ツールチェーン・起動・ログイン・パッケージ管理だけを入れ、
    エディタ / SSH / ネットワーククライアント / WiFi / ドキュメントは `zpkg install` で後から
  - `base.list` のトップレベルは 37 個。依存と makedepends は zpkg が自動で解決する
- **起動から運用まで**: GRUB(BIOS/UEFI)→ OpenRC → シリアル/VGA ログイン(shadow)
  - `zignos-install` で実ディスクへ自己インストール(BIOS/UEFI 実走行合格済み)
  - サービスは opt-in: `zpkg install openssh && rc-update add sshd default` のように自分で有効化
  - 特権昇格: ベースは `su` のみ。`doas` / `sudo` は main/ から好みで
- **zpkg**: ソースベース PM。依存解決(バージョン制約・provides/conflicts・逆依存・USE 制約のバックトラック)・sha256 検証・binpkg キャッシュ・`world`/`upgrade`・USE フラグ(条件付き依存)・レシピフック(post_install 等 + ldconfig 自動更新)・**トランザクション**(失敗時ロールバック、クラッシュ復旧は `zpkg recover`)・**レシピ同期**(`zpkg sync`、stage3/tarball/URL から原子的に更新)・**Ed25519 署名**(index/レシピ manifest)・**bubblewrap ビルド隔離**(ro root / namespace / capability / network)・**再現可能ビルド**(SOURCE_DATE_EPOCH / ビルドログ / provenance / SPDX 2.3 SBOM / `--repro-check`)・**リリースチャンネル**(stable/testing/unstable)・**安全な upgrade**(差分表示 / 全ビルド後インストール / 整合性チェック / `--prune`)・**リリースマニフェスト**(ビルドごとの `release.json`)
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
| [zignos-recipes](https://github.com/studio-nosa-tech/zignos-recipes) | レシピツリー(`stable` / `testing` / `unstable` × `core/` 76・`main/` 86・`desktop/`) |
| [zignos-build](https://github.com/studio-nosa-tech/zignos-build) | bootstrap・base.list・イメージ/seed 作成・QEMU テストのスクリプト群 |

## ドキュメント

- [roadmap.md](docs/roadmap.md) — マイルストーン M0–M41 の記録と次の課題
- [install.md](docs/install.md) — 実機インストールガイド(stage3 既定。ディスク準備・chroot・UEFI GRUB/efibootmgr・WiFi・カーネル設定)
- [stage3.md](docs/stage3.md) — stage3 tarball のリファレンス(中身・ビルド・配布・注意点)
- [releases/2026.11.19-alpha.md](docs/releases/2026.11.19-alpha.md) — 現行 alpha リリースノート
- [releases/2026.11.17-alpha.md](docs/releases/2026.11.17-alpha.md) — 初回 alpha リリースノート
- [release-manifest.md](docs/release-manifest.md) — リリースマニフェスト(release.json)の仕様
- [design-pkg.md](docs/design-pkg.md) — zpkg 設計(レシピ形式・DB schema 2・USE・フック・トランザクション・署名)
- [signing.md](docs/signing.md) — パッケージ署名と検証(Ed25519・trusted key・ロールバック)
- [sandbox.md](docs/sandbox.md) — ビルド環境の隔離(bubblewrap・ro root・network)
- [reproducibility.md](docs/reproducibility.md) — 再現可能なビルド(SOURCE_DATE_EPOCH・ログ・provenance・SBOM)
- [channels.md](docs/channels.md) — リリースチャンネル(stable/testing/unstable)と upgrade の安全性
- [desktop-kde.md](docs/desktop-kde.md) — KDE Plasma 6 (Wayland) デスクトップの設計調査(PoC 計画)
- [design-system.md](docs/design-system.md) — システム設計(init・コンソール/SSH・特権昇格・カーネル方針)
- [design-bootstrap.md](docs/design-bootstrap.md) — bootstrap 設計(seed 方式・ローリングリリース・base.list)
- [env.md](docs/env.md) — 開発環境構築ガイド + ビルド VM の運用メモ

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
- **M43**(進行中): **デスクトップ基盤**。`linux-pam 1.7.3` / `elogind 257.16` / `polkit 128` / `duktape 2.7.0` / Jinja2 を `desktop/` に追加し、`initscripts` r17 に elogind/polkit の OpenRC サービスと polkitd アカウントを追加。VM の chroot で elogind 起動・`loginctl show-seat seat0`・polkitd の D-Bus 登録を確認。次は Wayland / Mesa / フォント / Qt6
- **次**: KDE Plasma 6 基盤の続き(Wayland/Mesa/Qt6)・リリースマニフェストの CI 連携・UEFI での eudev 起動確認・実機ブート検証(BIOS/UEFI)・WiFi の実機確認・ストレージ系(LUKS/LVM/XFS/Btrfs)・公式署名鍵の運用と binpkg リポジトリの公開・最小依存ビルドルート・完全な固定ビルドルート・resource limit・SAT solver・upgrade のセット全体ロールバック・チャンネル単位 sync
