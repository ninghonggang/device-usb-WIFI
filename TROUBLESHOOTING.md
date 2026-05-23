# AIC8800D80 Wi-Fi 长时间使用后无法扫描 — 排查指南

> 本文档记录 AIC8800D80 USB Wi-Fi 适配器长时间运行后出现"扫描不到网络"症状的根因排查方法。
> 驱动版本：含诊断日志和 endpoint halt 自动恢复的修改版（commit e38c12a 之后）

---

## 1. 问题现象

- 适配器正常使用数小时后，`iw dev wlan0 scan` 返回空结果
- `dmesg` 可能出现：
  - `sub rx fail`（RX URB 提交失败）
  - `cmd queue crashed`（命令队列崩溃）
  - 或完全没有任何错误日志（旧驱动版本）

## 2. 问题根因链条

```
长时间运行 → usb_submit_urb 开始偶尔/持续失败
         ↓
    RX URB 无法重新提交 → URB 池从 20 个逐渐耗尽到 0
         ↓
    没有 URB 接收 firmware 响应
         ↓
    scan/connect 命令超时 (4000ms)
         ↓
    cmd_mgr state = CRASHED
         ↓
    所有后续 Wi-Fi 操作返回 -EPIPE
         ↓
    "扫描不到任何网络"
```

## 3. 关键诊断命令

### 3.1 确认症状

```bash
# 检查是否能扫描到网络
iw dev wlan0 scan

# 检查接口状态
ip link show wlan0
iw dev wlan0 link
```

### 3.2 收集内核日志（最重要）

```bash
# 查看最近 6 小时内核日志，过滤关键信息
journalctl -k --since "6 hours ago" | grep -iE "usb submit rx urb fail|sub rx fail|endpoint halted|cmd queue crashed|bus is not up"

# 如果上面没有输出，查看所有 AIC 相关日志
journalctl -k --since "6 hours ago" | grep -iE "aic|rwnx|usb.*1-3"

# 查看实时日志（开一个新终端持续监控）
journalctl -k -f | grep -iE "aic|rwnx|usb submit|sub rx|cmd queue"
```

> **注意**：Fedora 使用 `systemd journal`，日志不受 dmesg 缓冲区大小限制。优先使用 `journalctl`，不要用 `dmesg`。

### 3.3 检查驱动版本

```bash
# 确认运行的是含诊断日志的新版本
md5sum /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/aic8800_fdrv.ko
# 期望输出：3313f0925be32f97af59a573155459bc
```

## 4. 常见错误码及含义

| 日志关键词 | 含义 | 处理方向 |
|-----------|------|---------|
| `usb submit rx urb fail:-71` (`-EPROTO`) | USB 协议错误，通常信号质量差或控制器问题 | 检查 USB 端口、线缆，或换端口 |
| `usb submit rx urb fail:-84` (`-EILSEQ`) | USB CRC 错误，信号质量差 | 同上 |
| `usb submit rx urb fail:-110` (`-ETIMEDOUT`) | 设备无响应，固件可能已崩溃 | 需要物理拔插或重启 |
| `usb submit rx urb fail:-32` (`-EPIPE`) | USB Bulk-IN endpoint 被 halt | **新驱动会自动 `usb_clear_halt` 恢复** |
| `usb submit rx urb fail:-28` (`-ENOSPC`) | xHCI URB 队列满 | 驱动可能有 URB 泄漏 |
| `usb submit rx urb fail:-19` (`-ENODEV`) | 设备已断开 | 物理连接问题 |
| `cmd queue crashed` | 命令队列因超时进入死亡状态 | URB 耗尽导致的次生灾害 |

## 5. 应急恢复步骤

### 5.1 软件恢复（优先尝试）

```bash
# 1. 关闭接口
sudo ip link set wlan0 down

# 2. 卸载驱动
sudo rmmod aic8800_fdrv aic_load_fw

# 3. 重新加载驱动
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv

# 4. 检查接口是否恢复
ip link show | grep wlan
iw dev wlan0 scan
```

### 5.2 如果软件恢复失败

```bash
# 尝试通过 sysfs 重置 USB 设备（找到设备路径后执行）
# 先找到设备路径：
ls /sys/bus/usb/devices/ | while read d; do
  v=$(cat /sys/bus/usb/devices/$d/idVendor 2>/dev/null)
  p=$(cat /sys/bus/usb/devices/$d/idProduct 2>/dev/null)
  [ "$v" = "2357" ] && [ "$p" = "014e" ] && echo $d
done

# 假设输出是 1-3，执行：
sudo bash -c 'echo 0 > /sys/bus/usb/devices/1-3/authorized'
sleep 2
sudo bash -c 'echo 1 > /sys/bus/usb/devices/1-3/authorized'
```

### 5.3 终极恢复

如果以上都失败：
1. **物理拔出 Wi-Fi 适配器**，等待 3-5 秒
2. **重新插入**
3. 驱动会自动重新加载（因为 `/etc/modules-load.d/aic8800.conf` 配置了自动加载）

## 6. 驱动重新编译/安装（如需更新）

