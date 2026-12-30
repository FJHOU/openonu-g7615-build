# openonu-g7615-build

基于上游 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU)（Linux 7.4，ZX279133/ZX279132）的**单机型云编译仓库**：只编 ZTE G7615，仓库里只有 1 个 workflow + 1 个 config，每次运行现 clone 上游源码编译并发布 Release，不需要 Fork 上游。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `configs/g7615.config` | 唯一配置：`CONFIG_TARGET_zte=y` / `CONFIG_TARGET_zte_zx279133=y` / `CONFIG_TARGET_zte_zx279133_DEVICE_zte_g7615=y`，其余机型都不选 |
| `.github/workflows/build-g7615.yml` | 释放磁盘 → clone 上游 → 恢复 ccache → feeds update/install → 生成 .config 并硬校验"启用机型数=1" → 下载 → 编译 → 只收 zte_g7615 产物 → 发 Release |

## 怎么跑

1. 打开 **Actions → Build OpenONU G7615 → Run workflow**，`ccache` 保持勾选。
2. 编完去 **Releases**，取 `*-zte_g7615-squashfs-sysupgrade.bin`（同目录还有 initramfs 与 sha256sums）。
3. 首次进 OpenONU 建议先用 initramfs 验证，再刷 sysupgrade 落盘。

push 到 `master` 也会自动触发（改 README 不触发）。

## 和官方 build-zte.yml 的差别

| 项 | 官方 build-zte.yml | 本仓库 |
| --- | --- | --- |
| 机型 | 17 个一起编 | 只编 zte_g7615 |
| 耗时 | 数小时 | 单机型，约 1–2 小时（有 ccache 更快） |
| 配置 | 每个机型现场拼 .config | 直接 cp `configs/g7615.config` |
| 产物 | 34 个 bin/initramfs | 只留 G7615 的 bin/initramfs/manifest |
| 校验 | 17 个产物断言 | 断言"启用机型数=1"且必须是 zte_g7615 |

## 配置里装了什么

PON/NPU 原生栈（`kmod-zte-npu`、`zte-pon-tools`、`luci-app-zte-pon`、`zte-sqm`、`zte-iptv`）、`dnsmasq-full` + `smartdns`、组播转发 `msd_lite`/`omcproxy`、USB 打印（`p910nd`）、FullCone、Wi-Fi 6/FTTR/mesh（`=m`，随设备包落盘）、OpenONU 主题、中文 LuCI。

按需去掉：dae / honk / tailscale / samba4 / v2ray-geoip / v2ray-geosite、USB 存储与文件系统驱动（`kmod-usb-storage`、`kmod-fs-*`、`block-mount` 等）、WireGuard 等代理类组件，以及只为 dae 服务的 tproxy 内核项。

## 刷机注意

- 分区布局为 **Syzygy dual-UBI**，需要对应的 U-Boot；从其它固件（如 ZWRT）跨过来前先备份关键分区（`parameter tags`、`wlan`、校准备份），并先 `sysupgrade -T` 试跑。
- 光口问题：上游 release notes 里列有 "Retained 7615 TX Laser & Optical Fixes"（`zte-pon-tools r35`、`opsd-gpios` 极性修正等）。若仍报 LOS，先看 `ubus call luci.zte-pon status` 的 `LOS/OPSD/RX`，再 `i2cdump -y 0 0x51` 读 A2h 的 RX ADC 判断模块是否真有光。
