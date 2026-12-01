# OpenBMC 内核驱动全景：从设备树到用户态

> 配套文档：`openbmc-embedded-stack.md`（BSP/启动链/南向硬件）、`openbmc-protocols-sourcecode.md`（协议与总线报文）、`openbmc-sensor-sourcecode.md`（用户态传感器）。
> 本文聚焦 **Linux 内核侧**：哪些驱动被编进 `evb-ast2600` 内核、由哪条 DTS 节点实例化、暴露什么 `/dev`、`/sys` 节点、被哪个用户态组件消费。
> 证据来自三部分：① `~/Desktop/Projects/openbmc-sources/kernel-src/`（Linux 6.18.64 / openbmc/linux `0bd8f836`，74 个驱动/DTS 文件）；② metadata 配方与 defconfig；③ 仍在运行的 QEMU BMC 实测。

---

## 0. 先建立一个关键观念：driver 目录 ≠ 设备已绑定

在 QEMU 里执行 `ls /sys/bus/platform/drivers` 会看到一长串驱动名，但这只说明 **驱动被编进内核并完成了注册**，不等于有设备 probe 成功。判断依据要看该目录下是否有设备链接：

```
实测（QEMU BMC）：
/sys/bus/platform/drivers/ast-kcs-bmc  → 只有 bind / uevent / unbind，无设备链接
/sys/bus/platform/drivers/aspeed-vuart → 同样为空
/sys/bus/platform/devices              → 无 kcs / vuart 设备
/dev/ttyVUART*                         → 不存在（ttyS5 只是普通 8250 端口）
```

因此本文所有"启用"判断都按 **DTS 节点 status + 实测设备/节点** 双重确认，而不是只看驱动名。这也是理解下面多条 "dmesg 没有对应设备" 现象的总钥匙。

另一个前提：本次 QEMU 启动命令 **没有传 `-dtb`**，用的是 `qemu-system-arm -M ast2600-evb` 自带的 DTB，不是镜像里为真实 AST2600 EVB 编译的那份 DTB。所以下文凡出现"源码 DTS 里 disabled 但驱动已注册"的情况，不能简单推断为内核配置错误。

---

## 1. 内核从哪里来、怎么配置

| 项 | 值 / 证据 |
|---|---|
| 内核仓库 | `github.com/openbmc/linux`，分支 `KBRANCH = dev-6.18`，`LINUX_VERSION = 6.18.64`，`SRCREV = 0bd8f8364fdd71c703ff721eadddb64dcfc0ee63`（`meta-aspeed/recipes-kernel/linux/linux-aspeed_git.bb:1-4`） |
| 配置模式 | `KCONFIG_MODE = "--alldefconfig"`（`linux-aspeed.inc:7`）：defconfig 未列出的符号取 Kconfig 默认值，而不是全部关掉。这解释了若干驱动"defconfig 里找不到但已编入" |
| 板级 defconfig | `meta-aspeed/recipes-kernel/linux/linux-aspeed/aspeed-g6/defconfig`；选择链是 `SOC_FAMILY="aspeed-g6"`（`meta-aspeed/conf/machine/include/ast2600.inc:1,7`）→ `MACHINEOVERRIDES` → `FILESPATH` 命中 `linux-aspeed/aspeed-g6/` |
| 机器 | `KERNEL_DEVICETREE = "aspeed/aspeed-ast2600-evb.dtb"`（`meta-evb/.../evb-ast2600.conf:1`），`FLASH_SIZE = "65536"`（`:21-22`） |
| 启动镜像 | Yocto `kernel-fit-image.bbclass` 把 kernel + dtb + initramfs 打进 FIT（`openembedded-core/.../kernel-fit-image.bbclass:212-216`，`meta/lib/oe/fitimage.py:440-456`） |
| bootargs | `console=ttyS4,115200n8` 来自 U-Boot 环境 `u-boot-env-ast2600.txt:1` 与 DTS `chosen` 节点（`aspeed-ast2600-evb.dts:17-19`）；FIT 本身不携带 bootargs |

**关键 defconfig 开关速查**（均为 `aspeed-g6/defconfig` 行号）：

