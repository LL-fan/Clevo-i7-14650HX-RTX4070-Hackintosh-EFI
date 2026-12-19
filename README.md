# Clevo i7-14650HX + RTX 4070 Laptop Hackintosh OpenCore EFI (macOS 26 Tahoe)

适用于蓝天（Clevo）模具 **Intel Core i7-14650HX + NVIDIA GeForce RTX 4070 Laptop** 笔记本的 **OpenCore 1.0.8 RELEASE** 引导，实测运行于 **macOS 26.7.4 (Tahoe / Build 25G429)**。

> **安全提示**：本仓库 `EFI/OC/config.plist` 中的三码（`MLB`、`ROM`、`SystemSerialNumber`、`SystemUUID`）已脱敏处理。使用前请务必用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 重新生成 `MacBookPro16,2` 三码并填入 `PlatformInfo -> Generic`。

---

## 硬件配置

| 组件 | 型号 / 规格 | 驱动方案 |
| :--- | :--- | :--- |
| **模具 / 主板** | Clevo 蓝天模具 (`0x1558`) | OpenCore `1.0.8 RELEASE` |
| **CPU** | Intel Core i7-14650HX (16C / 24T) | `CpuTopologyRebuild 2.0.2` + `RestrictEvents 1.1.7` + `SSDT-PLUG-ALT` |
| **GPU** | NVIDIA GeForce RTX 4070 Laptop 8GB (2560×1600 @ 165Hz) | NullMoth `1401` (`NVRM` / `NVAccel` `3.4.1`，Metal 4 硬件加速) |
| **声卡** | Realtek ALC245 + NVIDIA HDMI/DP | NullMoth `NMXAudio 1.0.0`（注意系统声音选择 `Internal Analog` 为内置扬声器） |
| **无线网卡** | Intel Wi-Fi 6E AX211 (`8086:7A70`) | `AirportItlwm-Tahoe 2.4.0-alpha`（**原生菜单栏 Wi-Fi**，支持 Wi-Fi 6 `itlwm_he=1`） |
| **蓝牙** | Intel AX211 Bluetooth (`8087:0033`) | `BlueToolFixup 2.7.3` + `IntelBluetoothFirmware 2.5.4` + `IntelBTPatcher 2.5.4`（`HS09=255` 内建端口） |
| **有线网卡** | Realtek RTL8111 | `RealtekRTL8111 3.0.4` |
| **电池管理** | 内建电池 (`BAT0`) | `ECEnabler 1.0.6` + `SMCBatteryManager 1.3.9` |
| **键盘 / 触控板** | PS/2 键盘 + I2C HID 触控板 | `VoodooPS2Controller 2.3.7` + `VoodooI2C 2.9.1` + `VoodooI2CHID` |
| **USB 定制** | XHCI 端口映射 | `USBToolBox 1.2.0` + `UTBMap.kext`（`HS09` 已映射为 `Internal 255`） |
| **SMBIOS** | `MacBookPro16,2` | `ProcessorType = 3841`（正常显示 `Intel Core i7-14650HX`） |

---

## 功能状态

- [x] **OpenCore 1.0.8 RELEASE**（5 秒引导超时，辅助工具默认隐藏，按空格键展开）
- [x] **RTX 4070 Laptop Metal 4 图形加速**（2560×1600 @ 165Hz，搭配 NullMoth `1401` 驱动）
- [x] **原生 Wi-Fi**（`en0` 内建，无需 HeliPort，无需 OCLP 破封系统快照）
- [x] **原生蓝牙**（固件正常加载，不阻止系统睡眠）
- [x] **有线网卡**（`en1` 内建）
- [x] **内置扬声器 / 耳机 / HDMI 音频输出与麦克风输入**
- [x] **电池电量百分比与充放电状态**
- [x] **I2C 触控板多指手势、键盘与屏幕亮度快捷键**
- [x] **CPU 变频（`X86PlatformPlugin`）与正确型号显示**

---

## 使用说明

1. **生成自己的三码**：
   使用 `GenSMBIOS` 为 `MacBookPro16,2` 生成新的 `MLB`、`SystemSerialNumber`、`SystemUUID` 和 `ROM`，替换 `EFI/OC/config.plist` 中对应字段。
2. **关于显卡与声卡驱动**：
   本 EFI 配合 **NullMoth `1401` (v3.4.1)** 使用（`WhateverGreen.kext`、`AppleALC.kext`、`SimpleHDA.kext` 已禁用，避免冲突）。请确保已安装对应的 NullMoth 系统扩展（`/Library/Extensions`）。
3. **首次引导**：
   替换 EFI 后建议在 OpenCore 引导菜单按 **空格键** → 选择 **Reset NVRAM** 再进入 macOS。
4. **推荐的笔记本睡眠参数**（进入系统后在终端执行）：
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 womp 0 tcpkeepalive 0
   ```
5. **备用 Wi-Fi 方案**：
   `EFI/OC/Kexts/itlwm.kext` 仍保留为禁用状态；如某次系统小版本升级导致 `AirportItlwm.kext` 异常，可临时禁用 `AirportItlwm.kext` 并启用 `itlwm.kext` + HeliPort 过渡。

---

## 致谢

- [Acidanthera](https://github.com/acidanthera)（OpenCorePkg、Lilu、VirtualSMC、BrcmPatchRAM、RestrictEvents、NVMeFix、VoodooPS2、BrightnessKeys）
- [laobamac/itlwm](https://github.com/laobamac/itlwm)（`AirportItlwm-Tahoe` 原生 Wi-Fi 适配）
- [lshbluesky/IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware)（`v2.5.4` macOS 26 Tahoe 蓝牙适配）
- [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler)、[Mieze/RTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X)、[b00t0x/CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)、[USBToolBox](https://github.com/USBToolBox/kext)、[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- NullMoth (`1401`)
