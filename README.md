# Clevo i7-14650HX + RTX 4070 Laptop Hackintosh OpenCore EFI (macOS 26 Tahoe)

适用于蓝天（Clevo）模具 **Intel Core i7-14650HX + NVIDIA GeForce RTX 4070 Laptop** 笔记本的 **OpenCore 1.0.8 RELEASE** 引导，实测运行于 **macOS 26.7.4 (Tahoe / Build 25G429)**。

当前版本 **v1.1.0**（2026-12-20）。可从 [Releases](https://github.com/LL-fan/Clevo-i7-14650HX-RTX4070-Hackintosh-EFI/releases) 下载打包好的 EFI。

> **安全提示**：本仓库 `EFI/OC/config.plist` 中的三码（`MLB`、`ROM`、`SystemSerialNumber`、`SystemUUID`）已脱敏处理。使用前请务必用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 重新生成 `MacBookPro16,2` 三码并填入 `PlatformInfo -> Generic`。

---

## 硬件配置

| 组件 | 型号 / 规格 | 驱动方案 |
| :--- | :--- | :--- |
| **模具 / 主板** | Clevo 蓝天模具 (`0x1558`) | OpenCore `1.0.8 RELEASE` |
| **CPU** | Intel Core i7-14650HX (16C / 24T) | `CpuTopologyRebuild 2.0.2` + `RestrictEvents 1.1.7` + `SSDT-PLUG-ALT` |
| **GPU** | NVIDIA GeForce RTX 4070 Laptop 8GB (2560×1600 @ 165Hz) | NullMoth `1401`（`NVRM` / `NVAccel` `3.4.1`，Metal 4 硬件加速）+ `NMTrust 1.0.0` |
| **声卡** | Realtek ALC245 + NVIDIA HDMI/DP | `SimpleHDA 1.0.3`（`layout-id = 11`）+ NullMoth `NMXAudio 1.0.0`（`nmxaudio=2`，仅 NVIDIA HDMI/DP） |
| **无线网卡** | Intel Wi-Fi 6E AX211 (`8086:7A70`) | `ForbiddenItlwm 0.8.0` + `BTLEAdvFixup 0.9.14`（**原生菜单栏 Wi-Fi、AWDL / 隔空投送**，Wi-Fi 6 `itlwm_he=1`） |
| **蓝牙** | Intel AX211 Bluetooth (`8087:0033`) | `IntelBluetoothFirmware 2.5.4` + `BlueToolFixup 2.7.3` + `BTLEAdvFixup 0.9.14`（`HS09=255` 内建端口，`-btleadv`） |
| **有线网卡** | Realtek RTL8111 | `RealtekRTL8111 3.0.4` |
| **电池管理** | 内建电池 (`BAT0`) | `ECEnabler 1.0.6` + `SMCBatteryManager 1.3.9` |
| **键盘 / 触控板** | PS/2 键盘 + I2C HID 触控板 | `VoodooPS2Controller 2.3.7` + `VoodooI2C 2.9.1` + `VoodooI2CHID` |
| **USB 定制** | XHCI 端口映射 | `USBToolBox 1.2.0` + `UTBMap.kext`（`HS09` 已映射为 `Internal 255`） |
| **SMBIOS** | `MacBookPro16,2` | `ProcessorType = 3841`（正常显示 `Intel Core i7-14650HX`） |

---

## 功能状态

- [x] **OpenCore 1.0.8 RELEASE**（5 秒引导超时，辅助工具默认显示 `HideAuxiliary = false`）
- [x] **RTX 4070 Laptop Metal 4 图形加速**（2560×1600 @ 165Hz，搭配 NullMoth `1401` 驱动）
- [x] **原生 Wi-Fi**（`en0` 内建，无需 HeliPort，无需 OCLP 破封系统快照）
- [x] **隔空投送 / AWDL**（`ForbiddenItlwm` + `BTLEAdvFixup`）
- [x] **原生蓝牙**（固件正常加载，不阻止系统睡眠）
- [x] **有线网卡**（`en1` 内建）
- [x] **内置扬声器 / 耳机 / NVIDIA HDMI 音频输出与内置麦克风输入**
- [x] **TCC 隐私权限正常**（麦克风 / 摄像头 / 录屏可正常弹窗授权）
- [x] **电池电量百分比与充放电状态**
- [x] **I2C 触控板多指手势、键盘与屏幕亮度快捷键**
- [x] **CPU 变频（`X86PlatformPlugin`）与正确型号显示**

---

## 使用说明

1. **生成自己的三码**：
   使用 `GenSMBIOS` 为 `MacBookPro16,2` 生成新的 `MLB`、`SystemSerialNumber`、`SystemUUID` 和 `ROM`，替换 `EFI/OC/config.plist` 中对应字段。
2. **驱动依赖**：
   本 EFI 需配合 **NullMoth `1401` (v3.4.1)** 的系统扩展使用（`/Library/Extensions` 中的 `NVRM`、`NVAccel`、`NMXAudio` 等）。`WhateverGreen.kext`、`AppleALC.kext` 已禁用，避免冲突；声卡使用已启用的 `SimpleHDA.kext`（`layout-id = 11`）与 `nmxaudio=2`（NVIDIA HDMI/DP 音频交给 `NMXAudio`）。
3. **首次引导**：
   替换 EFI 后，在 OpenCore 引导菜单选择 **Reset NVRAM** 再进入 macOS（`HideAuxiliary = false`，Reset NVRAM 等辅助工具默认显示）。
4. **推荐的笔记本睡眠参数**（进入系统后在终端执行）：
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 womp 0 tcpkeepalive 0
   ```
5. **升级 macOS 小版本前**：
   按 `ForbiddenItlwm` / `BTLEAdvFixup` 官方说明，先临时移除 `boot-args` 中的 `-btleadv` 并重启一次，再开始系统更新；升级完成后再加回 `-btleadv`。
6. **备用 Wi-Fi 方案**：
   `AirportItlwm.kext`、`itlwm.kext`、`IntelBTPatcher.kext` 仍保留在 `EFI/OC/Kexts` 中但已禁用。若 `ForbiddenItlwm` 方案异常，可禁用 `ForbiddenItlwm.kext`、`BTLEAdvFixup.kext`，改回启用 `AirportItlwm.kext` 与 `IntelBTPatcher.kext`；`itlwm.kext` 需配合 HeliPort 使用。

---

## 版本更新

### v1.1.0 — 2026-12-20

- **隔空投送 / AWDL**：新增 `ForbiddenItlwm 0.8.0` + `BTLEAdvFixup 0.9.14`（Tahoe），保留原生菜单栏 Wi-Fi 与 Wi-Fi 6 支持；`AirportItlwm.kext`、`itlwm.kext`、`IntelBTPatcher.kext` 保留但禁用。
- **原生音频**：启用 `SimpleHDA 1.0.3`（`layout-id = 11`），提供内置扬声器、耳机与内置麦克风输入；`nmxaudio=2` 让 `NMXAudio` 只接管 NVIDIA HDMI/DP 音频。
- **恢复 TCC 隐私权限**：移除 `amfi_get_out_of_my_way=0x1`、`amfi=0x80`、`ipc_control_port_options=0` 过时参数，由 `NMTrust.kext` 在保持原生代码签名的同时放行 NVIDIA 驱动，麦克风 / 摄像头 / 录屏授权弹窗恢复正常。
- **引导菜单与参数清理**：`HideAuxiliary = false`，辅助工具默认显示；移除已不再需要的 `-ibtcompatbeta`。
- 已通过 OpenCore 1.0.8 自带 `ocvalidate` 校验（`No issues found`）。

### v1.0.0 — 2026-12-19

- 首个公开版本：OpenCore 1.0.8 RELEASE、RTX 4070 Metal 4、原生 Wi-Fi、原生蓝牙、电池管理、有线网卡与 CPU 型号显示。

---

## 致谢

- [Acidanthera](https://github.com/acidanthera)（OpenCorePkg、Lilu、VirtualSMC、RestrictEvents、NVMeFix、VoodooPS2、BrightnessKeys）
- [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm)（`ForbiddenItlwm 0.8.0`、`BTLEAdvFixup 0.9.14`）
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)（`SimpleHDA 1.0.3`）
- [laobamac/itlwm](https://github.com/laobamac/itlwm)（`AirportItlwm-Tahoe` 原生 Wi-Fi 适配）
- [lshbluesky/IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware)（`v2.5.4` macOS 26 Tahoe 蓝牙适配）
- [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler)、[Mieze/RTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X)、[b00t0x/CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)、[USBToolBox](https://github.com/USBToolBox/kext)、[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- NullMoth (`1401`)
