# W1701K HTTP Recovery U-Boot

> 本仓库是**项目索引页**：源码、CI、Release 与固件都存放在
> [`tenderness030/http-uboot-w1701k`](https://github.com/tenderness030/http-uboot-w1701k)
> （[`YYH2913/http-uboot`](https://github.com/YYH2913/http-uboot) 的 W1701K 移植版 fork）。
> 这里只提供入口与下载直链，不重复存放源码。

## 适用设备

Gemtek / Q Fiber **W1701K**：Airoha AN7581，双 2.5GbE，512 MiB SPI-NAND。
与 XR1710G / W1700K 的 UBI 分区布局一致。

## 功能

- 开机时长按reset进入 `http://192.168.255.1` Web 恢复界面，内置 DHCP server；
- 上传固件写 `ubi:fit`，支持 **UBI 2.0 / 1.5 / 1.0** 三种布局，布局错配在**擦写之前**拒绝；
- `/backup.html` 只读备份整片 SPI-NAND 数据区或单个 MTD 分区；
- `/upload/uboot` 在线刷写 chainloader，非法镜像被 magic 校验拒绝且不擦写 flash；
- U-Boot 命令行、UBI 卷、环境变量 `saveenv` 均可用。

版本按时间标识：**261129**（即 2026-11-29）。以上为 **261129** 真机全功能实测结果
（静态页/API、备份、刷 U-Boot、非法镜像、非法 layout、状态机恢复、U-Boot 命令行
全部通过，未发现新 bug）。

2026-12-01 二次审计修复 4 处移植遗留问题（网口灯/PHY 地址、UBI factory 卷保留、
校验文案与边界），已固化进 fork 仓库源码，详见其 README 的「二次审计修复」章节。

## 下载（release `w1701k_261129`）

Release 页面：https://github.com/tenderness030/http-uboot-w1701k/releases/tag/w1701k_261129

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `SHA256SUMS` | 183 B | 校验清单 |
| `w1701k-chainloader-slot.bin` | 927786 B | 写入 `0x600000` chainloader 分区的完整 slot（uImage shim + FIT） |
| `w1701k-chainloader.itb` | 919338 B | FIT 镜像 |

直链：

- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261129/SHA256SUMS
- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261129/w1701k-chainloader-slot.bin
- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261129/w1701k-chainloader.itb

下载后先校验：

```
sha256sum -c SHA256SUMS
```

## 刷写摘要

在一级 U-Boot `ECNT>` 下把 slot 刷入 `0x600000`，两种方式任选：

- **XMODEM**：`loadx` 经串口载入 slot 到 RAM；
- **TFTPD**：PC 开 tftpd，设 `ipaddr`/`serverip` 后 `tftp 0x81800000
  w1701k-chainloader-slot.bin` 下载到 RAM（默认仅 LAN 口网络可用）。

两者下载后均执行 `flash erase 0x600000 0x100000` + `flash write` + `cmp.b`
读回校验，再 `reset` 重启。详细命令见 fork 仓库根目录的移植说明 README。

## 已知限制

- 恢复模式**仅一个 2.5G 口可用**（默认 LAN/phy14，可用 `recovery_fport=2` 切到 WAN）：
  dual-service 代码被 `keep-first-stage-link` gate 成死代码，且 WAN PHY 未在 U-Boot 侧
  加载 EN8811H MD32 固件；Linux 启动后两个网口均正常。此 gate 与 OpenWrt 的
  WAN/LAN 划分无关（后者由内核 DTS + `02_network` 决定）。
- 网口指示灯是 EN8811H PHY 内部 LED（led@0 绿/led@1 琥珀，经 MDIO），
  由 Linux PHY 驱动控制；恢复态用 DTS aliases 状态灯指示。
- 恢复页对非法上传仍返回 HTTP 200 + `fail.html`（不写 flash，属 UX 小瑕疵）。

## 源码与上游

- 完整源码与移植说明：`tenderness030/http-uboot-w1701k`
- 上游（XR1710G）：`YYH2913/http-uboot`
