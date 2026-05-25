# AIC8800 Linux Wi-Fi/BT Driver — Agent Guide

> **Agent Rule**: Any modification to files under `linux_driver_sourcecode/` MUST be preceded by a `git commit` capturing the pre-change state. Do not mutate files without version backup.

---

## 1. Project Overview

This is the AICSemi AIC8800 combo Wi-Fi + Bluetooth Linux out-of-tree kernel driver.
It is a **FullMAC** driver based on the RivieraWaves RWNX 6.4.3.0 reference stack.

- **Vendor**: AICSemi (爱科微)
- **Chip**: AIC8800 series (Wi-Fi 6 / 802.11ax + BLE 5.x)
- **Architecture**: FullMAC — 802.11 state machines run in firmware; driver is a thin Linux cfg80211 ↔ firmware message translation layer
- **Version**: rwnx v6.4.3.0 (release 2023_1212)

---

## 2. Directory Structure

```
linux_driver_sourcecode/
├── aic8800_linux_drvier/
│   ├── drivers/
│   │   └── aic8800/
│   │       ├── aic8800_fdrv/          # FullMAC Wi-Fi driver (aic8800_fdrv.ko)
│   │       │   ├── rwnx_main.c        # wiphy init, cfg80211 hooks, VIF mgmt
│   │       │   ├── rwnx_defs.h        # Core structs: rwnx_hw, rwnx_vif, rwnx_sta
│   │       │   ├── rwnx_platform.c/h  # Firmware loading, userconfig parsing
│   │       │   ├── aicwf_usb.c/h      # USB bus layer (TX/RX URBs, flow ctrl)
│   │       │   ├── ipc_host.c/h       # Host/Embedded IPC shared memory
│   │       │   ├── ipc_shared.h       # TX/RX descriptors, message mailboxes
│   │       │   ├── rwnx_tx.c          # TX path: queue selection, PS buffering
│   │       │   ├── rwnx_rx.c          # RX path: frame dispatch, reorder
│   │       │   ├── rwnx_txq.c         # Software/hardware TX queue mgmt
│   │       │   ├── rwnx_cmds.c        # Command queue (async/sync to LMAC)
│   │       │   ├── rwnx_msg_tx.c      # A2E message builders (MM/ME/SM/APM/SCAN)
│   │       │   ├── rwnx_msg_rx.c      # E2A message dispatch
│   │       │   ├── rwnx_mod_params.c/h# Module parameters
│   │       │   ├── aicwf_compat_*.c   # Chip-specific compat/patch code
│   │       │   ├── aicwf_tcp_ack.c    # TCP ACK filter
│   │       │   ├── aic_br_ext.c       # Bridge extension / NAT25
│   │       │   ├── aic_vendor.c       # Vendor nl80211 commands
│   │       │   ├── rwnx_debugfs.c     # Debugfs entries
│   │       │   ├── regdb.c            # Regulatory domain database
│   │       │   └── Makefile, Kconfig  # Build flags
│   │       ├── aic_load_fw/           # Firmware loader (aic_load_fw.ko)
│   │       │   ├── aicwf_usb.c/h      # USB for loader (simpler, no netdata)
│   │       │   ├── aicbluetooth.c     # BT firmware + patch tables
│   │       │   ├── aicbluetooth_cmds.c# BT command manager
│   │       │   ├── aic_compat_8800d80.c# 8800D80 RAM patch / syscfg
│   │       │   ├── aicwf_debug.h      # Debug macros
│   │       │   └── Makefile           # Build
│   │       └── include/
│   │           └── (shared headers)
│   ├── firmware/                      # Firmware binaries (not in repo, extracted)
│   ├── docs/
│   │   └── AIC8800_driver_doc.md      # Vendor compilation guide
│   ├── install_setup.sh               # Firmware install script (copies to /lib/firmware/)
│   ├── Makefile (top-level)           # Platform selection, delegates to submodules
│   └── Kconfig
└── AGENTS.md                          # This file
```

---

## 3. Build System

### Top-level Makefile
- Selects target platform via `CONFIG_PLATFORM_*` flags.
- Default: `CONFIG_PLATFORM_UBUNTU=y`
- Other platforms: Rockchip, Allwinner, Amlogic, Android.

### Key Build Flags (`aic8800_fdrv/Makefile`)
| Flag | Value | Meaning |
|------|-------|---------|
| `CONFIG_USB_SUPPORT` | `y` | Enable USB bus interface |
| `CONFIG_SDIO_SUPPORT` | `n` | SDIO disabled by default |
| `CONFIG_RX_REORDER` | `y` | RX AMPDU reorder buffer |
| `CONFIG_ARP_OFFLOAD` | `y` | ARP offload to firmware |
| `CONFIG_USE_5G` | `y` | 5 GHz band support |
| `CONFIG_COEX` | `y` | Wi-Fi / BT coexistence |
| `CONFIG_RFTEST` | `y` | RF test mode support |
| `CONFIG_USB_BT` | `y` | USB BT coexistence path |
| `CONFIG_ALIGN_8BYTES` | `y` | 8-byte alignment for USB DMA |
| `CONFIG_DPD` | `y` | Digital Pre-Distortion |
| `CONFIG_FORCE_DPD_CALIB` | `y` | Force DPD calibration |
| `CONFIG_TXRX_THREAD_PRIO` | `y` | Elevate TX/RX thread priority |