```
:30  CONFIG_ARCH_ASPEED=y          :31  CONFIG_MACH_ASPEED_G6=y
:33  CONFIG_SMP=y                  :36  CONFIG_NR_CPUS=2
:75-80  CONFIG_MTD/MTD_BLOCK/MTD_PARTITIONED_MASTER/MTD_SPI_NOR/SPI_ASPEED_SMC
:102 CONFIG_FTGMAC100=y            :138 # CONFIG_VT is not set
:142-148 8250 串口 / CONSOLE / NR_UARTS=6 / VUART / DW
:150-153 ASPEED_KCS_IPMI_BMC / IPMI_KCS_BMC_CDEV_IPMI / IPMI_KCS_BMC_SERIO / ASPEED_BT_IPMI_BMC
:157-162 I2C_CHARDEV / I2C_MUX_GPIO / I2C_MUX_PCA954x / I2C_ASPEED
:165-166 GPIO_SYSFS / GPIO_ASPEED   :172 SENSORS_ASPEED  :174 SENSORS_LM75
:190 WATCHDOG_SYSFS                :195 VIDEO_ASPEED    :196-197 DRM / DRM_ASPEED_GFX
:207 USB_ASPEED_VHUB               :210 USB_CONFIGFS_F_HID
:228/232 RTC_CLASS / RTC_DRV_ASPEED :236-237 IIO / ASPEED_ADC
:235 ASPEED_XDMA                   :（无 CONFIG_PWM / CONFIG_PECI / CONFIG_ASPEED_G6_PWM_TACH）
```

MCTP 不在 defconfig，由 distro fragment 打开：`evb-ast2600.conf:24` → `mctp.inc:1-2`（`df-mctp`）→ `linux-%.bbappend:12` → `mctp/mctp.cfg:1-5`（`CONFIG_MCTP/MCTP_SERIAL/MCTP_TRANSPORT_I2C/I3C/USB=y`）。实测 dmesg 的 `mctp: management component transport protocol core` / `NET: Registered PF_MCTP protocol family` 正是这条链的结果。

---

## 2. 驱动全景图：硬件 → 驱动 → 节点 → 用户态

配套图：`kernel-driver-map.svg`（分层映射）、`kernel-driver-probe.svg`（从 DTS compatible 到设备节点的绑定路径）。

