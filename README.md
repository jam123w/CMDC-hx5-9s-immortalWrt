# CMDC HX5-9s → ImmortalWrt

中国移动 HX5-9s（板号 F627 V6.0）的 ImmortalWrt 25.12-SNAPSHOT（内核 7.3.7）移植仓。GitHub Actions 手动触发构建，产出可直接刷入的镜像；仓库不含任何原厂固件。

## 1. 硬件



| 项目 | 规格                                                            |
| -- | ------------------------------------------------------------- |
| 主控 | ZXIC ZX279133，双核 Cortex-A53，集成 NPU 转发引擎 + BTTL SEC 加密引擎       |
| 光口 | XG-PON（SG351 光组件，UX3361 校准），无 WiFi                            |
| 内存 | 512MB DDR3                                                    |
| 存储 | 256MB SLC NAND，Toshiba TC58BVG1S3HTA00，2KB page / 128KB erase |
| 面板 | 4 × RJ45 全千兆，无 2.5G 口                                         |
| 串口 | ttyAMA0，115200 8N1                                            |

与同门 aLite 的唯一实质差异：lan1 的 PHY 走 `phy10`，aLite 为 `rtl8221b`。

## 2. 当前状态（2026-12-06 实机）

已跑通：



* **PON 注册上线**：XG-PON / CMCC，OMCC `0xb4`，状态 O5，ONU-ID 17，T-CONT / GEM / VLAN = 1 / 6 / 5。光组件为 **UX3361**，校准文件在 `GN28L95_datas/UX3361.ini`（目录名是 OEM 历史遗留，与芯片型号无关）

* **PPPoE 拨号**：`pon.101` 正常拿到地址，IPv4 + IPv6 双栈，PD 前缀正常下发

* **NPU 硬件加速**：转发全程走硬件流表。实测 20 秒窗口硬件表增量 680MB，对应下行 428 / 上行 156 Mbps，CPU 软中断占用约 13%，双核余量充足

* **IPTV 二层桥**：`br-iptv = lan2 + pon.102 + pon.3900`，纯桥接、不做路由，组播直通，PPU 硬件加速就绪

* 四口灯（`green:lan1..4`）与 `power / pon / los / net` 全部工作，后三个由 `zte-pond` 驱动

* 7Dollar 主题、USB（U 盘 / 读卡器）、apk、dropbear、防火墙、NTP 正常

* UBIFS overlay 持久化，断电重启配置不丢

已知限制：



* 无 2.5G 口，硬件本身没有

* CPU 无 ARMv8 加密指令（无 `aes` / `pmull` / `sha1` / `sha2`），用户态加解密全靠软件；板载加密引擎只服务内核 crypto API（IPsec /kTLS/ OpenVPN DCO），用户态代理用不上

* NAND ECC 为 4bit/512B，由硬件 strap 决定，低于芯片规格要求的 8bit，保持不改（理由见第 6 节）

## 3. 构建

Actions → `build-hx5-9s` → **Run workflow**。push 不触发。



* Runner：`ubuntu-24.04`（22.04 托管机会长时间排队）

* 全量约 30–50 分钟，命中 `actions/cache` 后明显更快

* 上游 pin 在 `fxfall/ZWRT@52bf241c75b60291fa99f202a2244531cb80ed15`，所有改动以 patch 形式在 workflow 步骤内注入，不改上游仓库

产物 `hx5-9s-images`：



* `*-initramfs.itb` — 串口 TFTP + `bootm` 在 RAM 里跑，不写 flash

* `*-sysupgrade` — 网页 / 命令行升级落盘用（当前约 15MB）

* `.config`、`build.log` — 自检与排错

构建门禁，任一 `::error::` 都不要刷：



* `PROFILE_GATE` 选中 `cmdc_hx5-9s`，不能是 aLite

* `BOARD_GATE` 镜像内 DTB `compatible` = `cmdc,hx5-9s`

* `SIZE_GATE` 镜像 < 28MB（U-Boot `tftpboot` 单次上限 32MB）

* `KCONFIG_GATE` `CMDLINE_FORCE` 未开、`PANIC_TIMEOUT=30`

* `LABEL_GATE` DTS 无带连字符的 DT label（`dtc` 只认 `[A-Za-z_][A-Za-z0-9_]*`）

* `THEME_GATE` / `LEDCFG_GATE` rootfs 内含 7Dollar 主题与 `05-leds-hx5`

## 4. 刷机

**A. LuCI 网页升级**（最常用）：系统 → 备份 / 刷写固件 → 上传 sysupgrade 包。跨版本别勾 "保留配置"；overlay 是独立卷，同版本微调可保留。

**B. 命令行**：



