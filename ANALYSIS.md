# AIC8800 USB Wi-Fi 适配器研究与修复报告

> **研究日期**: 2026-05-23  
> **目标设备**: TP-Link TL-XDN7000 免驱版 V1.1 (AICSemi AIC8800D80)  
> **运行系统**: Fedora 43 / Linux 7.0.4-100.fc43.x86_64  

---

## 1. 设备信息

| 项目 | 内容 |
|------|------|
| **产品型号** | TP-Link TL-XDN7000 免驱版 V1.1 |
| **芯片方案** | AICSemi AIC8800D80 (Wi-Fi 6 / 802.11ax + BLE 5.x) |
| **初始 VID/PID** | `a69c:5721` — MSC 大容量存储模式（免驱安装盘） |
| **Wi-Fi 模式 VID/PID** | `2357:014e` — TP-Link AIC 8800D80 |
| **驱动版本** | rwnx v6.4.3.0 (release 2023_1212) |
| **固件版本** | `li Jan 22 2024 21:31:40 - g12ee6af` |
| **内核支持声明** | 官方 3.10 ~ 6.14；实际经补丁后支持到 7.0.4 |
| **生效网络接口** | `wlan0` |
| **芯片匹配** | `2357:014e` → `PRODUCT_ID_AIC8800D81` |

---

## 2. 项目源码架构

```
linux_driver_sourcecode/aic8800_linux_drvier/
├── drivers/aic8800/
│   ├── aic8800_fdrv/          # FullMAC Wi-Fi 驱动 (aic8800_fdrv.ko)
│   │   ├── rwnx_main.c        # wiphy init, cfg80211 hooks, VIF mgmt
│   │   ├── aicwf_usb.c/h      # USB bus 层 (TX/RX URBs, flow ctrl)
│   │   ├── rwnx_platform.c    # 固件加载、userconfig 解析
│   │   ├── ipc_host.c/h       # Host ↔ LMAC Firmware IPC
│   │   ├── rwnx_tx.c/rx.c     # 数据路径
│   │   └── ...
│   └── aic_load_fw/           # 固件加载器 (aic_load_fw.ko)
│       ├── aicwf_usb.c        # USB 固件上传
│       ├── aicbluetooth.c     # BT 固件 + patch table
│       └── ...
├── fw/aic8800D80/             # 固件二进制文件
│   ├── fmacfw_8800d80_u02.bin
│   ├── fw_patch_8800d80_u02.bin
│   ├── fw_patch_table_8800d80_u02.bin
│   └── aic_userconfig_8800d80.txt
└── tools/aic.rules             # udev 规则：检测到 a69c:5721 时自动 eject
```

**双模块设计**（必须按顺序加载）：
1. `aic_load_fw.ko` — 负责通过 USB 把固件上传到芯片嵌入式 RAM
2. `aic8800_fdrv.ko` — 注册 `cfg80211` / `wiphy`，提供标准 Linux 无线接口

---

## 3. 核心问题分析

### 3.1 问题一：设备卡在 MSC 模式，无法切换 Wi-Fi 模式

**现象**：插入后 `lsusb` 始终显示 `a69c:5721 aicsemi Aic MSC`，没有任何 Wi-Fi 接口出现。

**根因定位**：

系统存在 `/etc/modprobe.d/aic8800-quirks.conf`：
```bash
# Prevent usb-storage from binding to AIC8800 MSC download mode (0x5721)
# so aic_load_fw can upload firmware
options usb-storage quirks=a69c:5721:i
```

其中 `i` 表示 `US_FL_IGNORE_DEVICE`。这个配置导致 `usb-storage` 驱动在检测到 `a69c:5721` 时直接输出 `device ignored`，**不生成任何块设备节点**（没有 `/dev/sd*`、没有 `/dev/sr*`）。

**故障链**：
```
aic8800-quirks.conf
    → usb-storage 忽略 a69c:5721
    → 不生成 /dev/sd* 节点
    → udev 规则 aic.rules (KERNEL=="sd*") 永远无法匹配
    → 自动 eject 命令无法执行
    → 设备永远停留在 MSC 模式 (PID=0x5721)
    → aic_load_fw / aic8800_fdrv 的 USB ID 表中没有 0x5721
    → 驱动永远不会 probe
    → Wi-Fi 无法生效
```

**关键纠正**：这个 quirks 文件基于一个错误假设。`aic_load_fw` 的 USB ID 表只包含 Wi-Fi 模式下的 PID（`0x8800`、`0x8801`、`0x8d80`、`0x8d81`），**并不支持 MSC 模式的 `0x5721`**。正确的流程必须是：
1. `usb-storage` 先正常绑定 MSC 设备，生成块设备节点
2. udev 规则触发 `eject /dev/%k`
3. 设备 eject 后重新枚举为 Wi-Fi 模式
4. `aic_load_fw` 才能匹配并上传固件

**修复操作**：
```bash
sudo mv /etc/modprobe.d/aic8800-quirks.conf /etc/modprobe.d/aic8800-quirks.conf.bak
sudo modprobe -r usb_storage
sudo modprobe usb_storage
```

