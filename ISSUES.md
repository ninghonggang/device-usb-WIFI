# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `80f2a46` (batches 1–14 applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |

---

## Fixed Issues

### 1. `goto out_free_bus` before `dev_set_drvdata()` — NULL deref on chipmatch failure
**Status:** ✅ FIXED (batch 14, commit `80f2a46`)
**Severity:** CRITICAL | **File:** `aic8800_fdrv/aicwf_usb.c:2205`

`aicwf_usb_chipmatch()` failure jumped to `out_free_bus:` which called `aicwf_bus_deinit(dev)` → `bus->ops->stop(bus->dev)` with NULL `bus_if`. Fix: changed to `goto out_free` which skips bus deinit.

### 2. USB RX buffer leak on receive queue overflow (load_fw)
**Status:** ✅ FIXED (batch 14, commit `80f2a46`)
**Severity:** MEDIUM | **File:** `aic_load_fw/aicwf_usb.c:164-168`

On `aicwf_rxframe_enqueue()` failure (queue full), skb was freed but `aicwf_usb_rx_buf_put()` was never called, permanently draining the RX URB pool. Fix: add `aicwf_usb_rx_buf_put()` + `schedule_work()` before return.

### 3. USB MSG RX buffer leak on msg queue overflow (fdrv)
**Status:** ✅ FIXED (batch 14, commit `80f2a46`)
**Severity:** MEDIUM | **File:** `aic8800_fdrv/aicwf_usb.c:488-492`

Same pattern as #2 in `aicwf_usb_msg_rx_complete()` for `CONFIG_USB_MSG_IN_EP=y`. Fix: add `aicwf_usb_msg_rx_buf_put()` + `schedule_work()` before return.

### 4. Memory leak when CFM buf alloc succeeds but align_data fails
**Status:** ✅ FIXED (batch 14, commit `80f2a46`)
**Severity:** MEDIUM | **File:** `aic8800_fdrv/aicwf_usb.c:1551-1631`

When `need_cfm=true` and `CONFIG_USB_ALIGN_DATA=y`: `buf = kmalloc()` succeeded and was stored in `usb_buf->skb`, but `usb_align_data = kmalloc()` failed, returning usb_buf to tx_free_list without freeing `usb_buf->skb`. Fix: free `usb_buf->skb` and set to NULL before `goto flow_ctrl`.

### 5. Stack buffer overflow in userconfig parser
**Status:** ✅ FIXED (batch 14, commit `80f2a46`)
**Severity:** MEDIUM | **File:** `aic8800_fdrv/rwnx_platform.c:2173-2230`

`rwnx_plat_userconfig_parsing()` copied bytes into `command[64]` and `value[100]` using `char_counter` with no bounds check. Fix: add `if (char_counter < sizeof(buffer) - 1)` guards before all three write paths (PRINT, CMD, GET_VALUE).

### 6–26. (Batches 1–13)

All prior issues are also fixed. See Fix History below for the complete list.

---

## Informational (Not Bugs)

### 27. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept as semaphore by design — needs `down_trylock()` from URB completion (cannot sleep) and `down_timeout()` from process context. No equivalent mutex API exists.

### 28. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Deprecated since kernel 5.16, kept in paths that may run in softirq:

| File:Line | Why kept |
|-----------|----------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be under spinlock |
| `aic_br_ext.c:490` | NAT25 DB alloc — same |
| `rwnx_bfmer.c:32` | Beamforming report — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be softirq |
| `rwnx_msg_tx.c:349` | Commented out — documentation |

### 29. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

`get_fs()`/`set_fs()` guarded by `#if < KERNEL_VERSION(4, 14, 0)` — not compiled on kernel 7.0.4. Compiled only when `CONFIG_DPD=y`.

### 30. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`. Not compiled. Fdrv copy already `struct mutex`.

### 31. `aicwf_sdio.c` — mixed `down()`/`mutex_unlock()` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aicwf_sdio.c:613,621,687`

`CONFIG_SDIO_SUPPORT=n`, not compiled. If SDIO enabled, `down()`/`up()` → `mutex_lock()`/`mutex_unlock()`.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Info | 5 |

**All 26 actionable issues resolved. 5 informational items remain by design.**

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
| 13 | `bb0e401` | rwnx_build_bcn inconsistency, cfg80211_disconnected spinlock, scanning/p2p_working READ_ONCE/WRITE_ONCE |
| 14 | `80f2a46` | chipmatch goto NULL deref, RX/MSG RX buffer leaks, align_data memory leak, userconfig parser stack overflow |
