# AIC8800 Linux Wi-Fi/BT Driver

AICSemi AIC8800 系列 combo Wi-Fi + Bluetooth Linux 内核驱动（非树内）。

## 简介

- **厂商**: AICSemi（爱科微）
- **芯片**: AIC8800 系列（Wi-Fi 6 / 802.11ax + BLE 5.x）
- **架构**: FullMAC — 802.11 状态机运行在固件中，驱动作为 Linux cfg80211 ↔ 固件之间的薄消息翻译层
- **版本**: rwnx v6.4.3.0 (release 2023_1212)

## 目录结构

```
├── linux_driver_sourcecode/     # 驱动源码
│   └── aic8800_linux_drvier/
│       ├── drivers/aic8800/
│       │   ├── aic8800_fdrv/    # FullMAC Wi-Fi 驱动
│       │   └── aic_load_fw/     # 固件加载器
│       ├── firmware/            # 固件二进制文件
│       ├── docs/                # 文档
│       └── install_setup.sh     # 固件安装脚本
├── AGENTS.md                    # Agent 指南
└── README.md
```

## 构建

```bash
cd linux_driver_sourcecode/aic8800_linux_drvier
make clean && make
```

产出模块：
- `aic8800_fdrv/aic8800_fdrv.ko`
- `aic_load_fw/aic_load_fw.ko`

## 使用方法

1. 加载固件模块：
```bash
insmod aic_load_fw.ko aic_fw_path=aic8800D80
```

2. 加载 FullMAC 驱动：
```bash
insmod aic8800_fdrv.ko
```

3. 卸载：
```bash
rmmod aic8800_fdrv
rmmod aic_load_fw
```

## 许可

此仓库为 AICSemi 原厂驱动的备份和研究用途。