移除 quirk 后，设备立即被 `usb-storage` 识别，udev 规则触发 `eject`，设备成功从 `a69c:5721` 切换到 `2357:014e`。

### 3.2 问题二：Linux 7.0 内核兼容性

**现象**：dmesg 历史记录中有 `aicwf_usb_probe failed with errno 0`，驱动在平台初始化阶段失败。

**根因**：官方驱动声明支持到内核 **6.14**，但当前系统是 **7.0.4**。内核 7.0 对 `cfg80211` 子系统做了多项 API 变更：

| API 变更点 | 内核 7.0 新签名 | 影响文件 |
|-----------|----------------|----------|
| `cfg80211_ch_switch_notify()` | 移除 `wiphy/wdev`，增加 `link_id` | `rwnx_main.c` |
| `wireless_dev->mtx` | 已移除，改用 `wiphy_lock/unlock` | `rwnx_main.c` |
| `change_beacon` | 改用 `cfg80211_ap_update*` | `rwnx_main.c` |
| `set_monitor_channel` | 增加 `net_device*` 参数 | `rwnx_main.c` |
| `set_wiphy_params` | 增加 `radio_idx` 参数 | `rwnx_main.c` |
| `set_tx_power` | 增加 `radio_idx` 参数 | `rwnx_main.c` |
| `start_radar_detection` | 增加 `link_id` 参数 | `rwnx_main.c` |
| `ieee80211_amsdu_to_8023s()` | 增加 `mesh_control` 参数 | `rwnx_rx.c` |
| `cfg80211_rx_spurious_frame()` | 增加 `link_id` 参数 | `rwnx_rx.c` |
| `cfg80211_cac_event()` | 增加 `link_id` 参数 | `rwnx_radar.c` |
| Timer API | `del_timer` → `timer_delete` 等 | `rwnx_compat.h` |

**修复状态**：项目 git commit `179659e` 已经完成了内核 7.0 的移植补丁，修改了 6 个文件，添加了兼容宏和条件编译。驱动成功编译为 `.ko` 并在 7.0.4 内核上稳定运行。

---

## 4. 当前状态验证

### 4.1 驱动加载状态
```
aic8800_fdrv    798720  0
aic_load_fw     126976  1 aic8800_fdrv
cfg80211       1593344  5 ... aic8800_fdrv
```

### 4.2 网络接口
```
6: wlan0: <BROADCAST,MULTICAST,UP> mtu 1500 ...
    altname wlx245a5f8a1a1c
```

### 4.3 Wi-Fi 扫描测试
执行 `iw dev wlan0 scan` 成功扫描到周围 **20+ 个 Wi-Fi 热点**，包括：
- iPhone、OPPO、华为、小米、荣耀等手机热点
- CMCC、DIRECT 等路由/打印设备
- 2.4G 和 5G 频段均有覆盖

### 4.4 无线能力
```
Wiphy phy1
  Supported interface modes:
    * managed
    * AP
    * AP/VLAN
    * monitor
    * mesh point
    * P2P-client / P2P-GO / P2P-device
  Band 1 (2.4 GHz): 14 channels
  Band 2 (5 GHz):   21 channels (36~165)
  HT20/HT40, VHT, HE (Wi-Fi 6) supported
  RX LDPC, STBC, Short GI enabled
```

### 4.5 固件加载日志
```
aic_load_firmware :firmware path = /lib/firmware/aic8800D80/fw_patch_table_8800d80_u02.bin
aic_load_firmware :firmware path = /lib/firmware/aic8800D80/fmacfw_8800d80_u02.bin
rwnx_load_firmware :firmware path = /lib/firmware/aic8800D80/aic_userconfig_8800d80.txt
Firmware Version: li Jan 22 2024 21:31:40 - g12ee6af
New interface create wlan0
```

---

## 5. 让适配器生效的标准步骤

```bash
# 1. 进入驱动目录
cd linux_driver_sourcecode/aic8800_linux_drvier

# 2. 编译两个内核模块（确保 kernel-devel 已安装）
cd drivers/aic8800/aic_load_fw && make clean && make
cd ../aic8800_fdrv && make clean && make

# 3. 安装固件和 udev 规则
sudo ./install_setup.sh
#   - 复制固件到 /lib/firmware/aic8800D80/
#   - 复制 udev 规则到 /etc/udev/rules.d/

# 4. ⚠️ 关键检查：确保没有 usb-storage quirk 阻止设备
# 如果存在 /etc/modprobe.d/aic8800-quirks.conf 且包含 a69c:5721:i，必须删除！

# 5. 按顺序加载驱动
sudo insmod drivers/aic8800/aic_load_fw/aic_load_fw.ko
sudo insmod drivers/aic8800/aic8800_fdrv/aic8800_fdrv.ko

# 6. 插入 USB 适配器，系统会自动完成：
#    - 识别 MSC 模式 (a69c:5721)
#    - udev 规则触发 eject
#    - 设备切换为 Wi-Fi 模式 (2357:014e)
#    - aic_load_fw 上传固件到芯片 RAM
#    - aic8800_fdrv 注册 wlan0 接口
#    - 接口就绪，可以扫描和连接 Wi-Fi
```

---

## 6. 关于 aic8800-quirks.conf 的说明

