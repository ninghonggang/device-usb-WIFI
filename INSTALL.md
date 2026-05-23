# AIC8800 USB Wi-Fi 适配器安装指南

> **适用设备**: TP-Link TL-XDN7000 免驱版 V1.1 (AICSemi AIC8800D80)  
> **适用系统**: Fedora 43 / Linux 7.0.4+ (x86_64)  
> **最后更新**: 2026-05-23

---

## 快速开始

如果你已经拿到了这个项目仓库（包含源码和补丁），按以下步骤操作：

```bash
# 1. 确保内核开发包已安装
sudo dnf install kernel-devel-$(uname -r)

# 2. 编译两个驱动模块
cd linux_driver_sourcecode/aic8800_linux_drvier/drivers/aic8800/aic_load_fw
make clean && make

cd ../aic8800_fdrv
make clean && make

# 3. 安装固件、udev 规则、驱动模块到系统
sudo cp -r ../../../fw/aic8800D80 /lib/firmware/
sudo cp ../../../tools/aic.rules /etc/udev/rules.d/
sudo make -C ../aic_load_fw install
sudo make -C ../aic8800_fdrv install
sudo depmod -a

# 4. ⚠️ 关键：删除会破坏自动 eject 的 quirk 文件（如果存在）
sudo rm -f /etc/modprobe.d/aic8800-quirks.conf

# 5. 确保启动时自动加载驱动
cat << 'EOF' | sudo tee /etc/modules-load.d/aic8800.conf
# AIC8800 Wi-Fi driver auto-load
cfg80211
aic_load_fw
aic8800_fdrv
EOF

# 6. 立即加载驱动（或重启后自动生效）
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv

# 7. 插入 USB 适配器，等待 ~3 秒
# 系统会自动：MSC 模式 → eject → Bootloader 模式 → 固件上传 → Wi-Fi 模式
```

---

## 验证是否成功

```bash
# 查看接口
ip link show | grep wlan

# 查看连接状态
iw dev wlan0 info
iw dev wlan0 link

# 扫描 Wi-Fi
sudo iw dev wlan0 scan | grep SSID
```

成功标志：
- `lsusb` 显示 `2357:014e TP-Link AIC 8800D80`
- `ip link` 出现 `wlan0`
- `iw dev wlan0 info` 显示 `type managed`

> **Fedora 注意**：`dmesg` 默认受 `kernel.dmesg_restrict` 保护，非 root 执行会报 `Operation not permitted`。请使用 `sudo dmesg` 或 `sudo journalctl -k` 查看内核日志。

---

## 已知陷阱（必读）

### 陷阱 1：aic8800-quirks.conf 会彻底破坏自动模式切换

某些教程或旧版本驱动会创建这个文件：
```bash
# /etc/modprobe.d/aic8800-quirks.conf
options usb-storage quirks=a69c:5721:i
```

**效果**：`usb-storage` 完全忽略设备 → 不生成块设备节点 → udev 规则无法触发 `eject` → 设备永远卡在 MSC 模式 (`a69c:5721`) → Wi-Fi 永远无法生效。

**解决**：
```bash
sudo rm -f /etc/modprobe.d/aic8800-quirks.conf
sudo modprobe -r usb_storage && sudo modprobe usb_storage
```

### 陷阱 2：驱动加载顺序不能颠倒

必须先加载 `aic_load_fw`，再加载 `aic8800_fdrv`。`aic8800_fdrv` 依赖 `aic_load_fw` 导出的符号，颠倒顺序会导致 `modprobe` 失败。

`modules-load.d` 文件中已经按正确顺序排列，不要调换。

### 陷阱 3：内核升级后需要重新编译

这是 out-of-tree 驱动，**不会随内核自动更新**。每次 `dnf upgrade` 升级内核后，必须重新编译：

```bash
cd linux_driver_sourcecode/aic8800_linux_drvier/drivers/aic8800/aic_load_fw
make clean && make && sudo make install

cd ../aic8800_fdrv
make clean && make && sudo make install

sudo depmod -a
```

### 陷阱 4：芯片匹配错误导致系统 hang（TP-Link D80）

如果 `insmod aic8800_fdrv.ko` 后终端逐渐冻结、`dmesg` 出现 endless `usb submit msg rx urb fail:-8`，说明 `aicwf_usb_chipmatch()` 将 `2357:014e` 错误映射到了 `PRODUCT_ID_AIC8800DW`。

D80 硬件没有 MSG IN endpoint，只有 D81 才会跳过 MSG IN EP 初始化。**确保源码中 TP-Link 分支映射到 D81**：

```c
// aic8800_fdrv/aicwf_usb.c
}else if(vid == USB_VENDOR_ID_TP && pid == USB_PRODUCT_ID_TP){
    usb_dev->chipid = PRODUCT_ID_AIC8800D81;   // ← 必须是 D81
    aicwf_usb_rx_aggr = true;
    return 0;
}
```

