# ZIGNOS システム設計(toolchain・init・カーネル方針)

ステータス: 決定事項の集約。詳細・履歴は roadmap.md の各マイルストーン節と
design-bootstrap.md(seed 方式・ローリング)を参照。

## ツールチェーン方針

- **レシピが唯一の真実**: パッケージの版・フラグ・パッチは ZIGNOS が決める。LFS 13.1
  の本は cross bootstrap(stage0/1)を作る時の参考にすぎない(2026-11-17 確定)
- libc は **glibc** から開始(実用ディストリ目標・LFS 手順の流用が最も容易)。musl 系への移行は将来の検討事項
- /usr 配下は完全に zpkg 管理(2026-11-17、linux-headers レシピ化で確定)。LFS 依存は
  cross toolchain の「構築手順」のみ

## init システム(決定: OpenRC 本命 / busybox init は M3 の起動検証用)

**2026-11-15 決定**(ユーザー方針: systemd は使わない — 重厚であるため):

- **本命: OpenRC**(導入済み 0.64.1)。依存順のサービス管理が実用的で、Gentoo 系の資産と素地が合い、将来の s6 併用(監督機能)も視野に取れる
- **デバイス管理: mdev を継続**(2026-11-16 決定)。比較結果:

  | 観点 | mdev(busybox) | eudev |
  |---|---|---|
  | 追加パッケージ | ゼロ(既存 busybox) | eudev + libudev + kmod(ビルド依存も増える) |
  | 起動時のデバイス作成 | `mdev -s` で十分 | 同等 |
  | hotplug(USB/挿抜) | `CONFIG_UEVENT_HELPER` + hotplug 設定が必要 | 標準対応 |
  | 永続的なデバイス名(by-id/by-path) | 無し | 有り(ストレージが増えた時に効く) |
  | 保守 | OpenRC の mdev サービスに統合済み | もう一つのデーモン |

  判断: 普段使いの当面の範囲(1台のディスク・シリアルコンソール・virtio)では mdev で十分。**USB ストレージや複数ディスクの永続命名が必要になった時点で eudev レシピを追加する**(それまでは作らない — YAGNI)。
- M3 では busybox init で起動検証済み(現在は openrc-init に移行、`/sbin/init → /usr/sbin/openrc-init`)
- LFS 13.x の systemd 専用手順には従わない(手順は ch5/ch6/ch7 の一時システム構築までを利用し、最終システム側は自前方針)

## コンソール・ログイン(M4b で確定)

- シリアルコンソール ttyS0 に agetty → shadow の login(自動ログインは廃止)
- OpenRC サービススクリプトの必須事項:
  - shebang は **`#!/sbin/openrc-run`**(`#!/bin/sh` だと OpenRC が黙ってスキップする)
  - supervise-daemon で agetty を動かすときは **`command_args_foreground`**(通常の `command_args` だと stdio が /dev/null に繋がり画面に出ない)
- `/etc/securetty` に ttyS0 を許可、`/etc/profile` で PATH/PS1/umask を設定、`/etc/motd` でバナー
- root パスワードは bootstrap 時に `chpasswd` で設定(現状 `zignos` — 実運用では必ず変更)
- ベースアカウントは **initscripts レシピが所有する**(`/etc/passwd` の root/sshd/nobody、`/etc/group` の tty/sshd/utmp/nogroup 等)。個別パッケージのレシピはアカウントファイルを出さない — 部分的なファイルを destroot に置くと、インストール時に既存の `/etc/passwd` を丸ごと置き換えてしまう

## ネットワーク・SSH(M5 で確定)

- **DHCP は dhcpcd を直接サービス化**する(`initscripts/init.d/dhcpcd`)。net-scripts を導入していないため stock の `network` サービスは使えない。`supervise-daemon` + `command_args_foreground="-q -B"`、`after mdev`、`provide net`
- **sshd**(`initscripts/init.d/sshd`): `after dhcpcd`、`use net dns logger`。`start_pre` で `/run/sshd` を作り、ed25519 ホスト鍵が無ければ `ssh-keygen` で生成(イメージに鍵を同梱しないので、インストールごとに固有鍵になる)
- **root の SSH ログインは無効**(sshd を `-o PermitRootLogin=no` で起動)。ログインは `zignos-install` が作る一般ユーザー(wheel 所属)で行う。コンソールの root は復旧用に残す
- ユーザー作成はインストーラの責務: 対話でユーザー名/パスワード、`ZIGNOS_USER`/`ZIGNOS_PASSWORD` で非対話指定。SSH 鍵は実行中 root の `authorized_keys` を引き継ぐ(対話時は貼り付けも可)- dhcpcd 10 の lease は `/var/lib/dhcpcd/eth0.lease` に**バイナリ形式**で保存される(テキストではない)。動作確認は `/etc/resolv.conf` と実接続で行う

## D-Bus と WiFi(M22 で確定)

