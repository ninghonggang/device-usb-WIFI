# AIC8800 Driver — Issues and Risks

> Audited: 2026-05-23 | Commit: `dcda01d` (batches 6–12c applied)

---

## Legend

| Status | Meaning |
|--------|---------|
| ✅ **FIXED** | Resolved, compile-tested on kernel 7.0.4 |
| 📝 **INFO** | Intentional design, dead code, or not a bug |
| ❌ **OPEN** | Active issue needing attention |

---

## Critical

### 1. `vmalloc()` result unchecked — will NULL-deref on OOM
**Status:** ❌ OPEN

**File:** `aic8800_fdrv/rwnx_platform.c:338-340`

```c
buffer = vmalloc(size);
memset(buffer, 0, size);   // ← crashes if vmalloc returns NULL
memcpy(buffer, dst, size);
```

Called from `rwnx_plat_bin_fw_upload()` in the active `request_firmware()` path (`CONFIG_USE_FW_REQUEST=y`). If `vmalloc` fails under memory pressure, the kernel oopses on `memset(NULL, ...)`.

### 2. `vmalloc()` result unchecked in BT firmware loader
**Status:** ❌ OPEN

**File:** `aic_load_fw/aicbluetooth.c:242-244`

```c
buffer = vmalloc(size);
memset(buffer, 0, size);   // ← same NULL-deref
memcpy(buffer, dst, size);
```

Same pattern as above, in the `aic_load_firmware()` function using `request_firmware()` path. Oops on OOM.

---

## High

### 3. `filp_open()` for DPD calibration write
**Status:** 📝 INFO

**File:** `aic8800_fdrv/aicwf_compat_8800dc.c:2598`

Uses `filp_open(path, O_RDWR | O_CREAT, 0644)` to persist DPD calibration results. `get_fs()`/`set_fs()` calls are guarded by `#if LINUX_VERSION_CODE < KERNEL_VERSION(4, 14, 0)` and not compiled on kernel 7.0.4. `request_firmware()` is read-only, so a file write requires this path. Compiled only when `CONFIG_DPD=y`.

Note: `filp_open()` also exists in `rwnx_platform.c:382,588` and `aicbluetooth.c:305`, but these are in the `#else` branch of `CONFIG_USE_FW_REQUEST` which is `=y` — dead code, not compiled.

### 4. `aicwf_deinit_sem` uses `struct semaphore`
**Status:** 📝 INFO

**File:** `rwnx_main.c:526`

Kept as semaphore because it needs `down_trylock()` from URB completion (cannot sleep) and `down_timeout()` from process context. No `mutex_trylock_timeout()` exists in the kernel API. Functionally correct and justified.

### 5. `in_interrupt()` / `in_softirq()` — 5 remaining sites
**Status:** 📝 INFO

Intentionally kept in paths that may run in softirq:

| File:Line | Why kept |
|-----------|----------|
| `rwnx_tx.c:1143` | NAT25 `skb_copy` — may be under spinlock in `start_xmit` |
| `aic_br_ext.c:490` | NAT25 DB alloc — same reason |
| `rwnx_bfmer.c:32` | Beamforming report — RX path may be softirq |
| `aicbluetooth_cmds.c:275` | BT command alloc — may be softirq |
| `rwnx_msg_tx.c:349` | Commented out — documentation only |

All other ~15 sites were converted (batches 11, 12a).

---

## Medium

### 6. `aic_load_fw/aic_txrxif.h` — `struct semaphore` when SDIO enabled
**Status:** 📝 INFO

**File:** `aic_load_fw/aic_txrxif.h:97,104`

These are behind `#ifdef AICWF_SDIO_SUPPORT`. The load_fw module does not define this flag, so this code is not compiled. The fdrv copy of `aicwf_txrxif.h:126,133` was properly converted to `struct mutex` in batch 10. If SDIO is ever enabled for load_fw, these need conversion.

### 7. `aicwf_sdio.c` — `down()`/`up()` on `struct mutex` when SDIO enabled
**Status:** 📝 INFO

**File:** `aicwf_sdio.c:613,621,687`

Mixes `down()` (semaphore API) and `mutex_unlock()` on the same fields. Since `CONFIG_SDIO_SUPPORT=n`, this file is not compiled. If SDIO is ever enabled, these need fixing: `down()` → `mutex_lock()`, `up()` → `mutex_unlock()`.

---

## Low

*None.*

---

## Summary

| Severity | Total | Open | Info |
|----------|-------|------|------|
| Critical | 2 | 2 | 0 |
| High | 3 | 0 | 3 |
| Medium | 2 | 0 | 2 |
| Low | 0 | 0 | 0 |
| **Total** | **7** | **2** | **5** |

---

## Open Issues

| # | Severity | File:Line | Description |
|---|----------|-----------|-------------|
| 1 | **CRITICAL** | `rwnx_platform.c:338` | `vmalloc()` not checked before `memset(buffer, 0, size)` |
| 2 | **CRITICAL** | `aicbluetooth.c:242` | `vmalloc()` not checked before `memset(buffer, 0, size)` |

---

## Fix History

| Batch | Commits | Issues Fixed |
|-------|---------|-------------|
| 1–5 | `a5ddce1`–`a1d15a6` | BUG_ON elimination, GFP_ATOMIC in probe, vfree leak, lock races, URB drain, NULL derefs, sprintf overlap, sscanf whitespace, mdelay→msleep |
| 6–7 | `3a86c83` | disconnect timeout, scan cancel cleanup, probe rx/tx leak |
| 8 | `1a251db` | MODULE_IMPORT_NS, zero-length URB, bus_stop cancel, send_sig, msleep, request_irq dev_id, tx_post_list leak |
| 9 | `cfab1b6` | Enable request_firmware(), remove get_fs/set_fs |
| 10 | `9b5193c` | Semaphore→mutex (fdrv SDIO), USB ID table, g_rwnx_plat race |
| 11 | `2bb0b40` | in_interrupt deprecation (15 sites), msleep blocking, GFP_ATOMIC→GFP_KERNEL |
| 12a | `3075d41` | Remove in_atomic/in_softirq from debug prints |
| 12b | `dd2603c` | load_fw GFP_ATOMIC→GFP_KERNEL, tcp_ack NULL deref fix |
| 12c | `dcda01d` | Unchecked vmalloc() in request_firmware() paths (rwnx_platform.c + aicbluetooth.c) |