```bash
cd /home/hong525/Desktop/temp/device-usb-WIFI/linux_driver_sourcecode/aic8800_linux_drvier/drivers/aic8800
make clean && make
sudo cp aic_load_fw/aic_load_fw.ko aic8800_fdrv/aic8800_fdrv.ko \
  /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/
sudo depmod -a
```

## 7. 排查清单（Checklist）

下次遇到问题时，按顺序执行：

- [ ] 执行 `iw dev wlan0 scan` 确认症状
- [ ] 执行 `journalctl` 日志收集命令（见 3.2 节）
- [ ] 检查驱动版本 `md5sum`（见 3.3 节）
- [ ] 尝试 5.1 软件恢复
- [ ] 如果失败，尝试 5.2 USB 重置
- [ ] 如果失败，执行 5.3 物理拔插
- [ ] 把 `journalctl` 日志发给开发者分析

---

## 附录 B：`insmod` 时系统 hang / 无限 `usb submit msg rx urb fail:-8`

**专属症状**：`dmesg` 被 `usb submit msg rx urb fail:-8` 刷屏，终端逐渐失去响应，必须强制断电或 `sysrq` 重启。

**根因**：TP-Link `2357:014e` 被错误映射到了 `PRODUCT_ID_AIC8800DW`。D80 硬件**没有 MSG IN bulk endpoint**，但 DW 不在 `CONFIG_USB_MSG_IN_EP` 的 skip 列表中，驱动会无限尝试提交 URB 到不存在的 endpoint。

**修复**：确保 `aicwf_usb_chipmatch()` 将 TP-Link `2357:014e` 映射到 `PRODUCT_ID_AIC8800D81`：

```c
}else if(vid == USB_VENDOR_ID_TP && pid == USB_PRODUCT_ID_TP){
    usb_dev->chipid = PRODUCT_ID_AIC8800D81;   // ← 必须是 D81，不能是 DW
    aicwf_usb_rx_aggr = true;
    return 0;
}
```

D81 正确跳过 MSG IN EP 初始化，且需要 `aicwf_usb_rx_aggr = true` 以支持 D80/D81 硅片的聚合 RX buffer。

**注意**：`dmesg` 在 Fedora 上默认需要 root 权限读取。如果 `dmesg` 报 `Operation not permitted`，使用 `sudo dmesg` 或 `sudo journalctl -k`。

---

## 附录 C：代码审查发现的隐藏 Bug（已修复）

以下问题不会立即暴露，但在特定条件下会导致崩溃或死锁：

