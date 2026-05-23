# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `ff28174` (batches 1–15 applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Critical

### 1. Double-free of `rx_priv` in probe error path
**Status:** ❌ OPEN — **regression from batch 7 fix**

**Files:** `aicwf_txrxif.c:256-257,1102` + `aicwf_usb.c:2279-2283`

The probe error label `out_free_bus:` calls both:
```c
aicwf_bus_deinit(dev);                          // line 2280 → calls aicwf_rx_deinit(usb->rx_priv) → kfree(rx_priv)
if (usb_dev->rx_priv) {                         // dangling pointer, still non-NULL
    aicwf_rx_deinit(usb_dev->rx_priv);          // line 2282 — DOUBLE FREE
```

`aicwf_rx_deinit()` frees `rx_priv` at line 1102 but only NULLs its local copy — `usb_dev->rx_priv` still points to freed memory. The `if` check at line 2281 passes (dangling non-NULL), causing a second `kfree()` on already-freed memory. Affects probe error paths 2–5 (tx_init, bus_init, bus_start, platform_init failures).

---

## High

### 2. `kfree()` called on real `sk_buff` in align_data error path
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_usb.c:1632-1633`

```c
#ifdef CONFIG_USB_ALIGN_DATA
    if (!usb_buf->usb_align_data) {
        if (usb_buf->skb) {
            kfree((void *)usb_buf->skb);    // BUG when need_cfm=false
```

When `need_cfm=false`, `usb_buf->skb` points to a real `struct sk_buff *` (set at line 1600), not a kmalloc'd buffer. Calling `kfree()` on an skb corrupts the slab cache. Should use `dev_kfree_skb_any()`. Trigger: `CONFIG_USB_ALIGN_DATA=y` (currently enabled) + align_data kmalloc fails + non-management frame TX.

### 3. `aicwf_bus_init()` — thread-state polling with no timeout
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/aicwf_txrxif.c:111-113`

After creating `busrx_thread`, the code reads `busrx_thread->state` directly without any timeout. If the thread takes longer than expected to reach `TASK_INTERRUPTIBLE`, this loops forever, blocking probe indefinitely.

### 4. `rwnx_cmd_mgr_init()` — no error returned on workqueue creation failure
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/rwnx_cmds.c:485-488`

```c
cmd_mgr->cmd_wq = create_singlethread_workqueue("cmd_wq");
if (!cmd_mgr->cmd_wq) {
    txrx_err("insufficient memory to create cmd workqueue.\n");
    return;   // void function — caller never knows about the failure
}
```

`queue_work(NULL, ...)` later produces a WARN splat and silently drops all commands. Should signal the error to the caller.

---

## Medium

### 5. `in_softirq()` deprecated API — 2 remaining compiled sites
**Status:** ❌ OPEN

**Files:** `aic_load_fw/aicbluetooth_cmds.c:275`, `aic8800_fdrv/rwnx_bfmer.c:32`

Used to select `GFP_ATOMIC` vs `GFP_KERNEL`. Deprecated since kernel 5.16. The BT command path always runs in process context; the beamforming path may run in softirq — should use explicit context flags.

### 6. `in_interrupt()` deprecated API — 2 remaining compiled sites
**Status:** ❌ OPEN

**Files:** `aic8800_fdrv/rwnx_tx.c:1143`, `aic8800_fdrv/aic_br_ext.c:490`

Used for GFP selection in NAT25 code paths. Deprecated since kernel 5.16.

### 7. `aicwf_txrxif.c:94,96` — `in_interrupt()` in `aicwf_bus_init()`
**Status:** ❌ OPEN

**Files:** `aic8800_fdrv/aicwf_txrxif.c:94,96`, `aic_load_fw/aic_txrxif.c:41,43`

Always called from probe (process context). Should use `GFP_KERNEL` unconditionally.

### 8. Load_fw probe: `vfree(tx_buf/rx_buf)` missing in error path
**Status:** ❌ OPEN

**File:** `aic_load_fw/aicwf_usb.c:1698-1702`

The `out_free:` label frees `usb_dev` but does not `vfree(usb_dev->usb_tx_buf)` or `vfree(usb_dev->usb_rx_buf)` allocated earlier in probe.

---

## Low

### 9. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept by design: needs `down_trylock()` from URB completion + `down_timeout()` from process context.

### 10. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

`get_fs()/set_fs()` guarded by version check — not compiled on 7.0.4. Only compiled when `CONFIG_DPD=y`.

### 11. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`, not compiled. Fdrv copy already `struct mutex`.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 1 |
| High | 3 |
| Medium | 4 |
| Low/Info | 3 |
| **Total Open** | **8** |

**Most impactful:** Issue #1 (double-free) will corrupt the slab allocator when probe fails. Introduced as a regression from batch 7 (the fix that added explicit `aicwf_rx_deinit` to `out_free_bus` without realizing `aicwf_bus_deinit` already frees it). Fix: remove the redundant `aicwf_rx_deinit/aicwf_tx_deinit` calls from `out_free_bus`, or have `aicwf_bus_deinit` NULL the `rx_priv` pointer.

---

## Fix History

| Batch | Issues Fixed |
|-------|-------------|
| 1–5 | BUG_ON(15→0), GFP_ATOMIC in probe, vfree leak, lock races, URB drain, NULL derefs, sprintf, sscanf, mdelay→msleep |
| 6–7 | disconnect timeout, scan cancel, probe rx/tx leak |
| 8 | MODULE_IMPORT_NS, zero-length URB, bus_stop cancel, send_sig→kthread_stop, tx_post_list leak |
| 9 | Enable request_firmware(), remove get_fs/set_fs |
| 10 | Semaphore→mutex (fdrv SDIO), USB ID table, g_rwnx_plat race |
| 11 | in_interrupt deprecation (15 sites), msleep blocking, GFP_ATOMIC→GFP_KERNEL |
| 12a | Remove in_atomic/in_softirq debug prints |
| 12b | load_fw GFP_ATOMIC, tcp_ack NULL deref |
| 12c | vmalloc() NULL checks (2 sites) |
| 13 | rwnx_build_bcn state, cfg80211_disconnected spinlock, scanning/p2p_working READ_ONCE |
| 14 | goto wrong label, rx/msg buffer leak, align_data leak, userconfig overflow |
| 15 | rwnx_cmd_malloc NULL check, spin_unlock_bh fix, TX cfm buffer sizing, GFP_ATOMIC→GFP_KERNEL (urb submit), rwnx_plat probe cleanup, MODULE_SOFTDEP |
