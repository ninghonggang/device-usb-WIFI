# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `3b9ee01` (batches 1–13 applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Critical

### 1. `goto out_free_bus` before `dev_set_drvdata()` — NULL deref on chipmatch failure
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_usb.c:2205`

When `aicwf_usb_chipmatch()` fails at line 2202, the code jumps to `out_free_bus:` (line 2279) which calls `aicwf_bus_deinit(dev)` → `aicwf_bus_stop(bus_if)` → `bus->ops->stop(bus->dev)`. But `bus_if` is NULL because `dev_set_drvdata(dev, bus_if)` hasn't executed yet (it's at line 2230). `bus->ops` dereferences NULL → kernel oops. Should jump to `out_free` instead.

---

## Medium

### 2. USB RX buffer leak on receive queue overflow (load_fw)
**Status:** ❌ OPEN

**File:** `aic_load_fw/aicwf_usb.c:164-168`

When `aicwf_rxframe_enqueue()` returns false (rx queue full), the function frees the skb and returns — but does **not** call `aicwf_usb_rx_buf_put(usb_dev, usb_buf)`. The `usb_buf` struct (containing a URB) is permanently removed from the free list. Over time this drains the RX URB pool. The fdrv equivalent at line 319-325 correctly returns the buffer.

### 3. USB MSG RX buffer leak on msg queue overflow (fdrv)
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_usb.c:488-492`

Same pattern as #2 but in `aicwf_usb_msg_rx_complete()` for the message endpoint path (`CONFIG_USB_MSG_IN_EP=y`). On queue overflow, skb is freed but `aicwf_usb_msg_rx_buf_put()` is never called, leaking a MSG RX buffer.

### 4. Memory leak when CFM buf alloc succeeds but align_data fails
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_usb.c:1551-1631`

When `need_cfm=true` and `CONFIG_USB_ALIGN_DATA=y`:
- `buf = kmalloc(...)` succeeds at line 1551, stored in `usb_buf->skb` (line 1576)
- `usb_align_data = kmalloc(...)` fails at line 1626
- `goto flow_ctrl` returns usb_buf to tx_free_list at line 1630
- But `usb_buf->skb` still points to the kmalloc'd `buf` — overwritten on next TX reuse without freeing

Trigger: rare (management frame TX under memory pressure).

### 5. Stack buffer overflow in userconfig parser
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/rwnx_platform.c:2173-2230`

`rwnx_plat_userconfig_parsing()` copies bytes into `command[64]` and `value[100]` using `char_counter` with **no bounds check**. A userconfig line with command name >63 chars or value >99 chars overflows the stack buffer. The userconfig file is typically trusted, but this is a code correctness issue.

---

## Informational (Not Bugs)

### 6. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept as semaphore by design — needs `down_trylock()` from URB completion (cannot sleep) and `down_timeout()` from process context. No equivalent mutex API exists.

### 7. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Deprecated since kernel 5.16, kept in paths that may run in softirq:

| File:Line | Why kept |
|-----------|----------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be under spinlock |
| `aic_br_ext.c:490` | NAT25 DB alloc — same |
| `rwnx_bfmer.c:32` | Beamforming report — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be softirq |
| `rwnx_msg_tx.c:349` | Commented out — documentation |

### 8. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

`get_fs()`/`set_fs()` guarded by `#if LINUX_VERSION_CODE < KERNEL_VERSION(4, 14, 0)` — not compiled on kernel 7.0.4. Compiled only when `CONFIG_DPD=y`.

### 9. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`. Not compiled. Fdrv copy already `struct mutex`.

### 10. `aicwf_sdio.c` — mixed `down()`/`mutex_unlock()` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aicwf_sdio.c:613,621,687`

`CONFIG_SDIO_SUPPORT=n`, not compiled. If SDIO enabled, `down()`/`up()` → `mutex_lock()`/`mutex_unlock()`.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 1 |
| High | 0 |
| Medium | 4 |
| Info | 5 |

**Most impactful:** Issue #1 (wrong goto label) will oops the kernel whenever an unsupported USB device PID is plugged in. The only guard is that the USB core only probes devices matching `aicwf_usb_id_table[]`, so the unsupported chip error path only fires if the ID table lists a device whose PID isn't handled in `aicwf_usb_chipmatch()`.

---

## Fix History

| Batch | Commits | Issues Fixed |
|-------|---------|-------------|
| 1–5 | `a5ddce1`–`a1d15a6` | BUG_ON elimination (15→0), GFP_ATOMIC in probe, vfree leak, lock races, URB drain, NULL derefs, sprintf overlap, sscanf whitespace, mdelay→msleep |
| 6–7 | `3a86c83` | disconnect timeout, scan cancel cleanup, probe rx/tx leak |
| 8 | `1a251db` | MODULE_IMPORT_NS, zero-length URB, bus_stop cancel, send_sig, msleep, request_irq dev_id, tx_post_list leak |
| 9 | `cfab1b6` | Enable request_firmware(), remove get_fs/set_fs |
| 10 | `9b5193c` | Semaphore→mutex (fdrv SDIO), USB ID table, g_rwnx_plat race |
| 11 | `2bb0b40` | in_interrupt deprecation (15 sites), msleep, GFP_ATOMIC→GFP_KERNEL |
| 12a | `3075d41` | Remove in_atomic/in_softirq from debug prints |
| 12b | `dd2603c` | load_fw GFP_ATOMIC→GFP_KERNEL, tcp_ack NULL deref |
| 12c | `dcda01d` | vmalloc() NULL checks in request_firmware paths (2 sites) |
| 13 | `bb0e401` | rwnx_build_bcn state inconsistency, cfg80211_disconnected spinlock, scanning/p2p_working READ_ONCE/WRITE_ONCE |