### Build Command
```bash
cd linux_driver_sourcecode/aic8800_linux_drvier
make clean && make
```

### Output Modules
- `aic8800_fdrv/aic8800_fdrv.ko`
- `aic_load_fw/aic_load_fw.ko`

---

## 4. Chip Variants

The driver handles multiple silicon revisions with **different queue indexing** and **multicast STA thresholds**.

| Chip | PRODUCT_ID | Notes |
|------|-----------|-------|
| AIC8801 | `PRODUCT_ID_AIC8801` | Legacy |
| AIC8800DC | `PRODUCT_ID_AIC8800DC` | Old IC, rev U01/U02 |
| AIC8800DW | `PRODUCT_ID_AIC8800DW` | Old IC, rev U01/U02 |
| AIC8800D80 | `PRODUCT_ID_AIC8800D80` | Newer |
| AIC8800D81 | `PRODUCT_ID_AIC8800D81` | Newer |

**Critical difference**: `NX_REMOTE_STA_MAX_FOR_OLD_IC = 8` vs `NX_REMOTE_STA_MAX = 32`. `is_multicast_sta()` and TXQ index macros switch behavior based on `chipid` and `chip_id` globals.

---

## 5. Firmware Loading & Boot Flow

### Dual-Module Design
1. **Load firmware module first**:
   ```bash
   insmod aic_load_fw/aic_load_fw.ko
   ```
   - Probes USB device in bootloader mode.
   - Uploads `fmacfw_8800d80_u02.bin` (or U01 variant) to embedded RAM.
   - Applies RAM patch tables (`patch_tbl_d80`) and syscfg.
   - Loads BT firmware / patch tables.
   - Parses userconfig TXT (TX power tables, XTAL cap, offsets).

2. **Load FullMAC driver**:
   ```bash
   insmod aic8800_fdrv/aic8800_fdrv.ko
   ```
   - Registers `cfg80211` / `wiphy`.
   - Starts TX/RX kernel threads (`usb_bustx_thread`, `usb_busrx_thread`).
   - Initializes IPC shared memory with LMAC firmware.

### Firmware Path

Default: `/lib/firmware/aic8800D80/`

Installed by `install_setup.sh`:
```bash
sudo ./install_setup.sh   # copies firmware + userconfig to /lib/firmware/
```

**CRITICAL — `aic_fw_path` module parameter**: The `aic_load_fw` module uses `aic_fw_path` to construct the subdirectory prefix for `request_firmware()`. If firmware is under `/lib/firmware/aic8800D80/`, you MUST pass:
```bash
insmod aic_load_fw.ko aic_fw_path=aic8800D80
```
Without this parameter, the module defaults to empty string, causing `request_firmware()` to search under `/lib/firmware/` directly — missing files in the subdirectory. The symptom is `aicbt_patch_table_alloc fail` in dmesg, and no `wlan0` interface.

The path logic (in `aic_load_firmware()` at `aicbluetooth.c:202`):
- If `aic_fw_path` starts with `/lib/firmware/`, the prefix is stripped.
- The resolved path sent to `request_firmware()` is `$aic_fw_path/$filename`.
- When `aic_fw_path` is empty, only the bare filename is used.

### Deploy & Auto-Load on Boot

