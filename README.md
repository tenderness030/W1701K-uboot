# AN7581 HTTP Recovery U-Boot

> 项目索引页：源码、CI、Release 与固件都在 [`tenderness030/http-uboot-w1701k`](https://github.com/tenderness030/http-uboot-w1701k)（[`YYH2913/http-uboot`](https://github.com/YYH2913/http-uboot) 的 AN7581 板级移植 fork）。单一源码树同时支持 W1701K 与 W1700K，这里只提供入口与下载直链。

## 适用设备

| 板卡 | 端口配置 | 状态 |
| --- | --- | --- |
| Gemtek / Q Fiber **W1701K** | Airoha AN7581，双 2.5G LAN 口，512 MiB SPI-NAND | 真机实测通过 |
| Gemtek / Q Fiber **W1700K** | Airoha AN7581，双 10G（1 WAN + 1 LAN）+ 双千兆（均 LAN），512 MiB SPI-NAND | **初版 · 未经实机测试** |

两者与 XR1710G 的 UBI 分区布局一致。

## 功能

- Web 恢复界面 `http://192.168.255.1`，内置 DHCP server（第三方系统待 LED 亮起后长按 reset 进入；原厂 W1701K 需先设置 `bootcmd` 使其默认引导进 chainloader）；
- 上传固件写 `ubi:fit`，支持 **UBI 2.0 / 1.5 / 1.0** 三种布局；
- `/backup.html` 只读备份整片 SPI-NAND 数据区或单个 MTD 分区；
- `/upload/uboot` 在线刷写 chainloader；
- U-Boot 命令行、`mtd`/`ubi` 卷操作、环境变量 `saveenv` 可用。

> Web 恢复能力沿用上游 http-uboot，本 fork 只做板级移植。上游原生功能详见[上游仓库](https://github.com/YYH2913/http-uboot)。

## 实测验证

W1701K 真机全功能实测：静态页/API、整片与分区备份、`/upload/uboot` 刷写、U-Boot 命令行均通过；Linux 正常启动到 `VFS: Mounted root`（`br-lan 192.168.6.1/24`）。**W1700K 无真机实测**。详细结果见源码仓库 README。

## 发布版本

| 版本 | 板卡 | 状态 |
| --- | --- | --- |
| `w1701k_261202` | W1701K | 真机实测 |
| `w1700k_261202` | W1700K | 初版 · 未实机测试 |

历史版本：`w1701k_261201`（12.01 修复版）、`w1701k_261129`（初版）。所有版本均在 [Releases](https://github.com/tenderness030/http-uboot-w1701k/releases) 页。

## 下载

Release 页面：https://github.com/tenderness030/http-uboot-w1701k/releases

| 文件 | 说明 | 状态 |
| --- | --- | --- |
| `w1701k-chainloader-slot.bin` | W1701K 写入 `0x600000` 的完整 slot | 真机实测 |
| `w1700k-chainloader-slot.bin` | W1700K 写入 `0x600000` 的完整 slot | **未实机测试** |
| `SHA256SUMS` | 两板镜像校验清单 | — |

下载后校验：`sha256sum -c SHA256SUMS`

## 刷写摘要

### 刷写准备

刷写前先在一级 U-Boot `ECNT>` 下设置环境变量（原厂/第三方写法相同）：

```sh
setenv loadaddr 0x81800000
setenv fdt_high 0xac000000
setenv bootcmd 'flash read 0x602100 0x4000000 $loadaddr; bootm'
saveenv
```

**命令行刷写**：在一级 U-Boot `ECNT>` 下把 slot 载到 RAM `0x81800000`——串口用 `loadx` 经 XMODEM 传；网络用 TFTPD（PC 接 W1701K **背面左侧网口**、开 tftpd，设 `ipaddr`/`serverip` 后 `tftp 0x81800000 w1701k-chainloader-slot.bin`，W1700K 换成对应文件名）。载到 RAM 后两者执行相同命令：

```sh
flash erase 0x600000 0x100000
flash write 0x600000 0x81800000 0x100000
reset
```

**HTTP 恢复页**：进入恢复态后访问 `http://192.168.255.1`，`POST /upload/uboot` 上传 slot，擦写并重启。第三方 OpenWrt 待 LED 亮起后长按 reset 进入；**原厂 W1701K 需先按上方「刷写准备」设置 `bootcmd` 使其默认引导进 chainloader**。

> ⚠️ **原厂系统默认 `bootflag=1`，开机直接进入系统、跳过了 U-Boot chainloader 引导**，需先设置好引导环境变量（见上方「刷写准备」）。

## 已知限制

- **W1700K 未经实机测试**，刷入前请备份 SPI-NAND 并准备串口/TFTP 救砖。
- W1701K 一级 ECNT 下**仅背面靠左的网口可用**（phy14 / GDM4 / fport4），这是硬件设定、U-Boot 侧不可切换；另一口 phy15 在恢复态无 link。Linux 启动后两个 2.5G 口均正常。W1700K 恢复模式同样仅一个口可用。

## 源码与上游

- 完整源码与移植说明：`tenderness030/http-uboot-w1701k`
- 上游（XR1710G）：`YYH2913/http-uboot`
