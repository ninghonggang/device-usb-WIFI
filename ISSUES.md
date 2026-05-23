# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `eb57281` (batches 1–12c applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Open Issues

### 1. `rwnx_build_bcn()` — bcn in inconsistent state on tail alloc failure
**Severity:** MEDIUM | **File:** `rwnx_main.c:853-864`

When `new->head` and `new->tail` are both provided and head allocation succeeds but tail allocation fails:
1. Old `bcn->head` is freed, `bcn->head` updated to new head (line 849)
2. Old `bcn->tail` is freed at line 860
3. Tail allocation fails, function returns NULL at line 857
4. `bcn->tail` remains a dangling pointer (freed but not nulled), and `bcn->tail_len` is stale

If the caller attempts cleanup via `rwnx_del_bcn()`, the freed `bcn->tail` is double-freed. The new `bcn->head` is leaked. Trigger is rare (head kmalloc succeeds but tail kmalloc fails under memory pressure).

### 2. `cfg80211_disconnected()` called under `cb_lock` spinlock
**Severity:** MEDIUM | **File:** `rwnx_main.c:1511-1520`

```c
spin_lock_bh(&rwnx_hw->cb_lock);
...
cfg80211_disconnected(dev, WLAN_REASON_DEAUTH_LEAVING,
                      NULL, 0, true, GFP_ATOMIC);
```

`cfg80211_disconnected()` may internally acquire the wdev mutex or wiphy lock. Holding a driver spinlock while calling into the cfg80211 subsystem creates a potential lock ordering inversion. On kernels >= 6.x with the new wiphy locking model, this risk is elevated.

### 3. `scanning` / `p2p_working` — global booleans without synchronization
**Severity:** MEDIUM | **File:** `rwnx_msg_tx.c:2790-2791`, `rwnx_main.c:1425-1431`

```c
uint8_t scanning = 0;
uint8_t p2p_working = 0;
```

Plain globals read and written from multiple contexts (netdev operations, timer callbacks, RX thread) without any lock, memory barrier, or `READ_ONCE`/`WRITE_ONCE`. Can cause torn reads or stale values for scan/P2P state tracking.

---

## Informational (Not Bugs)

### 4. `aicwf_deinit_sem` — `struct semaphore`
**Status:** 📝 INFO | **File:** `rwnx_main.c:526`

Kept as semaphore by design — it needs `down_trylock()` from URB completion (cannot sleep) and `down_timeout()` from process context. No equivalent `mutex_trylock_timeout()` API exists in the kernel.

### 5. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Deprecated since kernel 5.16, but intentionally kept in paths that may run in softirq:

| File:Line | Why kept |
|-----------|----------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be under spinlock in `start_xmit` |
| `aic_br_ext.c:490` | NAT25 DB entry alloc — same |
| `rwnx_bfmer.c:32` | Beamforming report — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be softirq |
| `rwnx_msg_tx.c:349` | Commented out — documentation |

### 6. `filp_open()` for DPD calibration write
**Status:** 📝 INFO | **File:** `aicwf_compat_8800dc.c:2598`

Opens and writes DPD calibration results. `get_fs()`/`set_fs()` calls are guarded by `#if LINUX_VERSION_CODE < KERNEL_VERSION(4, 14, 0)` — not compiled on kernel 7.0.4. Only compiled when `CONFIG_DPD=y`.

### 7. `aic_load_fw/aic_txrxif.h` — `struct semaphore` (SDIO-only, dead code)
**Status:** 📝 INFO | **File:** `aic_load_fw/aic_txrxif.h:97,104`

Behind `#ifdef AICWF_SDIO_SUPPORT`. Not compiled (SDIO disabled in load_fw). Fdrv copy already converted to `struct mutex`.

### 8. `aicwf_sdio.c` — mixed `down()`/`mutex_unlock()` (SDIO-only, dead code)
**Status:** 📝 INFO | **File:** `aicwf_sdio.c:613,621,687`

Since `CONFIG_SDIO_SUPPORT=n`, this file is not compiled. If SDIO is enabled, `down()`/`up()` need conversion to `mutex_lock()`/`mutex_unlock()`.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 3 (open) |
| Info | 5 |

All 3 open issues are medium severity. None cause crashes or data corruption in normal operation. The `rwnx_build_bcn` inconsistency only triggers on a rare double-allocation failure. The `cfg80211_disconnected` spinlock risk exists but hasn't caused deadlocks in practice. The `scanning`/`p2p_working` race is a correctness concern but affects only scan/P2P state transitions.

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