该文件注释声称 *"Prevent usb-storage from binding... so aic_load_fw can upload firmware"*，但这是一个**错误假设**。`aic_load_fw` 的 `usb_device_id` 表如下：

```c
static struct usb_device_id aicwf_usb_id_table[] = {
    {USB_DEVICE(0xA69C, 0x8800)},   // AIC8800
    {USB_DEVICE(0xA69C, 0x8801)},   // AIC8801
    {USB_DEVICE(0xA69C, 0x8D80)},   // AIC8800D80
    {USB_DEVICE(0xA69C, 0x8D81)},   // AIC8800D81
    {}
};
```

**没有任何一项匹配 `0x5721`**。因此 `aic_load_fw` 根本无法在 MSC 模式下 probe 设备。

正确的流程必须依赖 `usb-storage` → `udev eject` → 模式切换这个链条。该 quirks 文件破坏了整个链条的第一个环节。

---

## 7. 源码质量评估

| 维度 | 评估 |
|------|------|
| **架构设计** | FullMAC 架构清晰，Host ↔ LMAC IPC 通过共享内存 descriptor ring 实现，设计合理 |
| **内核兼容性** | 版本条件编译非常完善（3.x → 7.x），但每个大版本升级都需要人工补丁 |
| **代码组织** | 部分文件过大（`rwnx_main.c` 9300+ 行），函数职责可进一步拆分 |
| **USB 层** | 支持 Bulk IN/OUT + Message EP，有流控、电源管理和 per-STA TX 流控 |
| **芯片兼容性** | 支持多种变体（8801/DC/DW/D80/D81），通过 `chipid` 和 `chip_id` 区分行为 |
| **固件管理** | 双模块分离设计合理，支持 RAM patch、userconfig、DPD 校准等 |
| **调试设施** | Debugfs、分级内核日志（`aicwf_dbg_level`）、vendor nl80211 command 齐全 |
| **编译系统** | Makefile 支持 Ubuntu/Rockchip/Allwinner/Amlogic 多平台，默认 Ubuntu 配置可用 |

### 3.3 问题三：`aic8800_fdrv.ko` 重新编译失败

**现象**：执行 `make clean && make` 时 `modpost` 报错：
```
ERROR: modpost: "get_testmode" [aic8800_fdrv.ko] undefined!
ERROR: modpost: "aicwf_prealloc_txq_alloc" [aic8800_fdrv.ko] undefined!
...
```

**根因**：`aic8800_fdrv` 依赖 `aic_load_fw` 导出的 7 个符号（`get_testmode`、`set_testmode`、`get_fw_path`、`get_adap_test`、`get_userconfig_txpwr_idx`、`get_userconfig_txpwr_ofst`、`aicwf_prealloc_txq_alloc`）。`aic_load_fw` 已通过 `EXPORT_SYMBOL()` 导出这些符号，但 `aic8800_fdrv` 的 Makefile **没有设置 `KBUILD_EXTRA_SYMBOLS`** 来引用 `aic_load_fw/Module.symvers`，导致 `modpost` 阶段找不到外部符号定义。

此外，Makefile 第 261 行还有一个 bug：
```makefile
ifeq ($(shell test $(VERSION) -lt 4 -a "$(CONFIG_VENDOR_RWNX)" = y ; echo $$?),0)
```
`$(CONFIG_VENDOR_RWNX)` 可能为空，导致 `test` 收到非法参数，输出 `[: too many arguments`。

**修复**：修改 `aic8800_fdrv/Makefile`：
```makefile
# 引用 aic_load_fw 导出的符号
KBUILD_EXTRA_SYMBOLS += $(src)/../aic_load_fw/Module.symvers

# 修复 test 命令参数问题
ifeq ($(shell [ $(VERSION) -lt 4 ] && [ "x$(CONFIG_VENDOR_RWNX)" = "xy" ] ; echo $$?),0)
```

修复后 `aic8800_fdrv` 可正常编译，新模块已安装到 `/lib/modules/.../aic8800/` 并更新 `depmod`。

### 3.4 问题四：用着用着 Wi-Fi 无法扫描/检测网络（RX URB 丢失导致 cmd queue crash）

**现象**：驱动运行一段时间后（几分钟到几小时），`iw dev wlan0 scan` 返回空，无法连接或切换 Wi-Fi 网络。`dmesg` 中出现大量 `sub rx fail` 和 `cmd queue crashed`。

**根因**：`aicwf_usb.c` 中存在两个 RX URB 管理 bug：

1. **`aicwf_usb_rx_complete` 在 `urb->status < 0` 时永不重新提交 RX URB**
   
   当 USB Bulk-IN URB 完成时如果 `status < 0`（暂时性总线错误，如 `-EPROTO`、`-EILSEQ`、`-ETIMEDOUT`），`aicwf_usb_rx_complete` 直接 `return`，**不将 buffer 重新提交回 USB 层**。这导致 RX URB 池中的可用 URB 数量逐次减少。

2. **`aicwf_usb_rx_submit_all_urb` 在单个 URB 提交失败时直接 `return`**
   
   初始化或 refill 时，如果第一个 buffer 的 `usb_submit_urb` 失败，函数立即 `return`，剩余的 buffer 都不会被尝试提交。

