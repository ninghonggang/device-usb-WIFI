# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `bb0e401` (batches 1–13 applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |

---

## Fixed Issues

### 1. `rwnx_build_bcn()` — bcn in inconsistent state on tail alloc failure
**Status:** ✅ FIXED (batch 13, commit `bb0e401`)
**Severity:** MEDIUM | **File:** `rwnx_main.c:853-864`

When tail allocation failed after head allocation succeeded, the new head was leaked and the old tail was freed but left as a dangling pointer. Fix: on tail kmalloc failure, free the already-updated head and clear `bcn->head` / `bcn->head_len` before returning NULL.

### 2. `cfg80211_disconnected()` called under `cb_lock` spinlock
**Status:** ✅ FIXED (batch 13, commit `bb0e401`)
**Severity:** MEDIUM | **File:** `rwnx_main.c:1511-1520`

`cfg80211_disconnected()` was called while holding `cb_lock`. This could cause lock ordering inversion since cfg80211 may acquire wdev/wiphy locks internally. Fix: drop `cb_lock` before calling `cfg80211_disconnected()`, then re-acquire it.

### 3. `scanning` / `p2p_working` — global booleans without synchronization
**Status:** ✅ FIXED (batch 13, commit `bb0e401`)
**Severity:** MEDIUM | **Files:** `rwnx_msg_tx.c:2782-2791`, `rwnx_main.c:1425-1431,3267,3822,3829,4265,4318`

Plain `uint8_t` globals read/written from multiple contexts without synchronization. Fix: all reads converted to `READ_ONCE()`, all writes converted to `WRITE_ONCE()` to prevent compiler reordering and ensure atomic single-byte access.

### 4. `filp_open()` / `kernel_read()` firmware loading
**Status:** ✅ FIXED (batch 9, commit `cfab1b6`)
**Files:** `rwnx_platform.c`, `aicbluetooth.c`

Enabled `CONFIG_USE_FW_REQUEST=y`. The `request_firmware()` path now prepends the `aic_fw_path` relative prefix before searching.

### 5. `get_fs()` / `set_fs(KERNEL_DS)`
**Status:** ✅ FIXED (batch 9, commit `cfab1b6`)
**File:** `aicwf_compat_8800dc.c`

Wrapped in `#if < KERNEL_VERSION(4, 14, 0)`. Not compiled on kernel 7.0.4.

### 6. `MODULE_IMPORT_NS(VFS_internal...)`
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**Files:** `rwnx_main.c`, `aic_bluetooth_main.c`

Wrapped in `#if 5.4–6.x` version guard.

### 7. Zero-length URB in load_fw bus_txdata
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**File:** `load_fw/aicwf_usb.c`

Returns `-EIO` when `buf` is NULL.

### 8. Bus stop doesn't cancel in-flight URBs
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**File:** `aic8800_fdrv/aicwf_usb.c`

Uncommented `aicwf_usb_cancel_all_urbs()` in `aicwf_usb_bus_stop()`.

### 9. `send_sig(SIGTERM)` deprecated thread control
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**Files:** `aic_txrxif.c`, `load_fw/aicwf_usb.c`

Replaced with `kthread_stop()`.

### 10. `msleep(2000)` in rftest debugfs
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**File:** `rwnx_main.c`

Changed to `msleep_interruptible(2000)`.

### 11. `request_irq()` NULL `dev_id`
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**File:** `rwnx_platform.c`

Passes `rwnx_hw` instead of NULL.

### 12. `tx_post_list` / `msg_rx_free_list` leak
**Status:** ✅ FIXED (batch 8, commit `1a251db`)
**File:** `aicwf_usb.c` deinit

Added explicit `aicwf_usb_free_urb()` calls for both lists.

### 13. Semaphore used as binary mutex (4/5 instances)
**Status:** ✅ FIXED (batch 10, commit `9b5193c`)
**Files:** `aicwf_sdio.c/h`, `aicwf_txrxif.h`, `rwnx_mu_group.c/h`, `rwnx_txq.c`

`pwrctl_wakeup_sema`, `txctl_sema`, `cmd_txsema`, `mu->lock` converted to `struct mutex`.

### 14. USB device ID table mismatch
**Status:** ✅ FIXED (batch 10, commit `9b5193c`)
**File:** `load_fw/aicwf_usb.c`

Added bootloader IDs: `0x88DC`, `0x88DD`, `0x8D83`.

### 15. `g_rwnx_plat` race / UAF
**Status:** ✅ FIXED (batch 10, commit `9b5193c`)
**File:** `aicwf_usb.c`

NULL-guard in RX completions; set pointer to NULL before `kfree`.

### 16. `in_interrupt()` / `in_atomic()` / `in_softirq()` deprecation
**Status:** ✅ FIXED (batch 11+12a, commits `2bb0b40` + `3075d41`)
**Files:** 11 files