| 类别 | 驱动（内核名） | DTS compatible / 节点 | 关键开关 | 实测节点 | 用户态消费者 |
|---|---|---|---|---|---|
| 时钟/复位/中断 | `clk-ast2600`（`aspeed-clk`） | `aspeed,ast2600-scu`（`g6.dtsi:343-350`） | `MACH_ASPEED_G6` | `/sys/kernel/debug/clk` | 全 SoC |
| pinctrl | `pinctrl-aspeed-g6` | `aspeed,ast2600-pinctrl` | `PINCTRL_ASPEED_G6` | `/sys/kernel/debug/pinctrl` | 各外设 default 状态 |
| I2C | `aspeed-i2c-bus` | `aspeed,ast2600-i2c-bus` | `I2C_ASPEED` :161 | `/dev/i2c-0..9,12..15` | dbus-sensors、i2c-tools |
| I2C 设备 | `lm75` | `national,lm75`（EVB dts:258） | `SENSORS_LM75` :174 | `hwmon0/temp1_input` | phosphor-hwmon |
| SPI/MTD | `spi-aspeed-smc` | `aspeed,ast2600-fmc/-spi` | `SPI_ASPEED_SMC` :80 | `/proc/mtd`、`/dev/mtd*` | obmc-init.sh、固件升级 |
| GPIO | `gpio_aspeed` | `aspeed,ast2600-gpio` | `GPIO_ASPEED` :166 | `gpiochip512`(208)、`gpiochip720`(36) | gpioplus、phosphor-gpio-monitor |
| PWM/测速 | `aspeed_pwm_tacho`（已注册未绑定） | ast2400/2500 pwm-tacho | `SENSORS_ASPEED` :172 | 本构建无设备 | phosphor-hwmon 读 hwmon `pwmN`（来自板级硬件） |
| ADC | `aspeed_adc`（已注册未绑定） | `aspeed,ast2600-adc0/1` | `ASPEED_ADC` :237 | 无 | IIO hwmon 桥无输入 |
| 看门狗 | `aspeed_wdt` | `aspeed,ast2600-wdt` | alldefconfig 默认 | `/dev/watchdog0` | systemd、state-manager |
| RTC | `aspeed-rtc` | `aspeed,ast2600-rtc` | `RTC_DRV_ASPEED` :232 | `/dev/rtc0` | timedate1 / time-manager |
| 串口 | `aspeed-vuart`（已注册未绑定） | `aspeed,ast2500-vuart` | `SERIAL_8250_ASPEED_VUART` :146 | QEMU 无 VUART 设备 | obmc-console / hostlogger（真实板卡） |
| IPMI | `ast-kcs-bmc`（已注册未绑定） | `aspeed,ast2600-kcs-bmc` | `ASPEED_KCS_IPMI_BMC` :150 | QEMU 无 `/dev/ipmi-kcsN` | kcsbridge → host-ipmid（真实板卡） |
| LPC | `aspeed-lpc-ctrl/-snoop/-uart-routing/-xdma` | `aspeed,ast2600-*` | Kconfig `default ARCH_ASPEED` | `/dev/aspeed-lpc-*`、`/dev/aspeed-xdma`、sysfs | PNOR、hostlogger、DMA 工具 |
| 网络 | `ftgmac100` + `mdio-aspeed` | `aspeed,ast2600-mac/-mdio` | `FTGMAC100` :102 | `eth0..eth3` | phosphor-networkd |
| MCTP | `mctp-i2c`/`mctp-usb` | `mctp-i2c-controller`（本板无节点） | `mctp.cfg:1-5` | QEMU 无 `mctpi2cN` | mctpd（用户态未运行） |
| 视频 | `aspeed-video` | `aspeed,ast2600-video-engine` | `VIDEO_ASPEED` :195 | `/dev/video0` | obmc-ikvm / V4L2 JPEG |
| 显示 | `aspeed_gfx` (DRM) | `aspeed,ast2600-gfx` | `DRM_ASPEED_GFX` :197 | `/sys/class/drm/card0` | 本地显示、视频 GFX 输入源 |
| USB gadget | `aspeed-vhub` | `aspeed,ast2600-usb-vhub` | `USB_ASPEED_VHUB` :207 | `/sys/class/udc/...:p1..p7` | configfs HID / ikvm |
| ECC | `aspeed-edac` | `aspeed,ast2600-sdram-edac` | `EDAC_ASPEED` :226 | probe 失败（U-Boot 未开 ECC） | — |

---

## 3. SoC 底座：设备树、时钟、中断、SMP

### 3.1 DTS 分工

- SoC 公共节点在 `aspeed-g6.dtsi:8-13`：根节点 `compatible = "aspeed,ast2600"`、`interrupt-parent = <&gic>`；GIC 在 `:88-98`。
- 板级 `aspeed-ast2600-evb.dts:6-24` 只 `#include "aspeed-g6.dtsi"` 后用 `&label { status="okay"; }` 使能具体外设；`model = "AST2600 EVB"`、`chosen.bootargs`、`memory@80000000` 也在板级文件。
- 串口别名：`serial4 = &uart5`、`serial5 = &vuart1`、`serial6 = &vuart2`（`g6.dtsi:32-38`；EVB 在 `:14` 重申 `serial4`）→ Linux 命名 `uart5 → ttyS4`（console）、`vuart1 → ttyS5`。
- Flash 布局由 `EVB dts:179-189` include `openbmc-flash-layout-64.dtsi`，5 个分区的 offset/size 在 `openbmc-flash-layout-64.dtsi:11-34`：`u-boot@0` 0xe0000、`u-boot-env@e0000` 0x20000、`kernel@100000` 0x900000、`rofs@a00000` 0x2000000、`rwfs@2a00000` 0x1600000。与实测 `/proc/mtd` 完全一致。

### 3.2 时钟 / 复位 / 中断

`clk-ast2600.c:754-773` 注册 25MHz clkin 与 HPLL/MPLL/DPLL/EPLL/APLL，`:798-811` 派生 AHB/APB1/APB2，`:867` 注册 clock provider、`:871` 用 `CLK_OF_DECLARE_DRIVER(..., "aspeed,ast2600-scu", ...)` 匹配 DTS 的 syscon 节点（`:343-350`）。复位控制器也在同一 probe 里注册（`:502-507`，64 路）。