**故障链**：
```
RX URB 完成时 status < 0（暂时性 USB 错误）
    → aicwf_usb_rx_complete 直接返回，不重新提交
    → RX URB 池逐渐耗尽（从 20 个减少到 0）
    → 固件发送的命令确认（CFM）无法被主机接收
    → 扫描/连接等命令等待 4000ms 超时
    → cmd_mgr->state = RWNX_CMD_MGR_STATE_CRASHED
    → 此后所有命令（扫描、连接、断开）都被拒绝，返回 -EPIPE
    → Wi-Fi 无法检测任何网络
```

**修复**：修改 `aicwf_usb.c`：

```c
// 1. aicwf_usb_rx_complete：URB 错误时通过 workqueue 重新提交
// （避免在 softirq 上下文中直接执行复杂路径）
if (urb->status < 0 || !urb->actual_length) {
    ...
    schedule_work(&usb_dev->rx_urb_work);  // 取消注释，改为实际调用
    return;
}

// 2. aicwf_usb_rx_submit_all_urb：单个失败时继续尝试其他 buffer
// 同时添加 fail_cnt 保护，防止所有 buffer 都失败时死循环
{
    int fail_cnt = 0;
    while((usb_buf = aicwf_usb_rx_buf_get(usb_dev)) != NULL) {
        if (aicwf_usb_submit_rx_urb(usb_dev, usb_buf)) {
            AICWFDBG(LOGERROR, "sub rx fail\n");
            fail_cnt++;
            if (fail_cnt >= AICWF_USB_RX_URBS)
                break;
            continue;
        }
        fail_cnt = 0;
    }
}
```

`aicwf_usb_rx_urb_work` 已经存在于代码中，只是之前被注释掉了。它会在进程上下文中安全地调用 `aicwf_usb_rx_submit_all_urb(usb_dev)`。

---

## 4. 当前状态验证（修复后）

### 4.1 驱动加载状态
```
aic8800_fdrv    798720  0
aic_load_fw     126976  1 aic8800_fdrv
cfg80211       1593344  1 aic8800_fdrv
```

### 4.2 网络接口与连接
```
wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> ... state UP
```

**已成功连接 Wi-Fi**：
```
Connected to 32:62:23:30:83:12 (on wlan0)
    SSID: Hong525
    freq: 2462.0
    signal: -22 dBm
    rx bitrate: 39.0 MBit/s VHT-MCS 4 VHT-NSS 1
    tx bitrate: 78.0 MBit/s VHT-MCS 8 VHT-NSS 1
```

数据收发正常，HT/VHT/HE 能力全部启用，2.4G 和 5G 扫描均正常。

### 4.3 关键 dmesg 日志（成功路径）
```
aicwf_usb_chipmatch USE AIC8800D81 (TP-Link 2357:014e)
rwnx_platform_init rwnx_cfg80211_init exit
New interface create wlan0
P2P interface started
rwnx_send_sm_connect_req drv_vif_index:0 connect to Hong525(7) channel:2462
rwnx_rx_sm_connect_ind cfg80211_connect_result pass
```

---

## 5. 让适配器生效的标准步骤

```bash
# 1. 进入驱动目录
cd linux_driver_sourcecode/aic8800_linux_drvier

# 2. 编译两个内核模块（确保 kernel-devel 已安装）
cd drivers/aic8800/aic_load_fw && make clean && make
cd ../aic8800_fdrv && make clean && make

# 3. 安装固件、udev 规则和内核模块
sudo ./install_setup.sh          # 复制固件 + udev 规则
sudo make -C drivers/aic8800/aic_load_fw install
sudo make -C drivers/aic8800/aic8800_fdrv install

# 4. ⚠️ 关键检查：确保没有 usb-storage quirk 阻止设备
# 如果存在 /etc/modprobe.d/aic8800-quirks.conf 且包含 a69c:5721:i，必须删除！
sudo rm -f /etc/modprobe.d/aic8800-quirks.conf
sudo depmod -a

# 5. 按顺序加载驱动
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv

# 6. 插入 USB 适配器，系统会自动完成：
#    - 识别 MSC 模式 (a69c:5721)
#    - usb-storage 绑定 → udev 规则触发 eject
#    - 设备切换为 Bootloader 模式 (a69c:8d80)
#    - aic_load_fw probe → 上传固件到芯片 RAM
#    - 设备重新枚举为 Wi-Fi 模式 (2357:014e)
#    - aic8800_fdrv probe → 注册 wlan0 接口
#    - NetworkManager 接管，可以扫描并连接 Wi-Fi
```

---

## 6. 关于 aic8800-quirks.conf 的说明

该文件注释声称 *"Prevent usb-storage from binding... so aic_load_fw can upload firmware"*，但这是一个**错误假设**。`aic_load_fw` 的 `usb_device_id` 表如下：

```c
static struct usb_device_id aicwf_usb_id_table[] = {
    {USB_DEVICE(0xA69C, 0x8800)},   // AIC8800
    {USB_DEVICE(0xA69C, 0x8801)},   // AIC8801
    {USB_DEVICE(0xA69C, 0x8D80)},   // AIC8800D80
    {USB_DEVICE(0xA69C, 0x8D81)},   // AIC8800D81
    {}
};
```