同时确保 `aic_load_fw` **不**包含 `2357:014e`（它只应匹配 bootloader PID：`0x8800`、`0x8801`、`0x8d80`、`0x8d81`）。

### 陷阱 5：内存压力时系统死锁（RX URB GFP_KERNEL）

代码审查发现 `aicwf_usb_submit_rx_urb` 在 URB 完成回调中使用了 `GFP_KERNEL` 分配 RX skb。URB 完成回调运行在中断上下文，`GFP_KERNEL` 在此上下文中是非法的，内存压力时会导致死锁。

**修复状态**：已在 commit `a5ddce1` 中修复，使用 `in_interrupt() ? GFP_ATOMIC : GFP_KERNEL`。如果你使用的是自定义修改版驱动，请确保 RX URB refill 路径不从中断上下文使用 `GFP_KERNEL`。

### 陷阱 6：scan 触发堆溢出

`cfg80211_scan_request` 在 kernel 7.0 中带有柔性数组成员 `channels[]`。驱动原代码 `kmalloc(sizeof(struct cfg80211_scan_request))` 未给 `channels[]` 分配空间，每次 scan 都会堆溢出。

**修复状态**：已在 commit `a5ddce1` 中修复。旧版本驱动在 scan 时可能触发随机崩溃。

---

## 系统配置持久性检查清单

重启前确认以下文件都存在且内容正确：

| 文件 | 预期内容 |
|------|----------|
| `/lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/aic_load_fw.ko` | 驱动模块 |
| `/lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/aic8800_fdrv.ko` | 驱动模块 |
| `/etc/modules-load.d/aic8800.conf` | `cfg80211` / `aic_load_fw` / `aic8800_fdrv` |
| `/etc/udev/rules.d/aic.rules` | `KERNEL=="sd*", ATTRS{idVendor}=="a69c", ATTRS{idProduct}=="5721", SYMLINK+="aicudisk", RUN+="/usr/bin/eject /dev/%k"` |
| `/lib/firmware/aic8800D80/fmacfw_8800d80_u02.bin` | 主固件 |
| `/lib/firmware/aic8800D80/fw_patch_8800d80_u02.bin` | 补丁固件 |
| `/lib/firmware/aic8800D80/aic_userconfig_8800d80.txt` | 用户配置 |
| **不存在** `/etc/modprobe.d/aic8800-quirks.conf` | 如果存在，必须删除 |

---

## 故障排查

### 插入后 `lsusb` 始终显示 `a69c:5721`，没有 `wlan0`

```bash
# 检查 1：quirks 文件是否存在
ls /etc/modprobe.d/aic8800-quirks.conf

# 检查 2：usb-storage 是否绑定了设备
dmesg | grep -i "usb-storage.*1-3.*detected"

# 检查 3：udev 规则是否触发
dmesg | grep -i "eject"

# 检查 4：驱动是否已加载
lsmod | grep aic
```

### `modprobe aic8800_fdrv` 失败，报符号未定义

说明 `aic_load_fw` 没有先加载，或者 `depmod` 数据库未更新：
```bash
sudo depmod -a
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

### 编译 `aic8800_fdrv` 时 `modpost` 报 undefined symbol

确保先完整编译 `aic_load_fw`，且 `aic_load_fw/Module.symvers` 存在：
```bash
cd drivers/aic8800/aic_load_fw
make clean && make

cd ../aic8800_fdrv
make clean && make
```

如果仍然失败，检查 `Makefile` 中是否有：
```makefile
KBUILD_EXTRA_SYMBOLS += $(src)/../aic_load_fw/Module.symvers
```

### 用着用着无法扫描 Wi-Fi（`iw dev wlan0 scan` 返回空）

**典型症状**：
- `dmesg` 中出现 `sub rx fail` 和 `cmd queue crashed`
- 驱动运行一段时间后扫描突然失效
- 重启驱动或重新插拔 USB 可暂时恢复

**根因**：RX URB 在 USB 暂时性错误后丢失，导致固件响应无法传回主机，命令队列崩溃。

**检查**：
```bash
# 查看是否有 cmd queue crashed
dmesg | grep -i "cmd queue crashed"