AST2600 大部分外设**直连 GIC**（dtsi 中约 80 处 `GIC_SPI`），只有少量经 SCU IRQ 级联（`scu_ic0/ic1`，`g6.dtsi:366-380`；驱动 `irq-aspeed-scu-ic.c:231-247` 用 `irq_set_chained_handler_and_data`）。实测 `/proc/interrupts` 中 GIC-0 直接列出 ttyS4、eth0..3、各 i2c、video、gfx 就是证据。

### 3.3 pinctrl 与 SMP

`pinctrl-aspeed-g6.c` 用 `ASPEED_PINCTRL_GROUP/FUNC` 宏描述引脚组（如 I2C1 `:588-597`、SPI1 `:1283`、TXD4 `:162`），`aspeed-g6-pinctrl.dtsi` 只提供 `*_default` 状态（如 `:220 i2c1_default`、`:740 rxd4_default`），EVB dts 用 `status="okay"` 打开外设时沿用默认 pinctrl。

双核启动：`cpus { enable-method = "aspeed,ast2600-smp"; }`（`g6.dtsi:46-49`），`platsmp.c:25-29` 向 SMPMEM 写 `secondary_startup_arm` 物理地址 + magic `0xABBAAB00|cpu`，再 `dsb_sev()` 唤醒 CPU1；`:51` 在 prepare 阶段写 `0xBADABABA` 解锁。

### 3.4 一条失败的 probe：`aspeed-edac`

`aspeed_edac.c:297-302` 检查 `ASPEED_MCR_CONF_ECC`，U-Boot 没开 ECC 就 `return -EPERM`（= -1），驱动核心打印 `probe failed with error -1`，但系统继续启动。**failure of one probe is not fatal**——这是排查 dmesg 时的重要经验。

---

## 4. 存储与总线驱动

### 4.1 I2C：`aspeed-i2c-bus`

`i2c-aspeed.c:998-1083` 的 probe 取 MMIO（`:1009`）、clock（`:1013-1018`）、shared reset（`:1020-1026`）、bus-frequency（`:1028-1034`，默认 100kHz）、IRQ（`:1067-1071`），最终 `i2c_add_adapter()`（`:1073`，**不是** numbered 版本）并打印 `i2c bus %d registered, irq %d`（`:1079`）。传输是**纯 PIO + 中断状态机**（`:424-617`、`:682-742`），无 DMA；逐字节写 `ASPEED_I2C_BYTE_BUF_REG`（`:534-537`）。

实测 14 条总线（0-9、12-15）：SoC dtsi 定义了 16 个 i2c 节点且全部 disabled（`g6.dtsi:860-1086`），EVB dts 只 enable 了 14 个（`:211-281`），i2c10/11 保持 disabled，故编号出现跳号（编号来自 `/aliases`，见 `g6.dtsi:16-31`）。`/dev/i2c-N` 由 `CONFIG_I2C_CHARDEV=y`（defconfig:157）提供。实测 `7-002e`、`7-0050..53`、`8-004d` 等地址即板级 I2C 设备（后者是 lm75，EVB dts:254-261）。

### 4.2 SPI-NOR / MTD

`spi-aspeed-smc.c:846-916` probe，用 `devm_spi_alloc_host`（`:859`）、AHB 窗口（`:868-879`）、clock（`:881-887`），显式注释 IRQ 是给 DMA 用而驱动尚不支持（`:893`），`num_chipselect` 取可用子节点数（`:900`），`spi_register_controller()`（`:911`）。CE0 读宽度日志来自 `aspeed_spi_dirmap_create()` 的 `:749-750`，对应 EVB dts:185 `spi-rx-bus-width = <4>`。

MTD 分区不是这个驱动创建的：SPI controller → `jedec,spi-nor`（flash 节点 label `bmc`）→ MTD ofpart 解析 `fixed-partitions` → 5 个 mtd 分区 → `/proc/mtd`。

`Calibration area too uniform, using low speed` 的条件在 `:1287-1291` + `:1108-1124`：读 16KB 校准区，统计既非 0 也非 0xffffffff 的 u32，不足 64 个就判定无效并跳过分频扫描。QEMU 的虚拟 flash 起始区几乎全 0xff，所以 `1e630000.spi` 报此信息并强制用 DTS 的低速配置。

### 4.3 GPIO 与 I2C mux

