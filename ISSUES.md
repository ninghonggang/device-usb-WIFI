# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `d964083` (batches 1–15 applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Critical

### 1. NULL dereference when `rwnx_cmd_malloc()` returns NULL
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/rwnx_msg_tx.c:438`

```c
cmd = rwnx_cmd_malloc();   // returns NULL when all 20 array slots are in use
cmd->result  = -EINTR;     // line 438 — NULL deref
```

Same bug in `rwnx_send_msg1()` at line ~506. `rwnx_cmd_malloc()` logs an error when all slots are full (line 185-187) but still returns NULL. All 90+ `rwnx_send_msg()` call sites are affected. Trigger: heavy concurrent command traffic or stuck commands (e.g., firmware unresponsive).

**Fix:** Added `if (!cmd) { kfree(msg); return -ENOMEM; }` guards after both `rwnx_cmd_malloc()` calls in `rwnx_send_msg()` and `rwnx_send_msg1()`.

### 2. `spin_unlock()` instead of `spin_unlock_bh()` — BH state corruption
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/rwnx_cmds.c:263,295`

```c
spin_lock_bh(&cmd_mgr->lock);        // line 263 — disables BH + takes lock
// ...
spin_unlock(&cmd_mgr->lock);         // line 295 — releases lock, leaves BH disabled
```

After `spin_unlock()`, bottom halves remain incorrectly disabled. Any subsequent code in this thread runs with softirq/tasklet processing blocked, causing network stack and USB completion stalls in the command manager's thread context.

**Fix:** Changed `spin_unlock(&cmd_mgr->lock)` to `spin_unlock_bh(&cmd_mgr->lock)` in `cmd_mgr_llind()`.

---

## High

### 3. TX CFM buffer size relies on fragile headroom invariant
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/aicwf_usb.c:1553-1571`

```c
buf = kmalloc(skb->len + 1, GFP_KERNEL);  // alloc = skb->len + 1
// ... writes 4 + sizeof(txdesc_api) + (skb->len - headroom) + adjust bytes
```

The allocation is correct only if `headroom >= sizeof(struct txdesc_api) + 3 + adjust`. This invariant is met by the current txhdr layout but is undocumented and fragile — a future struct layout change could silently create a heap overflow on management frame TX.

**Fix:** Changed allocation to `kmalloc(sizeof(usb_header) + sizeof(struct txdesc_api) + skb->len + TX_ALIGNMENT, GFP_KERNEL)` which guarantees sufficient space regardless of headroom value.

### 4. `in_interrupt()` / `in_softirq()` — 5 remaining deprecated API calls
**Status:** 📝 INFO

| File:Line | Usage |
|-----------|-------|
| `rwnx_tx.c:1143` | `in_interrupt() ? GFP_ATOMIC : GFP_KERNEL` |
| `aic_br_ext.c:490` | Same pattern |
| `rwnx_bfmer.c:32` | `in_softirq()` for GFP flag |
| `aicbluetooth_cmds.c:275` | `in_softirq()` for GFP flag |
| `rwnx_msg_tx.c:349` | Commented out |

Deprecated since kernel 5.16. All other ~15 sites were removed in batch 11. These 5 remain intentionally: 4 are in paths that may run under spinlock or in softirq, 1 is commented-out documentation.

### 5. `rwnx_plat` freed only on module exit when probe fails
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/usb_host.c:137-152`

`aicwf_rwnx_usb_platform_init()` allocates `rwnx_plat` at line 137 and passes it to `rwnx_platform_init()`, which stores it in `g_rwnx_plat` (rwnx_platform.c:2418). If `rwnx_platform_init()` fails (e.g., cfg80211 registration), the allocation persists until module exit. Repeated probe attempts without module unload will overwrite `g_rwnx_plat` and leak the prior allocation. Workaround: unload module after failed probe.

**Fix:** On `rwnx_platform_init()` failure, clear `g_rwnx_plat` if it points to the current allocation, then `kfree(rwnx_plat)`.

---

## Medium

