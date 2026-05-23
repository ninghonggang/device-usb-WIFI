# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Last updated: 2026-05-23
> Base commit: `a1d15a6` | Fix batches 6–12a applied

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design choice or dead code, not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Critical

*None.* All previously reported critical issues are resolved.

---

## High

### 1. `filp_open()` in DPD calibration write path
**Status:** 📝 INFO

**File:** `aic8800_fdrv/aicwf_compat_8800dc.c:2598`

Uses `filp_open(path, O_RDWR | O_CREAT, 0644)` to save DPD calibration results to disk. `request_firmware()` is read-only, so a kernel file write is inherently required for calibration persistence. `get_fs()/set_fs()` calls are already guarded by `#if LINUX_VERSION_CODE < KERNEL_VERSION(4, 14, 0)` and are not compiled on kernel 7.0.4.

Note: `filp_open()` is also present in `rwnx_platform.c:382,588` and `aicbluetooth.c:305`, but these are behind `#ifndef CONFIG_USE_FW_REQUEST` which is not compiled (both Makefiles now have `CONFIG_USE_FW_REQUEST = y`).

### 2. `aicwf_deinit_sem` remains as `struct semaphore`
**Status:** 📝 INFO

**File:** `rwnx_main.c:526`

Kept intentionally. It needs both `down_trylock()` (called from USB URB completion in softirq context — cannot sleep) and `down_timeout()` (called from process context with timeout). No `mutex_trylock_timeout()` API exists in the kernel. The semaphore usage here is correct and justified.

### 3. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Intentionally kept in paths that may legitimately run in softirq context:

| File:Line | Reason |
|-----------|--------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be called from `start_xmit` (spinlock) |
| `aic_br_ext.c:490` | NAT25 DB entry alloc — same reason |
| `rwnx_bfmer.c:32` | Beamforming report alloc — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be in softirq |
| `rwnx_msg_tx.c:349` | Commented out — preserved for documentation |

All other ~15 sites were converted to unconditional `GFP_KERNEL` (proven process-context paths) or replaced with `netif_rx_ni()`.

### 4. USB ID table — remaining asymmetry
**Status:** 📝 INFO

`aic_load_fw` table now includes DC, DW, D83 bootloader PIDs (batch 10). The fdrv table includes these plus TP-Link 0x2357:0x014E (Wi-Fi mode PID). TP-Link bootloader is `0xA69C:0x8D80` (already in load_fw). This is correct: load_fw matches bootloader PIDs, fdrv matches Wi-Fi mode PIDs.

---

## Medium

### 5. `aicwf_sdio.c` uses `down()`/`up()` on `struct mutex` — dead code (SDIO disabled)
**Status:** 📝 INFO

**File:** `aicwf_sdio.c:613,621,687`

Lines 613 (`down()`), 621 (`mutex_unlock()`), and 687 (`up()`) mix semaphore and mutex operations on the same fields. However, `CONFIG_SDIO_SUPPORT = n` in the Makefile, so `aicwf_sdio.c` is not compiled. If SDIO is ever enabled, this code would need to be fixed:
- `down()` → `mutex_lock()`
- `up()` → `mutex_unlock()`

### 6. `aic_load_fw/aic_txrxif.h` still has `struct semaphore` — dead code (SDIO disabled)
**Status:** 📝 INFO

**File:** `aic_load_fw/aic_txrxif.h:97,104`

These are behind `#ifdef AICWF_SDIO_SUPPORT` and the load_fw module does not define this flag. The fdrv copy of `aicwf_txrxif.h` was properly converted to `struct mutex` at lines 126,133.

### 7. `usb_alloc_urb(GFP_ATOMIC)` in load_fw probe (process context)
**Status:** ❌ OPEN

**File:** `aic_load_fw/aicwf_usb.c:716`

`aicwf_usb_init()` is called from `aicwf_usb_probe()` (process context). Uses `usb_alloc_urb(0, GFP_ATOMIC)` unnecessarily. Should be `GFP_KERNEL`.

### 8. `aicwf_tcp_ack.c` `kzalloc(..., GFP_ATOMIC)` — review needed
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_tcp_ack.c:10`

TCP ACK filter helper allocates with `GFP_ATOMIC`. The call path needs review to determine if this can be `GFP_KERNEL`.

---

## Low

### 9. Multiple `usb_submit_urb(..., GFP_ATOMIC)` calls remain
**Status:** 📝 INFO

~15 sites in `aicwf_usb.c` (both modules). URB submission `GFP_ATOMIC` is correct — USB completion callbacks run in softirq context, and `usb_submit_urb()` may be called from those contexts. No change needed.

### 10. `cfg80211_*()` callbacks use `GFP_ATOMIC` throughout `rwnx_msg_rx.c`
**Status:** 📝 INFO

~20 call sites. These run in the message RX dispatch path which operates in softirq/tasklet context. `GFP_ATOMIC` is correct.

### 11. `rwnx_msg_tx.c:350` `flags = GFP_ATOMIC` for command allocation
**Status:** 📝 INFO

`rwnx_msg_zalloc()` can be called from both process context (with `reqcfm`) and softirq context. Using `GFP_ATOMIC` is the safe choice. A per-call-site flag could optimize some allocations but adds complexity.

---

## Summary

| Severity | Total | Fixed | Info | Open |
|----------|-------|-------|------|------|
| Critical | 5 | 5 | 0 | 0 |
| High | 5 | 5 | 0 | 0 |
| Medium | 1 | 0 | 0 | 1 |
| Low | 0 | 0 | 0 | 0 |
| Info/Design | 6 | — | 6 | — |
| **Total** | **17** | **10** | **6** | **1** |

---

## Open Issues

| # | Severity | File:Line | Description |
|---|----------|-----------|-------------|
| 1 | **Medium** | `aic_load_fw/aicwf_usb.c:716` | `usb_alloc_urb(GFP_ATOMIC)` in probe — should be `GFP_KERNEL` |
| 2 | **Medium** | `aic8800_fdrv/aicwf_tcp_ack.c:10` | `kzalloc(GFP_ATOMIC)` in TCP ACK — review if `GFP_KERNEL` is safe |

---

## Commit Reference

| Commit | Batch | Description |
|--------|-------|-------------|
| `1a251db` | 8 | MODULE_IMPORT_NS guards, zero-length URB, bus_stop cancel URB, send_sig→kthread_stop, msleep_interruptible, request_irq dev_id, tx_post_list/msg_rx_free_list cleanup |
| `cfab1b6` | 9 | Enable `CONFIG_USE_FW_REQUEST=y`, remove `get_fs/set_fs` |
| `9b5193c` | 10 | Semaphore→mutex (SDIO/fdrv), USB ID table, `g_rwnx_plat` race |
| `2bb0b40` | 11 | `in_interrupt()` deprecation, `msleep` blocking, `GFP_ATOMIC` fixes |
| `3075d41` | 12a | Remove remaining `in_atomic/in_softirq` from debug prints |
| `dd2603c` | 12b | load_fw probe `GFP_ATOMIC` → `GFP_KERNEL`; `aicwf_tcp_ack.c` NULL deref fix |