# 查看是否有 sub rx fail
dmesg | grep -i "sub rx fail"
```

**修复**：必须重新编译 `aic8800_fdrv` 并应用 RX URB 补丁（见源码 `aicwf_usb.c`）：
1. `aicwf_usb_rx_complete` 中 `urb->status < 0` 时调用 `schedule_work(&usb_dev->rx_urb_work)`
2. `aicwf_usb_rx_submit_all_urb` 中单个 URB 失败时 `continue` 而非 `return`
3. 添加 `fail_cnt` 防止所有 URB 都失败时死循环

补丁已包含在当前仓库中，重新编译安装即可：
```bash
cd drivers/aic8800/aic8800_fdrv
make clean && make
sudo make install
sudo depmod -a
sudo reboot
```

如果仍然失败，检查 `Makefile` 中是否有：
```makefile
KBUILD_EXTRA_SYMBOLS += $(src)/../aic_load_fw/Module.symvers
```

---

## 项目仓库中的关键 Commit

| Commit | 说明 |
|--------|------|
| `179659e` | 原始内核 7.0 兼容性补丁（cfg80211 API、timer API 等） |
| `ad2bb56` | 修复 `aic8800_fdrv` Makefile 编译问题（`KBUILD_EXTRA_SYMBOLS` + shell test bug） |
| `e9af79d` | 修复 RX URB 丢失 bug（workqueue 重新提交 + 单点失败 continue） |
| `e38c12a` | 添加 endpoint halt 自动恢复（`-EPIPE` → `usb_clear_halt`） |
| `9c3a545` | 从 `aic_load_fw` 移除 TP-Link Wi-Fi PID，防止固件状态损坏 |
| `9f8bc1e` | 为 TP-Link D80 启用 RX 聚合（`aicwf_usb_rx_aggr = true`） |
| `e5a2a30` | 允许单接口 USB 设备绕过接口数量检查 |
| `2578c26` | 将 TP-Link `2357:014e` 从 DW 改回 D81，解决 MSG IN EP 缺失导致的系统 hang |
| `a5ddce1` | **代码审查批量修复**：GFP_KERNEL irq 修复、vfree、scan 堆溢出、UAF、栈溢出等 10 项 |
| `7f64452` | Batch 2：MSG RX URB drain、free_urb list race、NULL guard（exit/suspend/send_pkt） |
| `37b5477` | Batch 3：BUG_ON→WARNON、system_reboot→ENODEV、fw_loaded race→atomic、mdelay→msleep |
| `c8eca83` | Batch 4：剩余 BUG_ON→WARN_ON、USB PID handler、usb_alloc_urb GFP、SDIO/BT mdelay |
| `a1d15a6` | Batch 5：down_trylock、spin_lock_bh leak、TX buffer leak、mdelay while holding lock |
| `3a86c83` | Batch 6：down_timeout、rwnx_close 继续清理、rx/tx_priv probe leak、零包 TX 日志抑制 |
| `1a251db` | **Batch 8**：MODULE_IMPORT_NS 版本守卫、零长度 URB、bus_stop 取消 URB、send_sig→kthread_stop、msleep_interruptible、request_irq dev_id、tx_post_list/msg_rx_free_list 泄露修复 |
| `cfab1b6` | **Batch 9**：启用 `request_firmware()` 替代 `filp_open`/`kernel_read`，移除 `get_fs`/`set_fs` |
| `9b5193c` | **Batch 10**：semaphore→mutex（4/5）、load_fw USB ID 表补全、`g_rwnx_plat` 竞争/UAF 修复 |
| `2bb0b40` | **Batch 11**：`in_interrupt()` 弃用修复、`msleep` 阻塞、GFP_ATOMIC 误用修复 |
| `dd2603c` | **Batch 12b**：load_fw probe `GFP_ATOMIC` → `GFP_KERNEL`；`aicwf_tcp_ack.c` NULL deref fix |
| `dcda01d` | **Batch 12c**：修复 `request_firmware()` 路径中未检查的 `vmalloc()`（OOM 崩溃） |
| `bb0e401` | **Batch 13**：`rwnx_build_bcn()` 不一致状态、`cfg80211_disconnected` 持锁修复、`scanning`/`p2p_working` `READ_ONCE`/`WRITE_ONCE` |
| `80f2a46` | **Batch 14**：chipmatch goto NULL deref、RX/MSG RX buffer 泄露、`align_data` 内存泄露、userconfig parser 栈溢出 |
| `d964083` | **Batch 15**：cmd_malloc NULL deref、spin_unlock_bh 不匹配、TX CFM buffer 大小、rwnx_plat 泄露、msg_zalloc GFP 标志、usb_submit_urb GFP 标志、MODULE_SOFTDEP |
| `20642d2` | **Batch 16**：probe 双释放 rx_priv、align_data kfree skb、线程轮询超时、cmd_mgr_init 错误返回、in_softirq/in_interrupt 弃用清理 |
| `b97f98f` | **Batch 17**：ENOMEM 符号错误、msg 泄露、GFP_ATOMIC skb 分配、WARN_ON(1) 日志刷屏、request_firmware NULL 设备指针、rwnx_hw NULL 检查、RX 线程 GFP_ATOMIC |
| `3075d41` | **Batch 12a**：剩余 debug print 清理 |
| `a6b68b4` | **Batch 12**：更新 ISSUES.md、ANALYSIS.md、INSTALL.md、TROUBLESHOOTING.md |