- **D-Bus は system bus のみ**(core/dbus 1.16.4)。セッションバスは GUI を入れるまで作らない。`messagebus` アカウント(uid/gid 25)は initscripts が所有し、machine-id は初回起動時に `dbus-uuidgen --ensure`(initscripts の `init.d/dbus` の `start_pre`)が生成する。**dbus-daemon は既定で fork するため `--nofork` が必須**(無いと supervise-daemon が親の終了を crash と見なし、再起動のたびにデーモンが増える — M22 の起動試験で 11 個になった)
- **サービス構成の原則**: デーモンは initscripts に OpenRC スクリプトを置き、パッケージ側はバイナリと設定だけを出す。runlevel も initscripts が決める
  | サービス | runlevel | 備考 |
  |---|---|---|
  | mdev | sysinit | デバイス管理(design-system の方針どおり) |
  | dhcpcd | boot | `provide net` |
  | dbus | boot | `--system --nopidfile`、`after mdev` |
  | console | default | agetty ttyS0 |
  | sshd | default | `after dhcpcd`、ed25519 鍵は初回生成 |
  | chronyd | default | `after dhcpcd`、rtcsync + makestep |
  | wpa_supplicant | (手動) | `WPA_IFACE`(既定 wlan0)。WiFi 機では `rc-update add wpa_supplicant default` で有効化 |
- `rc-status` で **mdev が "crashed" と表示されるのは仕様**(`mdev -s` はデバイス走査後に終了する短命コマンドで、常駐デーモンではない)。ホットプラグはカーネルの `/proc/sys/kernel/hotplug` 経由で動く
- **wpa_supplicant 2.12** は nl80211 + libnl + システム OpenSSL でビルドし、D-Bus 制御 IF も有効。`/etc/wpa_supplicant/wpa_supplicant.conf` はモード 600、`ctrl_interface=/run/wpa_supplicant`(group wheel)なので `wpa_cli` で設定できる(`update_config=1` で `save_config` が永続化)。**default runlevel には入れない**(wlan の無い機体で毎回 failed になるため)。WiFi 機では `rc-update add wpa_supplicant default` を実行する
- **カーネル側の WiFi は未整備**: イメージの断片には CFG80211/MAC80211 とドライバを入れていない(実機検証時に追加する)。**firmware は `main/linux-firmware` 20261019** を実機で `zpkg install linux-firmware` して導入する(1.0 GiB の tarball / 導入 2.0 GiB のため base イメージには同梱しない)。QEMU のゲストには wlan が無いため、サービスを有効化しても「IF 不在」で待機する想定
- **rfkill は util-linux が提供する** `/usr/sbin/rfkill` を使う(独立レシピはファイル競合になるため持たない)
- ハードウェア確認用に `lshw` / `dmidecode` / `smartctl` を main/ に用意(ベースには入れない)


## 特権昇格(M7 で確定)

- **デフォルトは doas**(core/doas、OpenDoas 6.8.2)。`/etc/doas.conf` は `permit persist :wheel`。PAM は無いので shadow 認証(`--without-pam`)、persist は `/run/doas` のタイムスタンプ
- **sudo は main/sudo に置く**(1.9.17p2、インストールは任意)。sudo を使いたい層向けで、イメージには含めない。sudoers は `%wheel ALL=(ALL:ALL) ALL`、`env_reset` + `secure_path` + 5 分のタイムスタンプ
- sudo は **OpenSSL 無し**でビルドする(`--disable-log-client --disable-log-server`)。1.9.17p2 の hostcheck.c が OpenSSL 4 の不透明化した `ASN1_STRING` に非対応のため。TLS/logsrvd を使わない構成では sudo 内蔵 SHA-2 で問題ない
- **zpkg は setuid/setgid/sticky を保存する**(install 時の明示 chmod + binpkg の tar モード)。`open(2)` は setuid を無視するので、これが無いと昇格ツールが機能しない

## カーネル方針

- vanilla kernel(kernel.org)。LFS の本のバージョンに合わせる(現在 7.1.8)
- 最小設定から開始(recipes/core/linux/qemu-x86_64.config の断片を allnoconfig にマージ)
- **initramfs は使わない**。root はカーネルが直接マウントする
- root デバイス指定は **PARTUUID**(`root=UUID=` はこの最小カーネルでは解決できない)。インストーラも PARTUUID を書き込む
- 断片で忘れやすいシンボル(実走行で判明): `BLOCK`/`BLK_DEV`(virtio_blk の親メニュー)、`BINFMT_SCRIPT`(スクリプト init)、`BINFMT_MISC`(binfmt サービス)、`RTC_CLASS` + **`RTC_INTF_DEV`**(/dev/rtc0)、`SERIAL_8250_CONSOLE`、`DEVTMPFS_MOUNT`
- **`SECCOMP` + `SECCOMP_FILTER` は必須**(OpenSSH 10.6 の privsep サンドボックスが `prctl(PR_SET_SECCOMP)` を使う)。無いと sshd は起動表示のまま接続直後に落ち、クライアントには `Connection closed` としか見えない
- `KCONFIG_ALLCONFIG` は行順評価なので、依存先(例: `PROC_FS`)より後ろにシンボルを置く。レシピの `build` はマージ後の `.config` を grep して必須シンボルの消失を検出する

## リリース・チャネル(スケッチ)

- ソースベースなので「スナップショット」型リリースを想定: レシピツリーのタグ = ビルド可能な世界の状態
- バイナリキャッシュ(buildpkg 相当)導入後に連続性のあるチャネルを検討

## セキュリティ・品質(継続事項)

- ソースの sha256 検証は全パッケージ必須(レシピの checksums が空のまま正式ビルドは禁止)
- シェルスクリプトは shellcheck クリーンを維持
- bootstrap の再現性: `bootstrap.sh` は冪等に失敗を見せる(キャッシュ・中間成果物の隠蔽をしない)