`gpio-aspeed.c:1260-1273` 定义 AST2600 的两组配置（208 + 36 GPIO），dtsi 的两个节点 `ngpios` 分别是 208/36（`g6.dtsi:456-467`、`:499-510`）。probe 中 `chip.label = dev_name()`、`chip.base = -1`（`:1357-1358`）→ 由 gpiolib 动态分配 base；实测 `gpiochip512` 与 `gpiochip720`（512+208）正是按绑定顺序连续分配的结果。`gpio_aspeed_sgpio`（serial GPIO）虽编入内核但节点 disabled。

`i2c-mux-gpio` / `pca954x` 在 `/sys/bus/i2c/drivers` 里出现只是因为 defconfig:158/160 打开了它们，EVB dts 中**没有任何 mux 节点**，实测设备上也没有实例——真实板卡才用它们扩展通道。

### 4.4 PWM/测速、ADC 的"名义启用"

- `aspeed-pwm-tacho.c` 的 platform driver 名是 `aspeed_pwm_tacho`（`:981`），但 of_match 只包含 ast2400/2500（`:971-975`）；AST2600 的新驱动 `aspeed-g6-pwm-tach.c` 匹配 `aspeed,ast2600-pwm-tach`（`:523-528`），但 defconfig 没有 `CONFIG_PWM` / `CONFIG_ASPEED_G6_PWM_TACH`，其 `devm_pwmchip_add()` 路径（`:492-501`）不会执行。所以实测只有驱动名、没有绑定设备，也没有 `/sys/class/pwm`。
- QEMU 中 hwmon 的 `pwmN` 来自板级 I2C 风扇控制器的 hwmon 属性，由用户态 `phosphor-hwmon` 直接读写（`hwmon-src/hwmonio.cpp:120-131`），与内核 PWM 子系统无关。
- `aspeed_adc.c` 已编入（defconfig:237）但 `adc0/1` 节点 disabled（`g6.dtsi:413-431`），IIO→hwmon 桥（`CONFIG_SENSORS_IIO_HWMON` :173）没有输入，符合实测 hwmon 只有 lm75 的 `hwmon0`。

### 4.5 watchdog 与 RTC 的两条 dmesg 警告

systemd 日志 `failed to read/set pretimeout_governor`：

- `pretimeout_governor` sysfs 由 `CONFIG_WATCHDOG_PRETIMEOUT_GOV` 控制，defconfig 无此符号 → alldefconfig 默认 n → 属性不存在。
- 即使有，`aspeed_wdt.c:429-443` 只在拿到 IRQ 时才设置 `aspeed_wdt_pretimeout_info`（含 `WDIOF_PRETIMEOUT`），而 `g6.dtsi:558-561` 的 wdt1 没有 `interrupts` 属性 → `platform_get_irq_optional()` 返回 -ENXIO → 保持不含 PRETIMEOUT 的 info。系统仍用 `/dev/watchdog0` 做 2 分钟硬件看门狗。

RTC 日志 `hctosys: unable to read the hardware clock`：`rtc-aspeed.c:27-30` 在 `RTC_CTRL` 的 `RTC_ENABLE` 位为 0 时返回 `-EINVAL`。QEMU 虚拟 RTC 未编程，probe 成功但读时间失败；写一次时间后 `:74` 会置位 `RTC_ENABLE`。

---

## 5. 主机接口与网络驱动

### 5.1 VUART / KCS：代码在，QEMU 未绑定

