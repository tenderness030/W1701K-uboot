# W1701K HTTP Recovery U-Boot

> 项目索引页：源码、CI、Release 与固件都在 [`tenderness030/http-uboot-w1701k`](https://github.com/tenderness030/http-uboot-w1701k)（[`YYH2913/http-uboot`](https://github.com/YYH2913/http-uboot) 的 W1701K 移植版 fork）。这里只提供入口与下载直链。

## 适用设备

Gemtek / Q Fiber **W1701K**：Airoha AN7581，双 2.5GbE，512 MiB SPI-NAND。与 XR1710G / W1700K 的 UBI 分区布局一致。

## 功能

- 开机长按 reset 进入 `http://192.168.255.1` Web 恢复界面，内置 DHCP server；
- 上传固件写 `ubi:fit`，支持 **UBI 2.0 / 1.5 / 1.0** 三种布局，错配在擦写之前拒绝；
- `/backup.html` 只读备份整片 SPI-NAND 数据区或单个 MTD 分区；
- `/upload/uboot` 在线刷写 chainloader，非法镜像 magic 校验拒绝且不擦写 flash；
- U-Boot 命令行、`mtd`/`ubi` 卷操作、环境变量 `saveenv` 可用。

## 实测验证

真机全功能实测：静态页/API、整片与分区备份、`/upload/uboot` 刷写、非法镜像与非法 layout 拒绝、连续错配后状态机恢复、U-Boot 命令行均通过；Linux 正常启动到 `VFS: Mounted root`（`br-lan 192.168.6.1/24`）。详细结果见 fork 仓库 README。

## 下载（release `w1701k_261201`）

Release 页面：https://github.com/tenderness030/http-uboot-w1701k/releases/tag/w1701k_261201

| 文件 | 说明 |
| --- | --- |
| `SHA256SUMS` | 校验清单 |
| `w1701k-chainloader-slot.bin` | 写入 `0x600000` chainloader 分区的完整 slot（uImage shim + FIT） |
| `w1701k-chainloader.itb` | 裸 FIT 镜像 |

直链：

- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261201/SHA256SUMS
- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261201/w1701k-chainloader-slot.bin
- https://github.com/tenderness030/http-uboot-w1701k/releases/download/w1701k_261201/w1701k-chainloader.itb

下载后校验：`sha256sum -c SHA256SUMS`

## 刷写摘要

分两类：命令行刷写（XMODEM / TFTPD 二选一）或 HTTP 恢复页刷写。slot 均写入 `0x600000`。

**命令行刷写**：在一级 U-Boot `ECNT>` 下把 slot 载到 RAM `0x81800000`——串口用 `loadx` 经 XMODEM 传；网络用 TFTPD（PC 开 tftpd，设 `ipaddr`/`serverip` 后 `tftp 0x81800000 w1701k-chainloader-slot.bin`，默认仅 LAN 口可用）。载到 RAM 后两者执行相同命令：

```sh
flash erase 0x600000 0x100000
flash write 0x600000 0x81800000 0x100000
cmp.b 0x600000 0x81800000 0x100000
reset
```

**HTTP 恢复页**：开机长按 reset 进 `http://192.168.255.1`，`POST /upload/uboot` 上传 slot，校验 magic 后擦写并重启。详细命令见 fork 仓库 README。

## 已知限制

- 恢复模式仅一个 2.5G 口可用（默认 LAN/phy14，可用 `recovery_fport=2` 切到 WAN）；Linux 启动后两个网口均正常。此限制与 OpenWrt 的 WAN/LAN 划分无关。
- 网口指示灯为 EN8811H PHY 内部 LED（led@0 绿 / led@1 琥珀，经 MDIO），由 Linux PHY 驱动控制；恢复态用 DTS aliases 状态灯指示。
- 非法上传返回 HTTP 200 + `fail.html`（不写 flash）。

## 源码与上游

- 完整源码与移植说明：`tenderness030/http-uboot-w1701k`
- 上游（XR1710G）：`YYH2913/http-uboot`
