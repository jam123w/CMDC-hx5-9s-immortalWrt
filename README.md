# CMDC HX5-9s → OpenWrt / ImmortalWrt 固件构建

中国移动 HX5-9s（板号 F627 V6.0）的 ImmortalWrt 25.12-SNAPSHOT（内核 7.3.7）移植与构建仓。
GitHub Actions **手动触发**（`workflow_dispatch`），每次产出一份可直接刷入的镜像；仓库本身不含任何原厂固件镜像。

---

## 1. 目标硬件

| 项目 | 规格 |
|---|---|
| 主控 | ZXIC ZX279133 |
| 光口 | XG-PON（SG351），无 WiFi |
| 内存 | 512MB DDR3 |
| 存储 | 256MB Denali NAND，Toshiba TC58BVG1S3HTA00，SLC，2KB page / 128KB erase |
| 面板网口 | 4 × RJ45，全千兆，**无 2.5G 口** |
| 串口 | ttyAMA0，115200 8N1 |

和同门 aLite 的唯一实质差异：面板 1 号口 PHY 走 `phy10`（DTS 里 `port@0` 的 `phy-handle=<&phy10>`），aLite 改成 `&nppt` 指向 `rtl8221b`。**aLite 从未在真机验证过，不能当参照。**

---

## 2. 当前状态（2026-12-04 实机结论）

已验证可用：

- 面板 lan1 实测 `1000M/Full` 进 forwarding；lan2/3/4 走同一套 SMAC/DTS，结构一致，未逐一压测
- UBI 持久化启动：`squashfs` 只读根 + `ubifs` overlay 可写，**断电重启配置不丢**（写入 `/root/persist_marker.txt` 后断电验证仍在）
- LuCI、apk（apk-tools 3.0.5）、dropbear、防火墙、时间同步正常
- 稳定运行无内核异常：`dmesg` 里 `Call trace / Unable to handle / Oops` 计数为 0

未完成 / 已知限制：

- **PON 未注册**：驱动与守护进程全就绪，但物理光路未同步（见第 7 节）
- 无 2.5G 口（硬件没有，不是驱动问题）
- WiFi 相关 `zx279133_wifi_hw_reprogram_locked()` 已知会崩，用模块参数 `dbg_wifi_reprog=0` 关掉（本机无 WiFi 硬件，不影响功能）
- 吞吐：下行实测约 28Mbps（RX 方向偏慢，drop 96–297）、上行约 100Mbps；NAT / PPPoE / 多口互转未做压测
- NAT、wan 侧 PPPoE 尚未配置（当前按 LAN 交换机 + 主路由模式使用）

---

## 3. 构建

入口：Actions → `build-hx5-9s` → **Run workflow**。push 不会触发。

- Runner：`ubuntu-24.04`（`ubuntu-22.04` 的托管 runner 会长时间排队，实测卡在 "Waiting for a runner to pick up this job"）
- 18 个步骤，全量约 30–40 分钟；命中 `actions/cache` 后可显著缩短
- 上游固定 pin 在 `fxfall/ZWRT@52bf241c75b60291fa99f202a2244531cb80ed15`，所有改动均在 workflow 步骤内以 patch 形式注入，不改上游仓库

产物 artifact `hx5-9s-images` 包含：

- `*-initramfs.itb` — 串口 TFTP + `bootm` 在 RAM 里跑，不写 flash
- `*-sysupgrade` 包 — 网页 / 命令行升级落盘用
- `.config`、`build.log` — 自检与排错

**刷机前先看门**，任一 `::error::` 都不要刷：

| 门 | 判定 |
|---|---|
| `PROFILE_GATE` | 选中 `cmdc_hx5-9s`，且不能是 `cmdc_hx5-9salite` |
| `BOARD_GATE` | 镜像内 DTB `compatible` = `cmdc,hx5-9s` |
| `SIZE_GATE` | 镜像 < 28MB（U-Boot `tftpboot` 单次上限 32MB） |
| `KCONFIG_GATE` | `CMDLINE_FORCE` 未开（否则 `bootargs` 无效）、`PANIC_TIMEOUT=30` |

---

## 4. 刷写

### 方式 A：LuCI 网页升级（最常用）

前提：板子已经在跑本固件。

