# ZIGNOS インストールガイド(実機)

このドキュメントは、ZIGNOS を**実機**(ノート PC・デスクトップ・サーバ)へ
インストールする手順をまとめたものです。QEMU での起動確認は
[design-bootstrap.md](design-bootstrap.md) と `zignos-build/qemu-test.sh` を参照してください。

> **現状の対応範囲(2026-11-17)**
> ZIGNOS のカーネルは QEMU 向けの最小構成(virtio + serial)です。実機で起動するには
> **ハードウェア向けカーネルプロファイル**(ACPI/SATA/NVMe/USB/VT など)の追加が
> 必要で、これは次の作業です(「[実機ブートに必要なカーネル設定](#実機ブートに必要なカーネル設定)」)。
> 本文の手順はそのプロファイルができた時点でそのまま使えます。現時点で確実に動くのは
> QEMU(virtio)です。

## 推奨 Live ISO: SystemRescue

実機作業のためのレスキュー環境として **SystemRescue** を推奨します
(旧名 SystemRescueCD。Arch Linux ベース)。

- 公式: <https://www.system-rescue.org/>
- 2026-11-17 時点の最新: **SystemRescue 13.03**(2026-11-07 リリース、1368 MiB)
- BIOS/レガシーと UEFI の両方で起動可能。`dd`・`parted`・`growpart`・`resize2fs`・
  `chroot`・`nmcli`/`nmtui`・`gpg` など、このガイドで使うツールが一通り入っている
- カーネルが新しいため、NVMe・USB・WiFi の認識確認にも使える

推奨する理由:

1. ZIGNOS のイメージ書き込み(`dd`)とパーティション操作を同じ環境で完結できる
2. ZIGNOS が起動しないときのレスキュー(mount + chroot)にそのまま使える
3. ローカルコンソール(VGA)とシリアルの両方で操作できる

### 入手と検証

```sh
# ダウンロード(高速な CDN ミラー)
curl -LO https://fastly-cdn.system-rescue.org/releases/13.03/systemrescue-13.03-amd64.iso
curl -LO https://fastly-cdn.system-rescue.org/releases/13.03/systemrescue-13.03-amd64.iso.sha256

# チェックサム検証
sha256sum --check systemrescue-13.03-amd64.iso.sha256

# 署名検証(任意だが推奨)
#   公開鍵: https://www.system-rescue.org/security/signing-keys/gnupg-pubkey-fdupoux-20210704-v001.pem
gpg --import gnupg-pubkey-fdupoux-20210704-v001.pem
gpg --verify systemrescue-13.03-amd64.iso.asc systemrescue-13.03-amd64.iso
```

> SourceForge のミラーを使う場合は
> `https://sourceforge.net/projects/systemrescuecd/files/sysresccd-x86/13.03/systemrescue-13.03-amd64.iso/download`
> から取得できます。

### USB メモリへの書き込み

Linux / macOS:

```sh
lsblk                      # 書き込み先を必ず確認(例: /dev/sdb)
sudo umount /dev/sdb* 2>/dev/null
sudo dd if=systemrescue-13.03-amd64.iso of=/dev/sdb bs=4M status=progress conv=fsync
sync
```

Windows:

- **Rufus** を推奨。パーティション方式 **MBR**、ターゲット **BIOS または UEFI**、
  ファイルシステム FAT32、ISO モードで書き込む(BIOS/UEFI 両対応になる)
- または SystemRescue USB writer(AppImage)を使う

### SystemRescue の起動

1. USB を挿して電源投入 → ブートメニュー(F12/F11/Esc など)で USB を選択
2. **BIOS/レガシー(CSM)モードで起動**する。ZIGNOS の GRUB は現在
   `i386-pc`(BIOS)のみなので、UEFI モードでインストールすると起動できない
   (「[既知の制約](#既知の制約と今後の予定)」参照)
3. ファームウェア設定で **Secure Boot を無効**にする(ZIGNOS の GRUB/カーネルは未署名)
4. SystemRescue が起動したら、必要に応じて `nmtui` でネットワークを設定
   (有線なら自動で DHCP。WiFi は `nmtui` または `iwctl`)

## 準備するもの

| もの | 目安 | 備考 |
|---|---|---|
| ターゲットディスク | 12 GiB 以上 | 1 パーティションで全面を使用。MBR のため 2 TiB まで |
| SystemRescue USB | 2 GiB 以上 | 上記 |
| ZIGNOS イメージ | 12 GiB(スパース) | `zignos-build/make-image.sh` で生成。公開配布は未実施 |
| ZIGNOS 起動用 USB(方法 B) | 12 GiB 以上 | イメージを `dd` したもの |
| 有線 LAN | - | WiFi は firmware 導入後(`linux-firmware`) |

### ZIGNOS イメージの用意

現時点では公開イメージはありません。ビルドホスト(または build VM)で生成します。

```sh
# zignos-build リポジトリ内で
sudo LFS=/mnt/lfs OUT=/var/tmp/zignos-rootfs.img ./make-image.sh
sha256sum /var/tmp/zignos-rootfs.img | tee zignos-rootfs.img.sha256
```

生成したイメージを USB メモリや SSH で実機へ運びます(12 GiB あるので、
`gzip`/`xz` で圧縮すると転送が楽です)。

```sh
# 例: 圧縮して転送
gzip -c zignos-rootfs.img | ssh user@target 'cat > zignos-rootfs.img.gz'
```

## インストール方法 A: ZIGNOS の USB から内部ディスクへ(推奨)

`zignos-install` が**実行中の ZIGNOS を丸ごとコピー**し、GRUB とユーザーを作ります。
パーティションは 1 つ(MBR、ext4)で、ディスク全面を使います。

### 1. ZIGNOS イメージを USB へ書き込む

SystemRescue 上で:

```sh
lsblk                                  # USB のデバイス名を確認(例: /dev/sdX)
sudo dd if=zignos-rootfs.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

> `/dev/sdX` は**ディスク全体**を指定します。`/dev/sdX1` ではありません。
> 書き込み先を間違えると作業用ディスクを破壊します。

### 2. ZIGNOS を USB から起動

BIOS/CSM モードで USB を起動します。現状のカーネルは VGA コンソール
(`CONFIG_VT`)を持たないため、**シリアルコンソール**が必要です
(ハードウェアプロファイル追加後は VGA でもログインできます)。

```text
zignos login: root
Password: zignos        # bootstrap 時の初期パスワード。必ず変更する
```

### 3. 内部ディスクへインストール

```sh
lsblk                   # ターゲットを確認(例: /dev/nvme0n1, /dev/sda)
zignos-install /dev/nvme0n1
```

- 対話でユーザー名・パスワードを設定(既定ユーザー名は `zignos`)
- `/root/.ssh/authorized_keys` があれば新ユーザーへ引き継ぎます
- 確認のため `YES` の入力を求められます。**対象ディスクの全データが消えます**
- NVMe/eMMC(`/dev/nvme0n1` など)のパーティション名 `p1` にも対応しています

非対話で実行する場合:

```sh
ZIGNOS_USER=suiren ZIGNOS_PASSWORD='...' zignos-install --yes /dev/nvme0n1
```

完了すると `ZIGNOS-INSTALL-COMPLETE` と表示されます。USB を抜いて再起動し、
内部ディスクから起動してください。

### 4. 初回起動後の確認

```sh
uname -r                              # 7.1.8
rc-status                             # dbus/sshd/chronyd/console が started
ip addr                               # dhcpcd が eth0 に DHCP
ssh <user>@<host>                     # root の SSH ログインは無効
```

## インストール方法 B: イメージを直接ディスクへ書き込む

ZIGNOS を USB から起動せず、SystemRescue から直接ターゲットディスクへ `dd` します。
ユーザー作成は手動になります。**カーネルが実機のストレージを認識できる場合のみ**
使えます(現状の QEMU 向けカーネルでは不可)。

```sh
# 1) ターゲットへ書き込み(全データ消去)
sudo dd if=zignos-rootfs.img of=/dev/nvme0n1 bs=4M status=progress conv=fsync
sync

# 2) パーティションをディスク全面まで拡張(12G イメージを 500G ディスクへ、など)
sudo parted /dev/nvme0n1 resizepart 1 100%
sudo partprobe /dev/nvme0n1
sudo e2fsck -f /dev/nvme0n1p1
sudo resize2fs /dev/nvme0n1p1

# 3) 起動して root でログインし、ユーザーを作成
#    (root の初期パスワードは zignos)
useradd -m -G wheel -s /bin/bash suiren
passwd suiren
install -d -m700 -o suiren -g suiren /home/suiren/.ssh
# 必要なら authorized_keys を配置(600)
```

> MBR のため 2 TiB を超えるディスクでは末尾が使えません。GPT/UEFI 対応は今後。

## インストール方法 C: レスキューと保守

ZIGNOS が起動しないときは SystemRescue から修復します。

```sh
# ルートパーティションをマウント
mkdir -p /mnt/zignos
mount /dev/nvme0n1p1 /mnt/zignos

# 設定ファイルの確認・修正(例: fstab, grub.cfg)
cat /mnt/zignos/etc/fstab
cat /mnt/zignos/boot/grub/grub.cfg

# chroot して zpkg を操作する場合
mount --bind /dev  /mnt/zignos/dev
mount -t proc proc /mnt/zignos/proc
mount -t sysfs sys /mnt/zignos/sys
chroot /mnt/zignos /bin/bash
zpkg list
zpkg upgrade
```

`/etc/fstab` は **PARTUUID** で書かれています。イメージを別ディスクへコピーした
場合は PARTUUID が変わるため、`blkid` で確認して書き換えてください。

```sh
blkid /dev/nvme0n1p1
# → PARTUUID="xxxxxxxx-01"
```

## インストール後の設定

### パスワードとユーザー

- root の初期パスワードは `zignos`。**最初に `passwd` で変更**してください
- 通常ユーザーは `zignos-install`(方法 A)が作成します。方法 B では手動作成
- 特権昇格は doas(`wheel` グループ、`permit persist :wheel`)。sudo は `main/sudo`

### ネットワーク

- 有線: dhcpcd が boot runlevel で自動起動(`/etc/resolv.conf` に DNS を書く)
- WiFi:

```sh
zpkg install linux-firmware          # 約 1.0 GiB DL / 2.0 GiB 導入
rc-update add wpa_supplicant default # 初回のみ
rc-service wpa_supplicant start

wpa_cli
> add_network
> set_network 0 ssid "MySSID"
> set_network 0 psk "MyPassphrase"
> enable_network 0
> save_config
> quit

# インターフェース名を変える場合(既定 wlan0)
#   /etc/conf.d/wpa_supplicant に WPA_IFACE=wlp2s0 などを書く
```

- カーネル側に WiFi ドライバ(`CFG80211`/`MAC80211` + チップ別ドライバ)が
  必要です。`iw dev` でインターフェースが見えない場合は
  `dmesg | grep -i firmware` と `lspci -k` を確認してください

### 時刻・キーボード

- RTC は UTC で扱います(chronyd が NTP 同期、`rtcsync`)
- タイムゾーンは現在 UTC 固定です(`tzdata` は未パッケージ。今後追加予定)
- キーボード: `loadkeys jp106`(kbd の keymaps を使用)。恒久設定は
  `/etc/conf.d/keymaps` と keymaps サービス

### システム更新(ローリングリリース)

ZIGNOS はローリングリリースです。レシピツリーの HEAD が現在のリリースで、
システムは `zpkg upgrade` で追従します。

```sh
zpkg upgrade             # world 全体をレシピの版へ
zpkg upgrade --newuse    # USE フラグが変わったパッケージも再ビルド
zpkg recover             # 中断したトランザクションの復旧
```

レシピは `/usr/share/zignos/recipes/{core,main}` に同梱されています。

## 実機ブートに必要なカーネル設定

> **Kernel Config には以下のガイドが役に立つでしょう。**
>
> - [Gentoo AMD64 ハンドブック — Configuring the Linux kernel](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel)
> - [Gentoo Kernel Configuration Guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)(個別オプションの意味を調べるとき)

現在の `core/linux/qemu-x86_64.config` は QEMU の virtio と serial に特化しており、
実機では以下が不足します。実機用のプロファイル(`x86_64-hardware.config` など)を
追加する際のチェックリストです。

| 分類 | 必要な設定(例) |
|---|---|
| プラットフォーム | `CONFIG_ACPI`、`CONFIG_X86_LOCAL_APIC`、`CONFIG_X86_IO_APIC`、`CONFIG_PCI_MSI`、`CONFIG_HPET_TIMER` |
| SATA | `CONFIG_ATA`、`CONFIG_SATA_AHCI`、`CONFIG_ATA_PIIX` |
| NVMe | `CONFIG_BLK_DEV_NVME` |
| USB | `CONFIG_USB`、`CONFIG_USB_XHCI_HCD`、`CONFIG_USB_EHCI_HCD`、`CONFIG_USB_STORAGE`、`CONFIG_USB_HID` |
| 入力 | `CONFIG_INPUT`、`CONFIG_INPUT_KEYBOARD`、`CONFIG_KEYBOARD_ATKBD`、`CONFIG_HID`、`CONFIG_HID_GENERIC` |
| コンソール | `CONFIG_VT`、`CONFIG_VT_CONSOLE`、`CONFIG_VGA_CONSOLE`、`CONFIG_DUMMY_CONSOLE`(最近の GPU は `FRAMEBUFFER_CONSOLE` + DRM ドライバ) |
| 有線 NIC | `CONFIG_E1000E`、`CONFIG_IGB`、`CONFIG_R8169` など |
| WiFi | `CONFIG_CFG80211`、`CONFIG_MAC80211`、`CONFIG_IWLWIFI`、`CONFIG_ATH10K`/`ATH11K`、`CONFIG_RTW88`/`RTW89` など |
| その他 | CPU 種別(`CONFIG_MCORE2` など)、`CONFIG_EFI` は UEFI 対応時に |

現在は `CONFIG_MODULES is not set`(すべて組み込み)です。実機プロファイルでは
モジュールを有効にし、`/lib/modules/$(uname -r)` をカーネルパッケージに含める方式を
検討してください。

VT を有効にしたら、VGA ログイン用のサービスを有効化します。

```sh
rc-update add console-vga default
rc-service console-vga start
```

## トラブルシューティング

| 症状 | 確認・対処 |
|---|---|
| USB から起動しない | BIOS/CSM モードか。Secure Boot を無効に。USB を `dd` で書いたか(Rufus の ISO モード含む) |
| GRUB は出るがカーネルで止まる | `root=PARTUUID` がディスクと一致しているか。`blkid` で確認し grub.cfg を修正 |
| `VFS: Unable to mount root fs` | ストレージドライバ不足(SATA/NVMe/USB)、または PARTUUID 不一致 |
| 画面にログインプロンプトが出ない | 現状は serial のみ(`console=ttyS0`)。実機プロファイルで `CONFIG_VT` を有効化し `console-vga` を起動 |
| `iw dev` に wlan が出ない | カーネルに WiFi ドライバがない。`lspci -k` でチップを確認 |
| WiFi が association で失敗する | `linux-firmware` 未導入。`dmesg` の `firmware: failed to load` を確認 |
| 起動時に fsck が走らない | 仕様(initramfs なし・fstab pass 0)。必要ならレスキュー環境で `e2fsck -f` |
| ディスクが `/dev/nvme0n1` と表示される | 正常。`zignos-install` は `p1` 形式に対応。手動操作時は `nvme0n1p1` |
| root で SSH できない | 仕様(`PermitRootLogin=no`)。`zignos-install` が作ったユーザーでログイン |

ログの確認:

```sh
dmesg | less
rc-service <name> status
rc-status --all
```

システムログの常駐コレクタ(rsyslog 等)は未導入です。必要なら `main/` に追加します。

## 既知の制約と今後の予定

- **BIOS/MBR のみ**: GRUB は `i386-pc`、パーティションは MBR 1 つ。UEFI/GPT は未対応
- **VGA コンソール未対応**: カーネルに `CONFIG_VT` がなく、現状はシリアルのみ。
  `console-vga` サービスは同梱済み(有効化は VT 追加後)
- **実機カーネルプロファイル未整備**: 上記の ACPI/SATA/NVMe/USB/VT など
- **暗号化なし**: LUKS、署名付きブート、TPM は未対応
- **インストーラのパーティション構成は 1 つ**: スワップや `/home` 分離は未対応
- **公開イメージなし**: 現状は自分でビルドする開発者向け。配布時は署名付きイメージを想定
- **tzdata なし**: タイムゾーンは UTC 固定