- `8250_aspeed_vuart.c:415-548` probe 后调 `serial8250_register_8250_port()`（`:487-492`）；LPC 地址与 sirq 写寄存器（`:87-96`、`:129-145`），并经 sysfs 暴露 `lpc_address`/`sirq`（`:208-217`）；dts 属性 `aspeed,lpc-io-reg`/`aspeed,lpc-interrupts` 在 `:508-537` 读取。真实板卡上 `/dev/ttyVUART0` 是 udev 按 `iomem_base=0x1E787000` 建的符号链接（`61-aspeed-vuart.rules:1`），被 `obmc-console`（`obmc-console_git.bb:92`）消费。
- `kcs_bmc_aspeed.c:555-642` probe，按 reg 偏移推通道号（`:497-527`）、拿 syscon regmap（`:599-603`）、使能通道并 `kcs_bmc_add_device()`（`:629-632`）。KCS 状态位定义在 `kcs_bmc_cdev_ipmi.c:100-106`（IBF=BIT(1)、OBF=BIT(0)、SMS_ATN=BIT(2)、CMD_DAT=BIT(3)），事件机在 `:138-287`；OBF 无硬件中断，用 `read_poll_timeout_atomic` + timer 模拟（`kcs_bmc_aspeed.c:382-432`）。`/dev/ipmi-kcsN` 由 `misc_register()` 创建（`:492-500`），供 kcsbridge 读字节流再交给 host-ipmid。
- **实测修正**：QEMU 中这两个驱动目录为空、无 `/dev/ipmi-kcsN`、无 `/dev/ttyVUART0`；`ttyS5` 是 `serial8250:0.5` 普通端口。因此本节描述的是"代码支持 + 真实板卡路径"，不是当前 QEMU 的活跃链路。

### 5.2 LPC 周边

| 驱动 | 作用 / 用户态接口 | 证据 |
|---|---|---|
| `aspeed-uart-routing.c` | 超级 I/O UART 的 RX mux 路由，sysfs 属性 `io1..io6/uart1..uart6`（`:491-537`） | Kconfig 明确 "runtime configuration of RX muxes" |
| `aspeed-lpc-ctrl.c` | host LPC firmware cycle ↔ BMC RAM：`/dev/aspeed-lpc-ctrl`（misc `:310-318`）、ioctl MAP（`:88-215`）、mmap（`:50-68`） | PNOR/flash 映射消费者 |
| `aspeed-lpc-snoop.c` | 监听 host LPC I/O（典型 port 0x80）：`/dev/aspeed-lpc-snoop0/1`（`:249-259`）、FIFO 2048B（`:30`） | phosphor-hostlogger |
| `aspeed-p2a-ctrl.c` | PCI MMIO → BMC RAM 的 P2A bridge：`/dev/aspeed-p2a-ctrl`（`:366-371`） | DTS 无 ast2600 节点 |
| `aspeed-xdma.c` | host↔BMC PCIe DMA：`/dev/aspeed-xdma`（`:1079-1083`）、ioctl RESET/mmap/poll | defconfig:235 |

这些符号多数在 `drivers/soc/aspeed/Kconfig:7-45` 中是 `default ARCH_ASPEED`，所以 defconfig 里看不到却已被编入——`alldefconfig` 的典型效果。

### 5.3 网络：`ftgmac100` 与 `mdio-aspeed`

`ftgmac100.c:1856-2081` probe，取 MEM/IRQ、初始化 MAC、注册 netdev（`:2054`），实测 `irq 35..38, mapped at ...` 来自 `:2060`。MAC 地址读取在 `:210-246`：先试 DTS `mac-address`，失败则读芯片 MADR/LADR（`:226-238`）——EVB dts 的 mac0..3 只设 phy-mode/phy-handle（`:123-162`），所以实测打印 `Read MAC address ... from chip`。AST2600 用**独立 MDIO 控制器**（`:1730-1740` 注释），`mdio-aspeed.c:146-185` 注册 mii_bus，EVB dts:87-121 enable 四组 PHY。ISR 用 NAPI：`:1218-1267` 调度、`:1277-1339` poll。

eth0 的 `10.0.2.15/24` 来自 QEMU `-net user`（SLIRP）的 DHCP，不是内核或 DTS 配置。

### 5.4 MCTP

`mctp-i2c.c:1042-1063` probe 注册 i2c slave client，`:860-917` 为每个 adapter 建 `mctpi2cN` netdev 并 `mctp_register_netdev(..., MCTP_PHYS_BINDING_SMBUS)`（`:897-898`）；`mctp-usb.c:313-367` 同理注册 `mctpusbN`。但本板 DTS 中没有 `mctp-i2c-controller` 节点或 `mctp-controller` 属性，`/sys/class/net` 实测只有 eth0..3 + lo，也没有用户态 mctpd 进程——**内核 MCTP 栈在，端点尚未配置**。

---

## 6. 视频、显示与 USB gadget

### 6.1 V4L2：`aspeed-video` 与 ikvm 的 ioctl 对照