**没有任何一项匹配 `0x5721`**。因此 `aic_load_fw` 根本无法在 MSC 模式下 probe 设备。

正确的流程必须依赖 `usb-storage` → `udev eject` → 模式切换这个链条。该 quirks 文件破坏了整个链条的第一个环节。

---

## 7. 源码质量评估

| 维度 | 评估 |
|------|------|
| **架构设计** | FullMAC 架构清晰，Host ↔ LMAC IPC 通过共享内存 descriptor ring 实现，设计合理 |
| **内核兼容性** | 版本条件编译非常完善（3.x → 7.x），但每个大版本升级都需要人工补丁 |
| **代码组织** | 部分文件过大（`rwnx_main.c` 9300+ 行），函数职责可进一步拆分 |
| **USB 层** | 支持 Bulk IN/OUT + Message EP，有流控、电源管理和 per-STA TX 流控 |
| **芯片兼容性** | 支持多种变体（8801/DC/DW/D80/D81），通过 `chipid` 和 `chip_id` 区分行为 |
| **固件管理** | 双模块分离设计合理，支持 RAM patch、userconfig、DPD 校准等 |
| **调试设施** | Debugfs、分级内核日志（`aicwf_dbg_level`）、vendor nl80211 command 齐全 |
| **编译系统** | Makefile 支持 Ubuntu/Rockchip/Allwinner/Amlogic 多平台，但 `aic8800_fdrv` 缺少 `KBUILD_EXTRA_SYMBOLS` 导致跨模块符号引用失败 |

**总体结论**：这是一个**功能完整、兼容性良好但代码量较大**的商用 FullMAC 驱动。在正确配置系统环境（特别是移除 usb-storage quirk）后，可以在 Fedora 43 / Linux 7.0 上稳定工作。

---

## 8. 关键文件清单

| 文件 | 作用 |
|------|------|
| `/etc/udev/rules.d/aic.rules` | udev 规则：检测到 `a69c:5721` 时自动 eject |
| `/lib/firmware/aic8800D80/` | 固件目录（由 `install_setup.sh` 安装） |
| `/etc/modprobe.d/aic8800-quirks.conf` | **问题文件**：错误地让 usb-storage 忽略设备 |
| `aic8800_fdrv/aicwf_usb.c` | FullMAC 驱动的 USB 总线层 |
| `aic_load_fw/aicwf_usb.c` | 固件加载器的 USB 层 |
| `aic8800_fdrv/rwnx_main.c` | cfg80211 / wiphy 核心 |
| `aic8800_fdrv/rwnx_platform.c` | 固件加载、平台初始化 |


## 9. 独立代码审查发现的新 Bug（已修复）

在 HEAD `0e8c028` 基础上进行独立代码审查，发现以下未记录的代码缺陷，已在 commit `a5ddce1` 中批量修复：

| # | 问题 | 文件 | 修复 |
|---|------|------|------|
| 1 | `GFP_KERNEL` 在中断上下文使用 | `aicwf_usb.c` | `in_interrupt()? GFP_ATOMIC : GFP_KERNEL` |
| 2 | `vfree(usb_dev)` 误释放 + double-free | `aicwf_usb.c` | 改为 `vfree(usb_tx_buf)` / `vfree(usb_rx_buf)` |
| 3 | `cfg80211_scan_request` 堆溢出 | `rwnx_main.c` | kmalloc 时追加 `channels[]` 空间 |
| 4 | TX path `kmalloc` 无 NULL 检查 | `aicwf_usb.c` | 添加 NULL 检查后返回 `-ENOMEM` |
| 5 | `strcpy(rb.name, nla_data)` 栈溢出 | `aic_vendor.c` | 改为 `strscpy` |
| 6 | 无条件 `BUG_ON(1)` | `rwnx_msg_rx.c` | 改为 `WARN_ON(1)` + 优雅返回 |
| 7 | `sprintf(aic_fw_path,...)` 源目重叠 | `aicwf_compat_8800d80.c` | 使用临时 buffer + `snprintf` |
| 8 | `rwnx_skb_align_8bytes` UAF | `rwnx_main.c` / `rwnx_rx.c` | 函数改返回 `bool`，调用者检查并释放 |
| 9 | `print_data[100]` 栈溢出 | `rwnx_main.c` | 扩容到 256 字节 + 有界 `snprintf` |
| 10 | `kzalloc(..., GFP_ATOMIC)` in probe | `aicwf_usb.c` (两处) | 改为 `GFP_KERNEL` |

**后续批次修复**（batch 2 ~ batch 12）在此基础上又修复了以下问题：