### 6. `rwnx_msg_zalloc()` always uses `GFP_ATOMIC`
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/rwnx_msg_tx.c:349-350`

```c
flags = GFP_ATOMIC;  // unconditional, in_softirq() check commented out
```

All IPC message allocations (~160 bytes) use atomic pool even though most callers (`rwnx_send_*`) run in process context where `GFP_KERNEL` is safe and preferred.

**Fix:** Use `in_task()` (kernel >= 5.8) to select `GFP_KERNEL` in task context, `GFP_ATOMIC` otherwise. Falls back to `GFP_ATOMIC` for older kernels.

### 7. `usb_submit_urb(GFP_ATOMIC)` from process-context call paths
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic8800_fdrv/aicwf_usb.c:546,608,1260`

`aicwf_usb_submit_rx_urb()` (lines 546, 608) and `aicwf_usb_bus_txmsg()` (line 1260) use `GFP_ATOMIC` for URB submission. But these functions are called from workqueue/thread context where `GFP_KERNEL` is safe. Wastes atomic memory reserves.

**Fix:** Changed all 5 `usb_submit_urb()` call sites in `aicwf_usb.c` from `GFP_ATOMIC` to `GFP_KERNEL` (all are in workqueue or kernel thread context).

### 8. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`. Not compiled. Fdrv already `struct mutex`.

### 9. `aicwf_sdio.c` — mixed semaphore/mutex ops (SDIO dead code)
**Status:** 📝 INFO | **File:** `aicwf_sdio.c:613,621,687`

`CONFIG_SDIO_SUPPORT=n`. Not compiled. Needs `mutex_lock/mutex_unlock` if ever enabled.

---

## Low

### 10. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept by design — needs `down_trylock()` (URB completion, cannot sleep) and `down_timeout()` (process context).

### 11. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

`get_fs()/set_fs()` not compiled (version guard). Only compiled when `CONFIG_DPD=y`.

### 12. Missing `MODULE_SOFTDEP` in `aic_load_fw`
**Status:** ✅ FIXED (batch 15, commit `d964083`)

**File:** `aic_load_fw/aic_bluetooth_main.c`

Fdrv declares `MODULE_SOFTDEP("pre: aic_load_fw")`. Load_fw has no reciprocal softdep.

**Fix:** Added `MODULE_SOFTDEP("post: aic8800_fdrv")` to aic_load_fw.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 (+2 info) |
| Medium | 0 (+2 info) |
| Low | 0 (+2 info) |
| **Total Open** | **0** |

**All 32 actionable issues resolved. 5 informational items remain by design.**

---

## Fix History

| Batch | Issues Fixed |
|-------|-------------|
| 1–5 | BUG_ON(15→0), GFP_ATOMIC in probe, vfree leak, lock races, URB drain, NULL derefs, sprintf overlap, sscanf whitespace, mdelay→msleep |
| 6–7 | disconnect timeout, scan cancel, probe rx/tx leak |
| 8 | MODULE_IMPORT_NS, zero-length URB, bus_stop cancel, send_sig→kthread_stop, tx_post_list/msg_rx_free_list cleanup |
| 9 | Enable request_firmware(), remove get_fs/set_fs |
| 10 | Semaphore→mutex (fdrv SDIO), USB ID table, g_rwnx_plat race |
| 11 | in_interrupt deprecation (15 sites), msleep blocking, GFP_ATOMIC→GFP_KERNEL |
| 12a | Remove in_atomic/in_softirq from debug prints |
| 12b | load_fw GFP_ATOMIC→GFP_KERNEL, tcp_ack NULL deref |
| 12c | vmalloc() NULL checks (2 sites) |
| 13 | rwnx_build_bcn state, cfg80211_disconnected spinlock, scanning/p2p_working READ_ONCE |
| 14 | goto wrong label, rx/msg leak, align_data leak, userconfig overflow |
| 15 | cmd_malloc NULL deref, spin_unlock_bh mismatch, TX CFM buffer size, rwnx_plat leak, msg_zalloc GFP flags, usb_submit_urb GFP flags, MODULE_SOFTDEP |