`aspeed-video.c:2292` probe，`v4l2_device_register()`（`:2123`）、`video_register_device(..., 0)`（`:2184`）→ `/dev/video0`。能力是 `V4L2_CAP_VIDEO_CAPTURE | READWRITE | STREAMING`（`:2173-2174`）；用户态可见像素格式只有 **JPEG/AJPG**（`:2117`、`:1474-1477`），RGB 只是硬件输入源枚举（`:257`）。

ioctl 分派表在 `:1735-1770`；JPEG header `VE_JPEG_HEADER_SIZE = 0x6000`（24576B，`:64`）在 `:2262-2269` 分配并打印实测那条 dmesg。帧缓冲用 vb2 + `vb2_dma_contig_memops`（`:2152-2156`），`.mmap = vb2_fop_mmap`（`:1912`），DMA 地址写 `VE_COMP_ADDR`（`:663-668`）。reserved-memory 的 `video` 区域在 EVB dts:31-36（64MB），通过 `:341-344` 绑到 `&video`。

用户态一一对照（`obmc-ikvm-src/ikvm_video.cpp`）：

| 用户态 | 内核 |
|---|---|
| `VIDIOC_QUERYCAP` :452 | `aspeed_video_querycap` :1431 |
| `G_FMT` :59/:475 | :1455 |
| `S_DV_TIMINGS` :326 / `QUERY_DV_TIMINGS` :204/:317 | :1648 / :1681 |
| `S_PARM` :491 | :1576 |
| `REQBUFS` :304/:345、`QUERYBUF`+`mmap` :369/:381、`QBUF` :396、`DQBUF` :139、`STREAMON` :411 | vb2 ioctl :1743-1750、`mmap` :1912 |
| `S_CTRL`（色度抽样/质量）:501/:533 | `.s_ctrl` :1806-1808 → :1772-1804 |

### 6.2 DRM：`aspeed_gfx`

`aspeed_gfx_drv.c:316` probe → `drm_dev_register()`（`:336`）、`drm_client_setup()`（`:340`），driver name `aspeed-gfx-drm` 1.0.0（`:245-254`）与实测一致。framebuffer reserved-memory 在 EVB dts:38-43（16MB），`:172` 绑定。显示管道用 `drm_simple_display_pipe_init()`（`aspeed_gfx_crtc.c:232-241`），connector 无 EDID、`drm_add_modes_noedid(800,600)`（`aspeed_gfx_out.c:13`）。本构建 `CONFIG_VT` 关闭（defconfig:138），没有文本控制台；DRM 在 headless BMC 中的实际价值之一是给视频引擎提供 GFX 输入源（`aspeed-video.c:645-650`）。

### 6.3 USB vhub 与 HID gadget

`aspeed-vhub` 是"虚拟 USB Hub + 每下游端口一个 UDC"：`core.c:297` probe，从 DTS 读端口/端点数（`:309-327`，本板 7 端口/21 端点），逐端口调 `ast_vhub_init_dev()`（`dev.c:542`），`usb_add_gadget_udc()`（`:598`）→ `/sys/class/udc/1e6a0000.usb-vhub:p1..p7`；hub 仿真日志在 `core.c:410-411`（实测 `USB2 mode`）。

`/dev/hidg0/1` 需要 configfs gadget **绑定到某个 UDC** 后才出现：`create_usbhid.sh:59-64,101-106` 创建 keyboard(protocol=1, report_length=8) 与 mouse(protocol=2, report_length=6) function，`:167-179` 写 `UDC`。触发点是首个 VNC 客户端连接（`ikvm_server.cpp:349-351` → `ikvm_input.cpp:58-64`）；`obmc-ikvm.service:7` 的 `ExecStartPre` 只做 disconnect、`:8` 直接打开 hidg，所以服务未启动且无客户端时 `/dev/hidg*` 不存在——**UDC 已注册但 gadget 未绑定**，与实测完全吻合。

---

## 7. 实测 dmesg 逐条解码