| # | 问题 | 文件 | 修复 |
|---|------|------|------|
| 11 | MSG RX URB 提交无限循环/泄露 | `aicwf_usb.c` | 添加 `msg_rx_inited` 标志，drain 时仅取消一次 |
| 12 | `aicwf_usb_free_urb` list race | `aicwf_usb.c` | `list_del_init` 持锁后再 `usb_kill_urb` |
| 13 | `exit`/`suspend`/`send_pkt` NULL 解引用 | `aicwf_usb.c` | 添加 NULL guard |
| 14 | 剩余 `BUG_ON`/`BUG()` → `WARN_ON` | 5 个文件 | 批量替换，共 6 处 |
| 15 | `system_reboot()` → `-ENODEV` | `aicwf_usb.c` (load_fw) | 全速设备返回 `-ENODEV` |
| 16 | `fw_loaded` race → `atomic_t` | `aic_load_fw/aicwf_usb.c` | 原子变量替代裸 bool |
| 17 | `sscanf("%c")` 跳过空白 | `rwnx_platform.c` | 用 `%255s` + 首字符提取替代 |
| 18 | `mdelay`→`msleep` in exit/scan | 2 个文件 | 不可中断睡眠改为可中断 |
| 19 | `dev_alloc_skb` NULL 检查 | `aicwf_usb.c` | 添加 NULL guard |
| 20 | resume/disconnect NULL guard | `aicwf_usb.c` | 添加 NULL guard |
| 21 | `down()` scheduling-while-atomic | `aicwf_usb.c` | `down_trylock()` + 定时重试 |
| 22 | `spin_lock_bh` leak in `aicwf_usb_send` | `aicwf_usb.c` | 添加缺失的 `spin_unlock_bh` |
| 23 | TX buffer leak on kmalloc failure | `aicwf_usb.c` | 失败路径释放已分配的 buf |
| 24 | `mdelay(100)` while holding `cmd_array_lock` | `rwnx_cmds.c` | 释放锁后 `msleep(100)` |
| 25 | `down()` 无限阻塞 → `down_timeout(2s)` | `aicwf_usb.c` | 避免模块卸载时无限等待 |
| 26 | `rwnx_close()` 扫描取消后提前返回 | `rwnx_main.c` | 改为继续执行后续清理 |
| 27 | `rx_priv`/`tx_priv` probe leak | `aicwf_usb.c` | 错误路径释放私有结构 |
| 28 | 零包 TX `printk` 刷屏 | `aicwf_usb.c` | 降低日志频率，改用 `printk_ratelimit` |
| 29 | `MODULE_IMPORT_NS` 版本守卫 | `rwnx_main.c`, `aic_bluetooth_main.c` | `#if 5.4–6.x` 条件编译 |
| 30 | load_fw 零长度 URB | `load_fw/aicwf_usb.c` | `buf == NULL` 时返回 `-EIO` |
| 31 | `bus_stop` 未取消 URB | `aic8800_fdrv/aicwf_usb.c` | 取消注释 `aicwf_usb_cancel_all_urbs()` |
| 32 | `send_sig(SIGTERM)` | `aic_txrxif.c`, `load_fw/aicwf_usb.c` | 改用 `kthread_stop()` |
| 33 | `msleep(2000)` 阻塞 debugfs | `rwnx_main.c` | `msleep_interruptible(2000)` |
| 34 | `request_irq` NULL `dev_id` | `rwnx_platform.c` | 传递 `rwnx_hw` 指针 |
| 35 | `tx_post_list`/`msg_rx_free_list` 泄露 | `aicwf_usb.c` deinit | 添加显式释放 |
| 36 | `filp_open`/`kernel_read` 固件加载 | `rwnx_platform.c`, `aicbluetooth.c` | 启用 `request_firmware()` 路径 |
| 37 | `get_fs`/`set_fs` 移除 | `aicwf_compat_8800dc.c` | 版本守卫 < 4.14 |
| 38 | semaphore→mutex (4/5) | `aicwf_sdio.c/h`, `rwnx_mu_group.c/h` | `struct mutex` + lockdep |
| 39 | USB ID 表缺失 | `load_fw/aicwf_usb.c` | 添加 DC/DW/D83 bootloader ID |
| 40 | `g_rwnx_plat` 竞争/UAF | `aicwf_usb.c` | NULL guard + 先置空再 kfree |
| 41 | `in_interrupt()` 弃用 | 11 个文件 | 上下文适配 GFP 标志 |
| 42 | `msleep` 阻塞卸载 | `aicwf_usb.c`, `aic_txrxif.c` | `msleep_interruptible` |
| 43 | debugfs `GFP_ATOMIC` | `rwnx_debugfs.c` (7 处) | `GFP_KERNEL` |
| 44 | load_fw probe `GFP_ATOMIC` | `load_fw/aicwf_usb.c` | `GFP_KERNEL` |
| 45 | `aicwf_tcp_ack.c` NULL deref | `aicwf_tcp_ack.c` | `kzalloc` 失败后返回 `NULL` |
| 46 | `request_firmware()` 路径 `vmalloc` 未检查 | `rwnx_platform.c`, `aicbluetooth.c` | `vmalloc` 失败后释放 firmware 并返回 `-ENOMEM` |
| 47 | `rwnx_build_bcn()` 不一致状态 | `rwnx_main.c` | tail kmalloc 失败时释放已更新的 head |
| 48 | `cfg80211_disconnected` 持锁调用 | `rwnx_main.c` | 调用前释放 `cb_lock`，返回后重新获取 |
| 49 | `scanning`/`p2p_working` 竞争 | `rwnx_main.c`, `rwnx_msg_tx.c` | `READ_ONCE()` / `WRITE_ONCE()` |
| 50 | `goto out_free_bus` chipmatch 失败 | `aicwf_usb.c` probe | 改为 `goto out_free`（避免 NULL bus_if 解引用） |
| 51 | RX/MSG RX buffer 泄露 | `aicwf_usb.c` | 队列溢出时归还 buffer 到 free list |
| 52 | `align_data` kmalloc 失败内存泄露 | `aicwf_usb.c` | 失败路径释放 `usb_buf->skb` |
| 53 | userconfig parser 栈溢出 | `rwnx_platform.c` | `command[64]` / `value[100]` 边界检查 |
| 54 | `rwnx_cmd_malloc()` NULL deref | `rwnx_msg_tx.c` | `rwnx_send_msg()` / `rwnx_send_msg1()` 添加 NULL 检查 |
| 55 | `spin_unlock()` 不匹配 `spin_unlock_bh()` | `rwnx_cmds.c` | `cmd_mgr_llind()` 修复为 `spin_unlock_bh()` |
| 56 | TX CFM buffer 依赖脆弱 headroom 不变量 | `aicwf_usb.c` | 分配足够空间：`sizeof(usb_header) + sizeof(txdesc_api) + skb->len + TX_ALIGNMENT` |
| 57 | `rwnx_plat` probe 失败内存泄露 | `usb_host.c` | 失败时 `kfree(rwnx_plat)` 并清除 `g_rwnx_plat` |
| 58 | `rwnx_msg_zalloc()` 无条件 `GFP_ATOMIC` | `rwnx_msg_tx.c` | 内核 >= 5.8 使用 `in_task()` 选择 GFP 标志 |
| 59 | `usb_submit_urb()` 进程上下文使用 `GFP_ATOMIC` | `aicwf_usb.c` | 5 个调用点改为 `GFP_KERNEL` |
| 60 | `aic_load_fw` 缺少 `MODULE_SOFTDEP` | `aic_bluetooth_main.c` | 添加 `MODULE_SOFTDEP("post: aic8800_fdrv")` |
| 61 | probe 错误路径双释放 `rx_priv` | `aicwf_usb.c` + `aicwf_txrxif.c` | 移除 `out_free_bus:` 中冗余的 `aicwf_rx_deinit` / `aicwf_tx_deinit` |
| 62 | `kfree()` 释放真实 `sk_buff` | `aicwf_usb.c` align_data 错误路径 | `need_cfm` 为 false 时使用 `dev_kfree_skb_any()` |
| 63 | `aicwf_bus_init()` 线程状态轮询无超时 | `aicwf_txrxif.c` | 添加 50 次重试（5 秒）超时，失败返回 `-ETIMEDOUT` |
| 64 | `rwnx_cmd_mgr_init()` 不返回错误 | `rwnx_cmds.c` | 返回类型改为 `int`，workqueue 创建失败返回 `-ENOMEM` |
| 65 | `in_softirq()` 弃用 API（2 处） | `rwnx_bfmer.c`, `aicbluetooth_cmds.c` | 始终进程上下文，改用 `GFP_KERNEL` |
| 66 | `in_interrupt()` 弃用 API（2 处） | `rwnx_tx.c`, `aic_br_ext.c` | `rwnx_tx.c` 用 `GFP_KERNEL`；`aic_br_ext.c` 用 `GFP_ATOMIC`（持锁） |
| 67 | `in_interrupt()` 在 `aicwf_bus_init()` | `aicwf_txrxif.c` | 已正确使用 `GFP_KERNEL`，无需修改 |
| 68 | load_fw probe `vfree(tx_buf/rx_buf)` | `aic_load_fw/aicwf_usb.c` | 嵌入式数组，非 bug；给 `aicwf_rx_deinit()` 添加 NULL 保护 |
| 69 | `ret = ENOMEM` 符号错误 | `aicwf_usb.c` (fdrv+load_fw) | `ret = -ENOMEM`（正值被当作成功返回） |
| 70 | `rwnx_send_msg1()` msg 泄露 | `rwnx_msg_tx.c` | cmd_malloc 失败时添加 `kfree(msg)` |
| 71 | `aicwf_usb_submit_rx_urb()` GFP_ATOMIC | `aicwf_usb.c` | 进程上下文改用 `GFP_KERNEL` |
| 72 | `WARN_ON(1)` 无条件 backtrace | `rwnx_main.c` (3 处) | `WARN_ON_ONCE(1)` 避免日志刷屏 |
| 73 | `request_firmware()` NULL 设备指针 | `rwnx_platform.c`, `aicbluetooth.c` | 传递实际 `struct device *` |
| 74 | `aicwf_usb_tx_flowctrl()` NULL deref | `aicwf_usb.c` | `flow_ctrl:` 标签添加 `rwnx_hw` NULL 检查 |
| 75 | `aicwf_process_rxframes()` GFP_ATOMIC | `aicwf_txrxif.c` | RX 处理线程改用 `GFP_KERNEL` |