1. LuCI → 系统 → 备份 / 刷写固件
2. 选择 sysupgrade 包上传
3. 跨版本升级时**不要勾"保留配置"**；同版本微调可以勾，overlay（`rootfs_data` 卷）是独立卷，不会被覆盖

行为等价于命令行 `sysupgrade`，走 `target/linux/zte/base-files/lib/upgrade/platform.sh` 的 `zte_zxboot_ubi_do_upgrade`：校验 FIT 头 → 擦写 `kernel1` → `ubiformat` UBI → 写 `rootfs` 卷 → 保留 `rootfs_data` → 重启。

### 方式 B：命令行 sysupgrade

```sh
# 板子默认 192.168.1.1，PC 与板子同网段；PC 侧先起 HTTP 服务
wget -O /tmp/sysup.bin http://<PC_IP>:8000/<sysupgrade 包>
sysupgrade -n /tmp/sysup.bin        # -n = 不保留配置
```

实测日志顺序：`Erasing kernel1` → `Writing pure-FIT image` → `ubiformat mtd7` → 建 `rootfs`(61 LEB) + `rootfs_data`(1590 LEB) → 写 rootfs → 重启后 `ubiblock0_0 (rootfs) set to be root filesystem` → `mount_root: switching to ubifs overlay`。

> 板端**没有 tftp 客户端**，只有 `wget`。传文件走 HTTP。

### 方式 C：串口 + U-Boot + TFTP（当前系统起不来时唯一的路）

1. 串口 115200 8N1，进 U-Boot 提示符 `=>`（判定标准：整行 trim 后等于 `=>`）
2. PC 起 TFTP 服务（U-Boot 有 `tftpboot`）
3. 把 initramfs 拉到 RAM 直接跑（**不写 flash**）：

```
tftpboot 0x84000000 hx5s_v5fix.bin
bootm 0x840001e0
```

4. 进系统后按方式 B 落盘。

> U-Boot 没有 `booti`、没有 `iminfo`；`fdt print` 会报 `FDT_ERR_BADSTRUCTURE`；带 PE/EFI 头的 arm64 `Image` 不能 `bootm`，必须是 FIT。

### 首次落盘需要改一次 U-Boot env

```
setenv bootargs console=ttyAMA0,115200n8 ubi.mtd=7 rootfstype=squashfs ro rootwait rdinit=/sbin/init
saveenv
```

`rdinit=/sbin/init` 留着无副作用（内核会打印 `check access for rdinit=/sbin/init failed: -2, ignoring` 后忽略）。

---

## 5. 分区现状（重要）

`/proc/mtd` 8 条，名字与大小和原厂完全一致：

```
mtd0 boot            00200000   @0x0000000
mtd1 ubiconcat0      02000000   @0x0200000
mtd2 kernel1         02000000   @0x2200000
mtd3 others          00600000   @0x4200000
mtd4 parameter tags  00400000   @0x4800000
mtd5 ubiconcat1      0b300000   @0x4c00000
mtd6 GN25L95_datas   00100000   @0xff00000
mtd7 ubi             0d300000   （= ubiconcat0 + ubiconcat1 拼接）
```

**分区结构没改，但内容层面原厂固件已经不在板子上了**：

- `mtd2 kernel1` = 本项目的 FIT
- `mtd7 ubi` 覆盖了原 `kernel0` 槽（0x200000 起）以及 `usercfg / middleware / wlan / phoneapp0-1 / osgi0-1 / plugin_data`（0x4C00000 起），已整体 `ubiformat`，只含 `rootfs` + `rootfs_data` 两个卷
- `mtd3 others` 改了 1 个字节：偏移 `0x2c` 的 `BootImageNum` 由 `'0'` 改 `'1'`
- `mtd0 boot`（U-Boot）、`mtd4 parameter tags`、`mtd6 GN25L95_datas` 未动

所以**恢复原厂只能靠备份**（`flashbk/` 7 个分区镜像按原 offset 写回）。仓库不存放原厂镜像。

---

## 6. 空间账：为什么可用只有 175.9M