| dmesg | 源码位置 | 结论 |
|---|---|---|
| `Serial: 8250/16550 driver, 6 ports` | defconfig:143-144 | 正常 |
| `legacy console [ttyS4] enabled` | EVB dts:18 + alias `serial4=&uart5`（g6.dtsi:36） | 正常，BMC 调试口 |
| `aspeed_gfx ... [drm] Initialized aspeed-gfx-drm 1.0.0 ... minor 0` | `aspeed_gfx_drv.c:245-254,336` | 正常 |
| `spi-aspeed-smc ... CE0 read buswidth:4` | `spi-aspeed-smc.c:749-750` + EVB dts:185 | 正常，4 线读 |
| `5 fixed-partitions partitions found on MTD device bmc` | `openbmc-flash-layout-64.dtsi:11-34` | 正常 |
| `Calibration area too uniform, using low speed` | `spi-aspeed-smc.c:1287-1291` | QEMU 虚拟 flash 内容单调，非故障 |
| `ftgmac100 ... Read MAC address ... from chip` | `ftgmac100.c:226-238` | DTS 未设 mac-address，正常 |
| `aspeed-video ... alloc mem size(24576) ... for jpeg header` | `aspeed-video.c:2262-2269` | 正常 |
| `aspeed-edac ... ECC mode is not configured in u-boot ... failed with error -1` | `aspeed_edac.c:297-302` | probe 失败但不影响启动 |
| `aspeed-rtc ... hctosys: unable to read the hardware clock` | `rtc-aspeed.c:27-30` | 虚拟 RTC 未编程，写一次时间即可 |
| `systemd ... failed to read/set pretimeout_governor` | `aspeed_wdt.c:429-443` + `CONFIG_WATCHDOG_PRETIMEOUT_GOV` 未开 | 非致命，硬件 watchdog 仍工作 |
| `MCTP core / PF_MCTP / MCTP I2C interface driver` | `mctp.cfg:1-5`、`mctp-i2c.c:1129` | 栈已就绪，无端点设备 |
| `aspeed_vhub ... Initialized virtual hub in USB2 mode` | `aspeed-vhub/core.c:410-411` | UDC 就绪，HID 未绑定 |

---

## 8. 启用矩阵与阅读路径

| 驱动 | 代码支持 | 本 QEMU 镜像 |
|---|---|---|
| I2C / SPI-NOR / GPIO / lm75 | 完整 | ✅ 已绑定并有 `/dev`、`/sys` 节点 |
| MTD 5 分区 + 独立 pnor | 完整 | ✅ |
| ftgmac100 × 4 + MDIO | 完整 | ✅ eth0 由 QEMU user-net 提供 |
| aspeed-video / DRM gfx / vhub | 完整 | ✅ probe 成功；HID gadget 未绑定 |
| watchdog / RTC | 完整 | ✅（各有 1 条无害警告） |
| KCS / BT / VUART | 完整 | ⚠️ 驱动已注册，QEMU DTB 无设备节点 |
| i2c-mux / pca954x / SGPIO / ADC / PECI | 已编入或支持 | ❌ 板级节点未 enable |
| PWM tach (AST2600 新版) | 有代码 | ❌ `CONFIG_PWM` 未开，hwmon pwmN 来自 I2C 控制器 |
| MCTP | `mctp.cfg` 全开 | ⚠️ 内核栈在，无 mctpi2cN、无 mctpd |

**建议阅读路径：**

1. 新平台 bring-up：`openbmc-embedded-stack.md` → 本文 §1/§3（内核配方、DTS、时钟中断）→ §4（总线驱动）。
2. 传感器不更新：`openbmc-sensor-sourcecode.md` → 本文 §4.1/4.4（i2c/hwmon 驱动）→ `openbmc-fan-sensor-dbus.md`（D-Bus 发布）。
3. 远程 KVM 黑屏：`openbmc-p0-modules.md` → 本文 §6（V4L2 / vhub / hidg）→ `openbmc-protocols-sourcecode.md` §2.3（RFB）。
4. IPMI 不通：先确认 `/dev/ipmi-kcsN` 是否存在（本文 §5.1、§0）→ 再看 `openbmc-protocols-sourcecode.md` §2.2 的 RMCP+ 与 handlerMap。

> 下一步若继续深入，建议把 `net/mctp/af_mctp.c`、`drivers/mtd/spi-nor/`、`drivers/tty/serial/8250/8250_core.c` 等内核通用层文件也补进 `openbmc-sources/kernel-src/`，并对比真实 AST2600 EVB 的 DTB（用 `-dtb` 显式传给 QEMU）来观察 KCS/VUART 绑定差异。