**审查结论：此前提供的 issues/risk 清单中有 3 项经代码验证为**不正确**：
- `system_reboot()` **不会**触发内核紧急重启（只是写 firmware 寄存器）
- `rwnx_build_bcn()` 不存在 double-free（旧 head 已正确释放，新 head 正常保存）
- `p2p_alive_timer_count > 2` **不是**死代码（2 秒无 P2P 活动即触发，符合 AIDEN workaround 意图）

## 10. 关键 Commit 清单

| Commit | 说明 |
|--------|------|
| `179659e` | 原始内核 7.0 兼容性补丁（cfg80211 API、timer API 等） |
| `ad2bb56` | 修复 `aic8800_fdrv` Makefile 编译问题（`KBUILD_EXTRA_SYMBOLS` + shell test bug） |
| `e9af79d` | 修复 RX URB 丢失 bug：workqueue 重新提交 + 单点失败 continue |
| `e38c12a` | 添加 endpoint halt 自动恢复（`-EPIPE` → `usb_clear_halt`） |
| `9c3a545` | 从 `aic_load_fw` 移除 TP-Link Wi-Fi PID，防止固件状态损坏 |
| `9f8bc1e` | 为 TP-Link D80 启用 RX 聚合（`aicwf_usb_rx_aggr = true`） |
| `e5a2a30` | 允许单接口 USB 设备绕过接口数量检查（DC→DW fallback + D81/DW bypass） |
| `2578c26` | 将 TP-Link `2357:014e` 从 DW 改回 D81，解决 MSG IN EP 缺失导致的系统 hang |
| `a5ddce1` | **代码审查批量修复**：GFP_KERNEL irq 修复、vfree、scan 堆溢出、UAF、栈溢出等 10 项 |
| `7f64452` | **Batch 2**：MSG RX URB drain、free_urb list race、NULL guard（exit/suspend/send_pkt） |
| `37b5477` | **Batch 3**：BUG_ON→WARN_ON、system_reboot→ENODEV、fw_loaded race→atomic、mdelay→msleep |
| `c8eca83` | **Batch 4**：剩余 BUG_ON→WARN_ON、USB PID handler、usb_alloc_urb GFP、SDIO/BT mdelay |
| `a1d15a6` | **Batch 5**：down_trylock、spin_lock_bh leak、TX buffer leak、mdelay while holding lock |
| `3a86c83` | **Batch 6**：down_timeout、rwnx_close 继续清理、rx/tx_priv probe leak、零包 TX 日志抑制 |
| `1a251db` | **Batch 8 (ISSUES.md batch 7)**：MODULE_IMPORT_NS 版本守卫、零长度 URB、bus_stop 取消 URB、send_sig→kthread_stop、msleep_interruptible、request_irq dev_id、tx_post_list/msg_rx_free_list 泄露修复 |
| `cfab1b6` | **Batch 9**：启用 `request_firmware()` 替代 `filp_open`/`kernel_read`，移除 `get_fs`/`set_fs` |
| `9b5193c` | **Batch 10**：semaphore→mutex（4/5）、load_fw USB ID 表补全、`g_rwnx_plat` 竞争/UAF 修复 |
| `2bb0b40` | **Batch 11**：`in_interrupt()` 弃用修复、`msleep` 阻塞、GFP_ATOMIC 误用修复 |
| `3075d41` | **Batch 12a**：剩余 debug print 清理 |
| `a6b68b4` | **Batch 12**：更新 ISSUES.md、ANALYSIS.md、INSTALL.md、TROUBLESHOOTING.md |
| `dd2603c` | **Batch 12b**：load_fw probe `GFP_ATOMIC` → `GFP_KERNEL`；`aicwf_tcp_ack.c` NULL deref |
| `dcda01d` | **Batch 12c**：`request_firmware()` 路径未检查 `vmalloc()`（OOM 崩溃） |
| `bb0e401` | **Batch 13**：`rwnx_build_bcn()` 不一致状态、`cfg80211_disconnected` 持锁、`scanning`/`p2p_working` `READ_ONCE`/`WRITE_ONCE` |
| `80f2a46` | **Batch 14**：chipmatch goto NULL deref、RX/MSG RX buffer 泄露、`align_data` 内存泄露、userconfig parser 栈溢出 |
| `d964083` | **Batch 15**：cmd_malloc NULL deref、spin_unlock_bh 不匹配、TX CFM buffer 大小、rwnx_plat 泄露、msg_zalloc GFP 标志、usb_submit_urb GFP 标志、MODULE_SOFTDEP |
| `20642d2` | **Batch 16**：probe 双释放 rx_priv、align_data 错误路径 kfree skb、线程状态轮询超时、cmd_mgr_init 错误返回、in_softirq/in_interrupt 弃用清理 |
| `b97f98f` | **Batch 17**：ENOMEM 符号错误、msg 泄露、GFP_ATOMIC skb 分配、WARN_ON(1) 日志刷屏、request_firmware NULL 设备指针、rwnx_hw NULL 检查、RX 线程 GFP_ATOMIC |

**总体结论：这是一个**功能完整、兼容性良好但代码量较大**的商用 FullMAC 驱动。在正确配置系统环境并应用上述补丁后，可以在 Fedora 43 / Linux 7.0 上稳定工作。