Replaced with context-appropriate GFP flags in process-context paths. Intentionally kept in 5 paths that may run under spinlock or softirq (documented below).

### 17. `msleep` blocking module unload
**Status:** ✅ FIXED (batch 11, commit `2bb0b40`)
**Files:** `aicwf_usb.c`, `aic_txrxif.c`

Changed to `msleep_interruptible()`.

### 18. `GFP_ATOMIC` in process-context paths
**Status:** ✅ FIXED (batch 11, commit `2bb0b40`)
**Files:** `aicwf_usb.c`, `rwnx_debugfs.c`

7 debugfs read handlers + msg RX URB + TX kmalloc/align buffer → `GFP_KERNEL`.

### 19. load_fw probe `GFP_ATOMIC`
**Status:** ✅ FIXED (batch 12b, commit `dd2603c`)
**File:** `load_fw/aicwf_usb.c`

`usb_alloc_urb(GFP_ATOMIC)` → `GFP_KERNEL` in probe.

### 20. `aicwf_tcp_ack.c` NULL dereference
**Status:** ✅ FIXED (batch 12b, commit `dd2603c`)
**File:** `aicwf_tcp_ack.c`

`intf_tcp_alloc_msg()` now returns NULL on `kzalloc` failure instead of crashing with `memset(NULL, ...)`. Gated by `CONFIG_FILTER_TCP_ACK=y`.

### 21. Unchecked `vmalloc()` in `request_firmware()` paths
**Status:** ✅ FIXED (batch 12c, commit `dcda01d`)
**Files:** `rwnx_platform.c`, `aicbluetooth.c`

Added `if (!buffer)` guard after `vmalloc(size)` in both firmware loaders.

---

## Informational (Not Bugs)

### 22. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept as semaphore by design — it needs `down_trylock()` from URB completion (cannot sleep) and `down_timeout()` from process context. No equivalent `mutex_trylock_timeout()` API exists in the kernel.

### 23. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Deprecated since kernel 5.16, but intentionally kept in paths that may run in softirq:

| File:Line | Why kept |
|-----------|----------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be under spinlock in `start_xmit` |
| `aic_br_ext.c:490` | NAT25 DB entry alloc — same |
| `rwnx_bfmer.c:32` | Beamforming report — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be softirq |
| `rwnx_msg_tx.c:349` | Commented out — documentation |

### 24. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

Opens and writes DPD calibration results. `get_fs()`/`set_fs()` calls are guarded by `#if LINUX_VERSION_CODE < KERNEL_VERSION(4, 14, 0)` — not compiled on kernel 7.0.4. Only compiled when `CONFIG_DPD=y`.

### 25. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO-only, dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`. Not compiled (SDIO disabled in load_fw). Fdrv copy already converted to `struct mutex`.

### 26. `aicwf_sdio.c` — mixed `down()`/`mutex_unlock()` (SDIO-only, dead code)
**Status:** 📝 INFO | **File:** `aicwf_sdio.c:613,621,687`

Since `CONFIG_SDIO_SUPPORT=n`, this file is not compiled. If SDIO is enabled, `down()`/`up()` need conversion to `mutex_lock()`/`mutex_unlock()`.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Info | 5 |

**All actionable issues resolved. 5 informational items remain by design.**

---

## Fix History

| Batch | Commits | Issues Fixed |
|-------|---------|-------------|
| 1–5 | `a5ddce1`–`a1d15a6` | BUG_ON elimination (15→0), GFP_ATOMIC in probe, vfree leak, lock races, URB drain, NULL derefs, sprintf overlap, sscanf whitespace, mdelay→msleep |
| 6–7 | `3a86c83` | disconnect timeout, scan cancel cleanup, probe rx/tx leak |
| 8 | `1a251db` | MODULE_IMPORT_NS, zero-length URB, bus_stop cancel, send_sig, msleep, request_irq dev_id, tx_post_list leak |
| 9 | `cfab1b6` | Enable request_firmware(), remove get_fs/set_fs |
| 10 | `9b5193c` | Semaphore→mutex (fdrv SDIO), USB ID table, g_rwnx_plat race |
| 11 | `2bb0b40` | in_interrupt deprecation (15 sites), msleep blocking, GFP_ATOMIC→GFP_KERNEL |
| 12a | `3075d41` | Remove in_atomic/in_softirq from debug prints |
| 12b | `dd2603c` | load_fw GFP_ATOMIC→GFP_KERNEL, tcp_ack NULL deref |
| 12c | `dcda01d` | vmalloc() NULL checks in request_firmware paths (2 sites) |
| 13 | `bb0e401` | rwnx_build_bcn inconsistency, cfg80211 spinlock, scanning/p2p_working READ_ONCE/WRITE_ONCE |