```
# PC 侧先起 HTTP 服务，板端没有 tftp 客户端，只能 wget
wget -O /tmp/sysup.bin http://<PC_IP>:8000/<sysupgrade 包>
sysupgrade -n /tmp/sysup.bin
```

两条路都走 `zte_zxboot_ubi_do_upgrade`：校验 FIT → 擦写 `kernel1` → `ubiformat mtd7` → 写 rootfs 卷 → 保留 `rootfs_data` → 重启。

**C. 串口 + U-Boot + TFTP**（系统起不来时唯一的路）：



```
tftpboot 0x84000000 hx5s_v5fix.bin
bootm 0x840001e0
```

U-Boot 不支持 `booti` / `iminfo`，只认 FIT；`fdt print` 会报 `FDT_ERR_BADSTRUCTURE`。首次落盘需设一次 bootargs：



```
setenv bootargs console=ttyAMA0,115200n8 ubi.mtd=7 rootfstype=squashfs ro rootwait rdinit=/sbin/init
saveenv
```

## 5. 分区与备份

`/proc/mtd` 8 条，与原厂一致：



```
mtd0 boot            00200000  @0x0000000
mtd1 ubiconcat0      02000000  @0x0200000
mtd2 kernel1         02000000  @0x2200000
mtd3 others          00600000  @0x4200000
mtd4 parameter tags  00400000  @0x4800000
mtd5 ubiconcat1      0b300000  @0x4c00000
mtd6 GN25L95_datas   00100000  @0xff00000
mtd7 ubi             0d300000  （ubiconcat0 + ubiconcat1 拼接）
```

分区布局未改，但内容已被替换：`mtd2` 是本项目的 FIT，`mtd7` 覆盖了原 `kernel0` 与 `usercfg / middleware / wlan / phoneapp / osgi / plugin_data` 整片，只含 `rootfs` + `rootfs_data` 两个卷。`mtd0 / mtd4 / mtd6` 未动，是仅存的带原厂数据的分区。

**刷机前一定先做备份**（约 260MB）：



```
mkdir -p /mnt/usb/bk
for i in 0 1 2 3 4 5 6 7; do
  dd if=/dev/mtd$i of=/mnt/usb/bk/mtd$i.bin bs=64k
  md5sum /mnt/usb/bk/mtd$i.bin
done
```

其中 `mtd4`（出厂硬件信息）与 `mtd6`（光模块校准）是 PON 参数的唯一来源，优先保这两份。

## 6. 已知坑

**NAND ECC 4bit**：驱动从 boot-ctrl strap 自动选择，DTS 无 `nand-ecc-strength` 可调。改成 8bit 会让原厂用 4bit 写进 `mtd4 / mtd6` 的数据读不出来，等于毁掉 PON 参数，所以保持 4bit。原厂固件同样跑 4bit 多年，SLC + 家庭写入量下风险很小。判定线：出现 `UBIFS error ... bad node` 或坏块快速增长再回头处理。

**LED**：保留配置刷机时 `/bin/config_generate` 会因配置已存在直接退出，`/etc/board.d/01_leds` 不执行，四个口灯全灭。镜像里靠 `/etc/uci-defaults/05-leds-hx5` 首启幂等补齐。另外**不要**给 `green:net / green:pon / red:los` 写 UCI，否则 `zte-pond` 会主动让位，这三个灯就不再反映光路状态。

**空间**：`mtd7` 可用 204MB，扣掉 rootfs 7.3MB、UBIFS journal 与保留区后，实际 `df` 报告 175.9M 总量 / 171.2M 可用。`/rom` 显示 100% 是 squashfs 压满的正常现象。

**无害告警**：`UBI error: cannot attach mtd7`（preinit 阶段重复 attach）、`block: unable to load configuration`、`overlayfs: null uuid in non-single lower fs`、`dropbear: Failed listening on '22': Address not available`（启动早期还没 IP）、`nand: ECC too weak`（见上）。均属正常噪音。

## 7. 回滚



| 目标             | 操作                                                  |
| -------------- | --------------------------------------------------- |
| 回到 initramfs 版 | 串口进 U-Boot 改 `bootcmd`，把 initramfs 写回 `kernel1`     |
| 回到原厂 4.19      | `kernel1` 写原厂备份，`others` 偏移 `0x2c` 由 `'1'` 改回 `'0'` |
| 整机复原           | 7 个分区镜像按原 offset 全部写回，`mtd4 / mtd6` 必须同时回 4bit 版本   |

原厂 `kernel1` 基线 sha256：



```
FC88978D318B52C21E76A7F2369678361B413D5483ABF3864898D8E32343062E
```

## 8. 注意



* 不要动 `mtd0`（U-Boot）与 `mtd4`（parameter tags），动了会变砖且无法用 sysupgrade 修复

* 本项目仅用于自有设备的兼容性研究，不含任何厂商固件或运营商配置数据