| 症状 | 根因 | 修复版本 |
|------|------|----------|
| 系统死锁（内存压力时） | `aicwf_usb_submit_rx_urb` 在 URB 完成回调中使用 `GFP_KERNEL` 分配 skb | `a5ddce1` |
| 随机内核 panic（scan 时） | `cfg80211_scan_request` 未给 `channels[]` 柔性数组分配空间，堆溢出 | `a5ddce1` |
| 随机内核 panic（firmware 异常帧） | `rwnx_msg_rx.c:53` 无条件 `BUG_ON(1)` | `a5ddce1` |
| probe 时内存分配器损坏 | `vfree(usb_dev)` 误释放 + double-free | `a5ddce1` |
| TX 时 NULL 指针解引用 | TX path 中 `kmalloc` 结果未检查 | `a5ddce1` |
| RX 时 use-after-free | `rwnx_skb_align_8bytes` 在 headroom 不足时释放 skb，调用者继续访问 | `a5ddce1` |
| `insmod` 失败 / 符号未定义 | `MODULE_IMPORT_NS(VFS_internal...)` 在标准内核上不存在 | `1a251db` |
| load_fw 零长度 URB 导致 oops | `aicwf_usb_bus_txdata` 提交 NULL buffer | `1a251db` |
| 模块卸载时 URB 资源泄露 | `bus_stop` 未取消 URB，`tx_post_list`/`msg_rx_free_list` 未释放 | `1a251db` |
| 线程信号崩溃 | `send_sig(SIGTERM)` 控制内核线程，与 `kthread_stop` 冲突 | `1a251db` |
| debugfs 写入阻塞 2 秒 | `msleep(2000)` 在 debugfs handler 中不可中断 | `1a251db` |
| 共享 IRQ 无 dev_id | `request_irq` 传递 NULL `dev_id`，无法区分共享中断源 | `1a251db` |
| 固件加载使用已弃用 API | `filp_open`/`kernel_read` 被 `request_firmware()` 取代 | `cfab1b6` |
| `get_fs`/`set_fs` 编译失败 | 内核 5.10+ 移除该 API | `cfab1b6` |
| semaphore 误用为 mutex | 4 处 semaphore 改为 `struct mutex`，支持 lockdep | `9b5193c` |
| USB ID 表缺失 | DC/DW/D83 无固件上传路径 | `9b5193c` |
| `g_rwnx_plat` 竞争/UAF | 退出时未置 NULL 即 kfree，RX 完成未检查 NULL | `9b5193c` |
| `in_interrupt()` 弃用警告 | 大量调用点替换为上下文适配的 GFP 标志 | `2bb0b40` |
| 模块卸载阻塞 | `msleep` → `msleep_interruptible` | `2bb0b40` |
| debugfs 内存分配限制 | 7 处 `GFP_ATOMIC` → `GFP_KERNEL` | `2bb0b40` |
| debug print 清理 | 移除剩余 `in_atomic`/`in_softirq` 调试输出 | `3075d41` |
| load_fw probe GFP_ATOMIC | `usb_alloc_urb` 在 probe 中使用 `GFP_KERNEL` | `dd2603c` |
| TCP ACK NULL deref | `kzalloc` 失败后 `memset(NULL)` 崩溃 | `dd2603c` |
| 固件加载 vmalloc 未检查 | `request_firmware()` 路径 `vmalloc` 失败后 `memset(NULL)` OOM 崩溃 | `dcda01d` |
| beacon 分配不一致 | `rwnx_build_bcn()` tail 失败时 head 泄露 + tail 悬空指针 | `bb0e401` |
| cfg80211 持锁调用 | `cfg80211_disconnected()` 在 `cb_lock` spinlock 内调用 | `bb0e401` |
| scan/P2P 状态竞争 | `scanning`/`p2p_working` 全局变量无同步 | `bb0e401` |
| chipmatch goto 崩溃 | `aicwf_usb_chipmatch()` 失败时 `goto out_free_bus` 导致 NULL bus_if 解引用 | `80f2a46` |
| RX/MSG RX buffer 泄露 | 队列溢出时未归还 buffer 到 free list | `80f2a46` |
| align_data 内存泄露 | `usb_align_data` kmalloc 失败时未释放 `usb_buf->skb` | `80f2a46` |
| userconfig 栈溢出 | `command[64]` / `value[100]` 无边界检查 | `80f2a46` |
| cmd_malloc NULL deref | `rwnx_cmd_malloc()` 返回 NULL 时直接解引用 | `d964083` |
| spin_unlock_bh 不匹配 | `spin_lock_bh()` 配 `spin_unlock()` 导致 BH 未恢复 | `d964083` |
| TX CFM buffer 大小不足 | `kmalloc(skb->len + 1)` 依赖 headroom 不变量 | `d964083` |
| rwnx_plat 内存泄露 | probe 失败时未释放 `rwnx_plat` | `d964083` |
| msg_zalloc 原子分配 | 无条件 `GFP_ATOMIC` 浪费原子内存池 | `d964083` |
| usb_submit_urb 原子标志 | 进程上下文错误使用 `GFP_ATOMIC` | `d964083` |
| MODULE_SOFTDEP 缺失 | `aic_load_fw` 缺少对 `aic8800_fdrv` 的 softdep | `d964083` |
| probe 双释放 rx_priv | `aicwf_bus_deinit()` 和 `out_free_bus:` 都释放 `rx_priv` | `20642d2` |
| align_data kfree skb | `need_cfm=false` 时用 `kfree()` 释放真实 sk_buff | `20642d2` |
| 线程轮询无超时 | `aicwf_bus_init()` 无限循环等待线程状态 | `20642d2` |
| cmd_mgr_init 不返回错误 | workqueue 创建失败不通知调用者 | `20642d2` |
| in_softirq/in_interrupt 弃用 | 4 个编译站点使用已弃用的上下文检测 API | `20642d2` |
| ENOMEM 符号错误 | `ret = ENOMEM`（正值）被调用者当作成功返回 | `b97f98f` |
| rwnx_send_msg1() msg 泄露 | cmd_malloc 失败时未释放 `msg` | `b97f98f` |
| GFP_ATOMIC skb 分配 | `aicwf_usb_submit_rx_urb()` 进程上下文错误使用 GFP_ATOMIC | `b97f98f` |
| WARN_ON(1) 日志刷屏 | 3 处 `WARN_ON(1)` 在预期路径上产生无条件 backtrace | `b97f98f` |
| request_firmware NULL 设备 | `request_firmware()` 传入 NULL 设备指针 | `b97f98f` |
| rwnx_hw NULL deref | `aicwf_usb_tx_flowctrl()` 未检查 `rwnx_hw` 是否为 NULL | `b97f98f` |
| RX 线程 GFP_ATOMIC | `aicwf_process_rxframes()` 线程上下文使用 GFP_ATOMIC | `b97f98f` |

---

## 附录：相关文件位置

| 文件 | 路径 |
|------|------|
| 驱动源码 | `linux_driver_sourcecode/aic8800_linux_drvier/drivers/aic8800/` |
| 安装目录 | `/lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/` |
| 固件目录 | `/lib/firmware/aic8800D80/` |
| 自动加载配置 | `/etc/modules-load.d/aic8800.conf` |
| udev 规则 | `/etc/udev/rules.d/aic.rules` |
| 本排查指南 | `TROUBLESHOOTING.md` |
| 芯片匹配与 MSG IN EP 分析 | `ANALYSIS.md` 第 3.5 节 |