```
mtd7 raw                     211 MB
  − 3 个坏块 + 30 个保留 PEB
  = 1685 好 PEB × 124.0 KiB  = 204.0 MiB  ← UBI 可分配总量
      rootfs 卷        61 LEB =   7.3 MiB  （squashfs 只读，/rom 显示 100% 是压满的正常现象）
      rootfs_data 卷 1590 LEB = 192.5 MiB
```

192.5 MiB 也不是全给用户，UBIFS 还要扣：

- journal（日志区）9.0 MiB
- reserved for root 4.7 MiB
- 索引节点 / GC 余量等

最后 `df` 报的是 **175.9M 总量 / 171.2M 可用**。

另外 256MB 里剩下的部分本来就不在 UBI 池里：`kernel1` 32M、`boot` 2M、`others` 6M、`parameter tags` 4M、`GN25L95_datas` 1M。

---

## 7. PON 现状

软件侧全部就绪：

- `zx279133-pon` 初始化成功：`SG351 PON initialized (mode=7, mac_mode=3, irq=37)`
- `/dev/zte-pon` 注册，ABI v2
- `zte-pond v2.0.0` 常驻（`-c /etc/config/pon -d /dev/zte-pon`，`mode=xgpon`）
- 工具链齐全：`pondctl` / `zte-pondctl` / `zte-onu-diag` / `zte-ponctl` / `zte-pon-calibrate` / `zte-onu-bridge-test`
- LuCI 应用 `luci-app-zte-pon`：状态 / 配置 / 诊断三页；配置页三个标签
  - OLT Authentication：`PON Serial Number`、`Registration ID / PLOAM Password`、`LOID`、`LOID Password`、`EPON OAM Profile`（含 CTC / CMCC / CUCC）
  - ONU Identity：`Vendor ID`、`Equipment ID`、`Hardware/Software Version`、`PON MAC`、`Reported UNI GE Ports`
  - Security & Channel：增强安全握手、PSK、OMCI TX 通道、IK、OMCC 协议版本
  - 有 `Fill Empty Fields from Factory` 按钮，可从原厂 MTD 回填 SN / VendorID / EquipmentID

当前实测卡在**物理层**（与填 SN 无关）：

```
Model / Factory SN : CMDC HX5-9s (V6.0) / CMDCA4A1B715
PON Mode / State   : xgpon -> O1 (Initial)
Signal / SerDes    : LOS=0 OPSD=0 PLL=1 CDR=1 SYNC=0 (retained)
ONU-ID / EqD       : 1023 (0x3ff) / 0
Optical UX3361     : RX=-40.00 dBm TX=-40.00 dBm Bias=0.00 mA
PLOAM / OMCI Cnts  : rx=0 tx=0 | rx=0 tx=0
```

`SYNC=0` + RX −40dBm 底值 + PLOAM 全 0 → 光路未同步（未插纤 / 未分光 / OLT 侧未开）。**这一层没通，SN / 密码 / Vendor ID 填什么都没效果。**

补充：原厂 `usercfg` 备份头部 128 字节全 `0xFF`，说明出厂时该单元本就没有明文配置，**原厂 SN / LOID 挖不出来**，得看机身标签或运营商 App。

---

## 8. 回滚

| 目标 | 操作 |
|---|---|
| 回到 initramfs 版 | 串口进 U-Boot 改 `bootcmd` 走 `mtd read kernel1`，再把 initramfs 镜像写回 `kernel1` |
| 回到原厂 4.19 | `kernel1` 写原厂备份，`others` 偏移 `0x2c` 由 `'1'` 改回 `'0'` |
| 整机复原 | `flashbk/` 7 个分区按原 offset 全部写回 |

回滚基线（原厂 `kernel1`）sha256：

```
FC88978D318B52C21E76A7F2369678361B413D5483ABF3864898D8E32343062E
```

---

## 9. 风险与注意事项

- 不要刷 aLite 的镜像；`BOARD_GATE` 会挡，但别绕过
- 非必要不要动 `mtd0`（U-Boot）与 `mtd4`（parameter tags），动了会变砖且无法用 sysupgrade 修
- 已知无害告警：`UBI error: cannot attach mtd7`（preinit 重复 attach）、`leds-gpio: Failed to get GPIO '/leds/led-lan1'`（deferred probe）
- 本项目仅用于自有设备的兼容性研究，不含任何厂商固件或运营商配置数据