```bash
# 1. Copy .ko files to kernel module tree
MODDIR=/lib/modules/$(uname -r)/extra
sudo mkdir -p "$MODDIR"
sudo cp aic_load_fw/aic_load_fw.ko "$MODDIR/"
sudo cp aic8800_fdrv/aic8800_fdrv.ko "$MODDIR/"
sudo depmod -a

# 2. Write modprobe options (firmware path)
sudo tee /etc/modprobe.d/aic8800.conf << 'EOF'
options aic_load_fw aic_fw_path=aic8800D80
EOF

# 3. Write modules-load.d for auto-load
sudo tee /etc/modules-load.d/aic8800.conf << 'EOF'
aic_load_fw
aic8800_fdrv
EOF

# 4. Load immediately
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

### Unload Order
```bash
rmmod aic8800_fdrv
rmmod aic_load_fw
```

---

## 6. Key Data Structures

### `struct rwnx_hw` (main hardware context)
```c
struct rwnx_hw {
    struct rwnx_mod_params *mod_params;
    struct device *dev;
    struct aic_usb_dev *usbdev;         // USB bus handle
    struct wiphy *wiphy;
    struct list_head vifs;
    struct rwnx_vif *vif_table[...];
    struct rwnx_sta sta_table[...];
    struct rwnx_cmd_mgr *cmd_mgr;
    struct ipc_host_env_tag *ipc_env;   // IPC shared memory
    struct rwnx_txq txq[NX_NB_TXQ];
    struct rwnx_hwq hwq[NX_TXQ_CNT];
    // ... stats, debugfs, radar, MU, P2P timers
};
```

### `struct rwnx_vif`
- STA / AP / P2P / Mesh modes
- Bridge extension state (`CONFIG_BR_SUPPORT`)
- TDLS state

### `struct rwnx_sta`
- QoS, Power Save, HT/VHT/HE flags
- Beamforming report

### `struct ipc_host_env_tag`
- TX descriptor free/used index rings
- Host ID arrays (`tx_host_id[queue][user]`)
- RX/MSG/DBG buffer rings

---

## 7. Bus & IPC Architecture

### USB Layer (`aicwf_usb.c/h`)
- **Bulk-IN**: RX data from firmware
- **Bulk-OUT**: TX data to firmware
- **Message EP** (optional, `CONFIG_USB_MSG_IN_EP`): Command responses
- URB completion callbacks manage flow control and resubmission.
- Per-STA TX flow control via `sta_flowctrl[]` watermarks.

### IPC Layer (`ipc_host.c/h`, `ipc_shared.h`)
- Shared-memory descriptor rings between host driver and LMAC firmware.
- **E2A IRQs**: `RXDESC`, `TXCFM`, `MSG`, `DBG`, `RADAR`
- **A2E**: Host pushes commands via `lmac_msg` + parameters.
- `hostdesc` embedded in TX descriptor: `packet_len`, `vif_idx`, `staid`, `tid`, `flags`, `eth_dest_addr`, `eth_src_addr`.

---

## 8. Kernel Compatibility

Extensive `LINUX_VERSION_CODE` conditionals support kernels from **3.x to 6.x**.

Notable compatibility areas:
- `cfg80211` API changes (`struct ieee80211_channel`, `cfg80211_scan_done`, etc.)
- `NUM_NL80211_BANDS` vs hardcoded band count
- `wiphy` registration differences
- Android platform special-casing
- `HE` and `VHT` feature backports for old kernels (`CONFIG_HE_FOR_OLD_KERNEL`, `CONFIG_VHT_FOR_OLD_KERNEL`)

---

## 9. Git Backup Convention

> **All modifications to driver source MUST follow this workflow:**

```bash
# 1. Check current status
cd /home/hong525/Desktop/temp/device-usb-WIFI
git status

# 2. Stage and commit the current clean state BEFORE editing
git add -A
git commit -m "Pre-change: <brief description of what you are about to change>"

# 3. Make your edits
# ... edit files ...

# 4. Verify changes
git diff

# 5. Commit the change
git add -A
git commit -m "<what changed and why>"
```

**Never** modify source files without a preceding commit. This ensures every edit is reversible.

---

## 10. Known Compilation Pitfalls (from docs)

The vendor doc (`docs/AIC8800_driver_doc.md`) lists fixes for common kernel-version build errors:

1. **Struct redefinition**: `struct ieee80211_channel` / `struct ieee80211_rate` redefined in driver headers — ensure `#ifdef` guards match target kernel.
2. **`NUM_NL80211_BANDS`**: On older kernels this macro may not exist; driver provides fallback.
3. **`cfg80211_scan_done()` signature**: Varies across kernel versions (2-arg vs 3-arg with `wiphy`).
4. **SDIO headers**: If `CONFIG_SDIO_SUPPORT=y`, ensure platform SDIO host headers are available.

---

## 11. Agent Checklist Before Editing

- [ ] `git status` is clean (or prior changes are committed).
- [ ] I know which chip variant the change targets (old IC vs new IC).
- [ ] I checked `LINUX_VERSION_CODE` conditionals if touching cfg80211/netdev APIs.
- [ ] I verified the change does not break the other bus type (USB ↔ SDIO).
- [ ] Build tested with `make clean && make`.
- [ ] Commit message explains what and why.

---

## 12. Troubleshooting

### No `wlan0` after loading modules

Check dmesg for the root cause:

| Error | Cause | Fix |
|-------|-------|-----|
| `aicbt_patch_table_alloc fail` | `aic_fw_path` not set (or wrong) | Set `aic_fw_path=aic8800D80` when loading `aic_load_fw` |
| `aic_load_firmware: request firmware = fw_patch_table...` (bare filename, no directory) | `aic_fw_path` is empty | Firmware in subdirectory needs the path prefix |
| `aic_load_firmware: request firmware = aic8800D80/fw_patch_table...` (correct) | Path set correctly | Look for other errors |

### Verify firmware path resolution
```bash
dmesg | grep "aic_load_firmware: request firmware"
```
- **Correct**: shows `aic8800D80/filename` → subdirectory prefix is working
- **Wrong**: shows bare `filename` → `aic_fw_path` is empty/missing

## 13. Useful Debug

```bash
# Load with verbose debug
insmod aic8800_fdrv.ko aicwf_dbg_level=0xFFFF

# Debugfs (if mounted)
cat /sys/kernel/debug/rwnx/stats
cat /sys/kernel/debug/rwnx/txq

# Kernel log
dmesg -w | grep -i "aic\|rwnx"
```
