# rtw89: monitor mode and raw frame injection fixes (Merged in `rtw-next`)

[![CI](https://github.com/ph4ntom-rev/rtw89-monitor-injection/actions/workflows/ci.yml/badge.svg)](https://github.com/ph4ntom-rev/rtw89-monitor-injection/actions/workflows/ci.yml)
[![Upstream: Merged in rtw-next](https://img.shields.io/badge/Upstream-Merged%20in%20rtw--next-brightgreen.svg)](https://lore.kernel.org/linux-wireless/63269466-8c67-461e-a29b-f64bb0d47f6a@RTKEXHMBS05.realtek.com.tw/)
[![License: GPL-2.0 OR BSD-3-Clause](https://img.shields.io/badge/License-GPL--2.0%20OR%20BSD--3--Clause-blue.svg)](LICENSE)

**[English](README.md) | [Русский](README_RU.md) | [Architecture](docs/ARCHITECTURE.md) | [Validation & Evidence](docs/PREFLIGHT_VALIDATION.md)**

Patches for the mainline Linux `rtw89` driver (Realtek RTL8851B/8852A/8852B/8852C/8922A)
that fix monitor mode reception across scan/ROC/MAC restores, enable raw 802.11 frame
injection (`aireplay-ng`, radiotap TX, `DATA_RETRIES`, `NO_ACK`) on standalone and
`MONITOR_FLAG_ACTIVE` monitor interfaces, and restore the operating channel when leaving
idle across monitor restarts. Firmware is not modified.

## Status

| | |
| :--- | :--- |
| Upstream status | **Merged into `pkshih/rtw.git` `rtw-next`** (2026-11-22, [applied notice](https://lore.kernel.org/linux-wireless/63269466-8c67-461e-a29b-f64bb0d47f6a@RTKEXHMBS05.realtek.com.tw/)) and `wireless-next` (`rtw-next-2026-11-23`): commits [`0202cb50fe9f`](https://github.com/pkshih/rtw/commit/0202cb50fe9fba862bd1cbc8079b56c9b29a2c4f)..[`92608bb5f14f`](https://github.com/pkshih/rtw/commit/92608bb5f14f4c6f18c987055c5dfd51771ea51d) (`+42/-4`). |
| Follow-up series | [`[PATCH rtw-next v2 0/2]`](https://lore.kernel.org/linux-wireless/20261127101307.15-1-owner@ph4ntom-rev.uz/) (`2/2 Acked-by: Ping-Ke Shih`: [`1/2`](https://lore.kernel.org/linux-wireless/4b7b36c5b2134798a958b71c35be6cfe@realtek.com/), [`2/2`](https://lore.kernel.org/linux-wireless/ddc9988f8f594b758c46013eb6b0a712@realtek.com/); Patchwork [`#15029212`](https://patchwork.kernel.org/project/linux-wireless/patch/20261127101307.15-2-owner@ph4ntom-rev.uz/), [`#15029213`](https://patchwork.kernel.org/project/linux-wireless/patch/20261127101307.15-3-owner@ph4ntom-rev.uz/), `delegate=pkshih`); local patches in [`patches/followup-v2/`](patches/followup-v2/) against base [`18d0bedbb5f0`](https://github.com/pkshih/rtw/commit/18d0bedbb5f0538396cb7f763ed9cd1dd69c5b23). |
| Mailing list (v8) | [`[PATCH rtw-next v8 0/5]`](https://lore.kernel.org/linux-wireless/20261119080328.391-1-owner@ph4ntom-rev.uz/) (`5/5 Acked-by: Ping-Ke Shih`, `3/5 Reviewed-by: Zong-Zhe Yang`); local patches in [`patches/v8/`](patches/v8/) against base [`0bdc579dbfc2`](https://github.com/pkshih/rtw/commit/0bdc579dbfc251a6b6838ee9459b6771b948c617). |
| Build & static checks | Each patch builds on its own; `W=1` and sparse (`C=1`) with `CONFIG_PROVE_LOCKING=y` show `0` new warnings; `checkpatch.pl --strict` reports `0` errors/warnings/checks; `patch_rtw89.py` verified across `v6.1`, `v6.6`, `v6.12` (Gen 1), `v6.15`, `v6.18` (Gen 2), and `v7.4-rc1` with Kbuild `make W=1 C=1 modules` on LTS `v6.6`, `v6.12`, `v6.18`, and `v7.4-rc1` in [CI](.github/workflows/ci.yml). |
| Runtime & FW verification | **RTL8852AE** (`10ec:8852`, firmware `rtw89/rtw8852a_fw-1.bin` `0.13.36.2`, Linux `7.1.5+kali-amd64`) — verified in IDA Pro 9.5 and live-tested via `tracefs`/kprobes + `verify_hardware.py` (`PASS`), see [validation & screenshots](docs/PREFLIGHT_VALIDATION.md). |
| Not runtime-tested | RTL8852B/C/BT, RTL8851B, RTL8922A/D (Wi-Fi 7), USB devices, DBCC. |

## The v8 series

| # | Upstream Commit (`rtw-next`) | Patch | Kind |
| :-- | :--- | :--- | :--- |
| 1 | [`0202cb50fe9f`](https://github.com/pkshih/rtw/commit/0202cb50fe9fba862bd1cbc8079b56c9b29a2c4f) | `wifi: rtw89: avoid NULL vif dereference in rtw89_ops_tx()` | fix (`vif_to_rtwvif_safe()`), `Fixes:` + `Cc: stable` |
| 2 | [`260247bfbc5b`](https://github.com/pkshih/rtw/commit/260247bfbc5ba536ab889eb04e31aa3b990ac2bc) | `wifi: rtw89: handle negative rate index for injected frames` | fix (`max_t(s8, ..., 0)`), `Fixes:` + `Cc: stable` |
| 3 | [`e07c9af7bbc8`](https://github.com/pkshih/rtw/commit/e07c9af7bbc877a819f11750eb899b4abe271aeb) | `wifi: rtw89: restore channel when leaving idle on non-chanctx devices` | fix (`rtwdev->support_chanctx` + `CONF_CHANGE_CHANNEL`) |
| 4 | [`4175fc84dbe9`](https://github.com/pkshih/rtw/commit/4175fc84dbe9680c7a4ab18aa7fa48b7e3bdede1) | `wifi: rtw89: avoid reading seq_ctrl on control frames` | fix (`ieee80211_is_ctl()`) |
| 5 | [`92608bb5f14f`](https://github.com/pkshih/rtw/commit/92608bb5f14f4c6f18c987055c5dfd51771ea51d) | `wifi: rtw89: honor ASSIGN_SEQ, retries, and NO_ACK for injected frames` | injection (`!ASSIGN_SEQ`, `NO_ACK`, `max_rate_tries`) |

### Follow-up fixes (`patches/followup-v2/`)

| # | Lore (`linux-wireless`) | Patch | Kind |
| :-- | :--- | :--- | :--- |
| 1 | [`1/2`](https://lore.kernel.org/linux-wireless/20261127101307.15-2-owner@ph4ntom-rev.uz/) | `wifi: rtw89: fix retry limit and NO_ACK status for injected frames` | fix (`RATE_INJECT`, `min(0x3f, IEEE80211_MAX_TX_RETRY)`, `mac.h` `NO_ACK`), `Fixes: 92608bb5f14f`, [`Acked-by`](https://lore.kernel.org/linux-wireless/4b7b36c5b2134798a958b71c35be6cfe@realtek.com/) |
| 2 | [`2/2`](https://lore.kernel.org/linux-wireless/20261127101307.15-3-owner@ph4ntom-rev.uz/) | `wifi: rtw89: pci: fix NO_ACK TX status reporting` | fix (`pci.c` `NOACK_TRANSMITTED` vs `ACK` + TX failure log guard), [`Acked-by`](https://lore.kernel.org/linux-wireless/ddc9988f8f594b758c46013eb6b0a712@realtek.com/) |

Details of every patch and the `rtw89_mon` out-of-tree layer are in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), the
[cover letter](patches/v8/v8-0000-cover-letter.patch), and
[docs/PREFLIGHT_VALIDATION.md](docs/PREFLIGHT_VALIDATION.md).

![End-to-End Hardware Validation Summary](docs/evidence/screenshots/04_hardware_validation_summary.png)

> [!NOTE]
> **Passive vs Active Monitor TX:** A passive monitor interface (`iw ... type monitor`
> without `flags active`) transmits only when it is the sole open interface on the card; if
> a station or AP interface is up, passive monitor TX is dropped cleanly. To inject frames
> concurrently while a station or AP interface remains open (preserving hardware Auto-ACK),
> create an active monitor interface (`NL80211_FEATURE_ACTIVE_MONITOR`):
> `sudo iw dev wlan0 interface add mon0act type monitor flags active otherbss`.

## Usage

### A. Mainline / wireless-next kernel tree

```bash
cd linux
git am /path/to/rtw89-monitor-injection/patches/v8/v8-00*-wifi-*.patch
```

To run local read-only submission preflight checks (`checkpatch.pl --strict`, trailer
checks, and dry-run command generation without sending mail):

```bash
bash scripts/prepare_submission.sh --kernel-dir /path/to/linux
```

### B. Distribution kernel, one-off build

`scripts/patch_rtw89.py` applies the `v5` changes to the `rtw89` sources of a distribution
kernel (`Linux 6.1 - 7.x`) and fails fast if any mandatory hook anchor does not match.

```bash
sudo apt install linux-headers-$(uname -r) linux-source build-essential python3
mkdir -p ~/rtw89_src
tar -xf /usr/src/linux-source-*.tar.xz --strip-components=6 -C ~/rtw89_src \
    --wildcards '*/drivers/net/wireless/realtek/rtw89/*'

bash scripts/build_module.sh --rtw89-dir ~/rtw89_src --install
```

`build_module.sh` asks before unloading the running driver (Wi-Fi drops briefly); use
`--yes` to skip the prompt. All `rtw89` modules are installed together into
`/lib/modules/$(uname -r)/updates/rtw89`, so core, bus, and chip modules always come from
the same source tree. Undo with `bash scripts/build_module.sh --uninstall`.

**Secure Boot:** unsigned modules are rejected by the kernel. The script detects Secure
Boot via `mokutil` and stops before unloading anything. Sign with an enrolled MOK:

```bash
bash scripts/build_module.sh --rtw89-dir ~/rtw89_src --install \
    --sign-key /var/lib/shim-signed/mok/MOK.priv --sign-cert /var/lib/shim-signed/mok/MOK.der
```

### C. Distribution kernel with DKMS

```bash
bash scripts/dkms_prepare.sh --source /usr/src/linux-source-7.1.tar.xz
sudo dkms install rtw89-monitor-injection/5.0
```

`dkms_prepare.sh` scopes `BUILD_EXCLUSIVE_KERNEL` to the source kernel's `MAJOR.MINOR`
series (supporting both stable and `-rc` kernel strings). After upgrading to a new kernel
series, re-run `dkms_prepare.sh` with the matching `linux-source` archive. Remove with
`bash scripts/dkms_prepare.sh --remove`.

### Monitor mode and injection

```bash
# Standalone monitor interface
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set freq 2412
sudo tcpdump -i wlan0 -e -c 30

# Or concurrent active monitor alongside managed wlan0
sudo iw dev wlan0 interface add mon0act type monitor flags active otherbss
sudo ip link set dev mon0act address 02:00:00:88:52:10
sudo ip link set mon0act up
```

## Repository layout

```text
patches/followup-v2/   v2 follow-up 2-patch series + cover letter (2/2 Acked-by)
patches/followup-v1/   v1 follow-up series, kept for reference
patches/v8/            merged 5-patch upstream series + cover letter (5/5 Acked-by)
patches/v2..v7/        earlier versions, kept for reference
src/rtw89_mon.{c,h}    helper code linked into rtw89_core by patch_rtw89.py
scripts/               patch_rtw89.py, build_module.sh, dkms_prepare.sh, dkms_pre_build.sh,
                       prepare_submission.sh, verify_hardware.py, verify_monitor_diag.py
dkms/dkms.conf.in      DKMS template used by dkms_prepare.sh
tests/                 unit tests for patch_rtw89.py and patch series hygiene
docs/                  architecture notes, hardware validation report, and evidence/
```

## Legal and regulatory

- No firmware binaries or vendor code are included; the stock signed firmware from
  `linux-firmware` is used.
- Regulatory domain handling, TX power limits, DFS and `NO_IR` flags are not modified.
  You are responsible for using radio equipment in line with local regulations, and for
  only transmitting on networks you are authorized to test.
- Dual-licensed `GPL-2.0-only OR BSD-3-Clause` like the upstream driver
  ([LICENSE](LICENSE), [LICENSES/](LICENSES/)).
- Realtek is a trademark of Realtek Semiconductor Corp. This project is not affiliated
  with Realtek.
