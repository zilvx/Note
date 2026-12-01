# OpenBMC 嵌入式技术栈深度解析

> 整理时间：2026-12-01。本文聚焦 **嵌入式侧**：BSP（SoC/ARCH/U-Boot/kernel/DT）、启动链与 flash 布局、南向硬件接口（sysfs/i2c/gpio/pwm/V4L2/USB gadget/UART/watchdog）、嵌入式 Linux 系统基础（systemd/overlay rootfs/用户/网络/工具链/存储约束）。
>
> 与已有 `openbmc-tech-stack.md` 的区别：那篇从 Yocto 构建链 + D-Bus 运行时分层讲“通用技术栈”；本篇从**芯片上电到用户态读硬件**讲“嵌入式技术栈”，并用 QEMU BMC 实测数据逐项对齐。
>
> 实测环境：`evb-ast2600` 镜像（64MB `.static.mtd`），QEMU `-M ast2600-evb`，SSH 登录后采集 `/proc`、`/sys`、`/dev`、`mount`、`ps`。
>
> **驱动篇**：[`openbmc-kernel-drivers.md`](./openbmc-kernel-drivers.md) —— 逐个内核驱动给出 DTS compatible、defconfig 开关、`/dev`/`/sys` 节点与用户态消费者，并解释"驱动已注册但设备未绑定"的实测现象。

---

## 0. 实测基线：这台 BMC 到底是什么

| 观测项 | QEMU 实测值 | 源码锚点 |
|---|---|---|
| 内核 | `Linux evb-ast2600 6.18.64-0bd8f83 #1 SMP ... armv7l GNU/Linux` | `meta-aspeed/recipes-kernel/linux/linux-aspeed_git.bb:2,4` + `obmc-phosphor-kernel-version.bbclass:9,15` |
| CPU | `ARMv7 Processor rev 5 (v7l)` | `meta-aspeed/conf/machine/include/ast2600.inc:10-11`（`DEFAULTTUNE=armv7ahf-vfpv4d16`） |
| 控制台 | `console=ttyS4,115200n8` | U-Boot `spl_defconfig:31` + DTS `aspeed-ast2600-evb.dts:17-19` |
| 根设备 | `root=/dev/ram rw` | 同上；FIT ramdisk 节点（VM `fitImage-its-...:30-40`） |
| MTD | `u-boot 0xe0000`、`u-boot-env 0x20000`、`kernel 0x900000`、`rofs 0x2000000`、`rwfs 0x1600000`、`pnor 0x4000000` | `meta-phosphor/classes/image_types_phosphor.bbclass:54-72` + 内核 `openbmc-flash-layout-64.dtsi:11-34` |
| 根文件系统 | `squashfs(ro) + jffs2(rw) + overlay cow` | `meta-phosphor/recipes-phosphor/initrdscripts/files/obmc-init.sh:412,439,470` |
| PID 1 | `{systemd} /sbin/init` | `meta-phosphor/recipes-core/systemd/systemd_%.bbappend:78-82`（alternatives） |
| `/sys/class` | `gpio hwmon i2c-dev input leds mtd net pps ptp rtc spi_master tty udc usbmisc video4linux watchdog` | 内核 defconfig + DTS |
| `/dev` | `/dev/video0` 存在；`/dev/hidg*` 不存在（ikvm 未启动）；`/dev/ttyS0..S5` | `obmc-ikvm-src/create_usbhid.sh` + `ikvm_input.cpp:93-118` |

**一句话**：这是一台 **32 位 ARMv7-A（AST2600）双核 BMC SoC**，跑 **Linux 6.18 + U-Boot 2019.04 SPL**，从 **64MB SPI NOR** 启动，用 **FIT image + initramfs + squashfs/jffs2 overlay** 构成可升级的根文件系统，systemd 拉起全部服务。

---

## 1. 嵌入式技术栈总览

| 层级 | 技术 | 本工程实证 |
|---|---|---|
| SoC / 指令集 | ASPEED AST2600（Cortex-A7, ARMv7-A, VFPv4, hard-float） | `ast2600.inc:10-11`、`KERNEL_IMAGETYPE=zImage` |
| Bootloader | U-Boot 2019.04 SPL + FIT（`CONFIG_SPL_LOAD_FIT`） | `u-boot-aspeed-sdk_2019.04.bb`、`spl_defconfig:19-33` |
| Kernel | Linux 6.18.64（openbmc/linux `dev-6.18` 分支） | `linux-aspeed_git.bb:1-6` |
| Device Tree | `aspeed-ast2600-evb.dts` + `aspeed-g6.dtsi` + `openbmc-flash-layout-64.dtsi` | `evb-ast2600.conf:1` |
| 存储 | SPI NOR 64MB：u-boot / env / FIT kernel / squashfs rofs / jffs2 rwfs；独立 pnor flash | `/proc/mtd`、`image_types_phosphor.bbclass:54-72` |
| 根文件系统 | initramfs → squashfs(ro) + jffs2(rw) → overlayfs → switch_root → systemd | `obmc-init.sh:412-489` |
| 硬件抽象 | sysfs/hwmon、i2c-dev、gpiochip、V4L2、USB gadget configfs、TTY、MTD、watchdog | `/sys/class` 实测 |
| 用户态服务 | C++ daemon + D-Bus（sdbusplus）+ systemd 激活 | 已固化 15 个源码仓 |
| 北向 | Redfish/WebUI/IPMI/KVM/串口/SNMP | 见 `openbmc-p0-modules.md` |
| 构建 | Yocto/BitBake + GCC 16 + glibc 2.44 + meson/autotools/kconfig | `tcmode-default.inc:12,14` |

配套图：`embedded-boot-chain.svg`、`embedded-hardware-map.svg`。

---

## 2. BSP 与启动链

### 2.1 machine 配置与 armv7l 的成因

`meta-evb/meta-evb-aspeed/meta-evb-ast2600/conf/machine/evb-ast2600.conf`：

- `:1` `KERNEL_DEVICETREE = "aspeed/aspeed-ast2600-evb.dtb"`
- `:3-5` `UBOOT_MACHINE = "ast2600_openbmc_spl_defconfig"`、`UBOOT_DEVICETREE = "ast2600-evb"`、`SPL_BINARY = "spl/u-boot-spl.bin"`
- `:14` `SOCSEC_SIGN_ENABLE = "0"`（关闭安全启动签名）
- `:16` `require conf/machine/include/ast2600.inc`
- `:19` `SERIAL_CONSOLES = "115200;ttyS4"`
- `:22` `FLASH_SIZE = "65536"`（64MB）

`meta-aspeed/conf/machine/include/ast2600.inc`：

- `:1` `SOC_FAMILY = "aspeed-g6"`
- `:10` `DEFAULTTUNE = "armv7ahf-vfpv4d16"`
- `:11` `require conf/machine/include/arm/arch-armv7a.inc`
- `:14-15` `UBOOT_ENTRYPOINT/LOADADDRESS = "0x80001000"`
- `:17-19` `QB_SYSTEM_NAME = "qemu-system-arm"`、`QB_MACHINE = "-machine ast2600-evb"`、`QB_MEM = "-m 1G"`

**为什么不是 aarch64**：TUNE 链走 `arch-armv7a.inc`（`-march=armv7-a -mfpu=vfpv4-d16 -mfloat-abi=hard`），内核用 `KERNEL_IMAGETYPE=zImage`（`aspeed.inc:10`）而非 aarch64 的 `Image`（`:11`），QEMU 也是 `qemu-system-arm`。AST2600 本身就是 32 位 ARMv7-A 双核 BMC SoC。

内核版本后缀 `6.18.64-0bd8f83` 来自：`linux-aspeed_git.bb:2` `LINUX_VERSION=6.18.64`、`:4` `SRCREV=0bd8f8364fdd...`，经 `obmc-phosphor-kernel-version.bbclass:9,15` 截取前 8 位作为 `CONFIG_LOCALVERSION`。

### 2.2 U-Boot / SPL / FIT

- Provider：`aspeed.inc:3-5` 指定 `virtual/bootloader`、`u-boot` → `u-boot-aspeed-sdk`；`ast2600.inc:21-22` 偏好 `v2019.04+%`。
- 配方：`meta-aspeed/recipes-bsp/u-boot/u-boot-aspeed-sdk_2019.04.bb:1-5`；共享定义 `u-boot-common-aspeed-sdk_2019.04.inc:13-14`（SRCREV `e480566...`）、`:17` `SRC_URI:append:uboot-flash-65536 = " file://u-boot_flash_64M.cfg"`。
- 64MB 配置：`files/u-boot_flash_64M.cfg:1-2` `CONFIG_ENV_SIZE=0x20000`、`CONFIG_ENV_OFFSET=0xE0000`，与 `/proc/mtd` 的 env 分区一致。
- SPL：`spl_defconfig:19` `CONFIG_SPL=y`；`:24-29` `CONFIG_FIT/FIT_SIGNATURE/SPL_LOAD_FIT=y`；`:31` `CONFIG_BOOTARGS="console=ttyS4,115200n8 root=/dev/ram rw"`；`:33` `CONFIG_BOOTCOMMAND="run bootspi"`。
- `u-boot-env` 在 `mtd-static` 镜像中**不写入二进制**（`u-boot-aspeed-sdk_2019.04.bb:26-35` 的 env 逻辑仅在 `df-phosphor-mmc` 生效），分区保持擦除态，运行时由默认环境 + `fw_setenv` 使用。

### 2.3 Linux kernel 与 defconfig

- 配方：`meta-aspeed/recipes-kernel/linux/linux-aspeed_git.bb:1-6`（`KBRANCH=dev-6.18`）；`linux-aspeed.inc:7-26`（`KCONFIG_MODE=--alldefconfig`、`file://defconfig`、条件 fragment）。
- defconfig：`meta-aspeed/recipes-kernel/linux/linux-aspeed/aspeed-g6/defconfig`（289 行），因 `SOC_FAMILY=aspeed-g6` 进入 `FILESOVERRIDES` 而被选中。
- 关键驱动行号：

| 类别 | defconfig | VM `.config` 实测 |
|---|---|---|
| SoC | `:30-38` `ARCH_ASPEED`/`MACH_ASPEED_G6`/`SMP`/`NR_CPUS=2` | `:308-309` |
| MTD/SPI-NOR | `:75-80` `MTD_BLOCK`/`MTD_SPI_NOR`/`SPI_ASPEED_SMC` | `:1185`,`:1811` |
| I2C | `:156-162` `I2C_CHARDEV`/`I2C_ASPEED`/mux | `:1767` |
| hwmon | `:172-189` `SENSORS_ASPEED`/LM75/NCT7904/MAX31785/PMBUS | `:2052` |
| GPIO | `:164-168` `GPIOLIB`/`GPIO_SYSFS`/`GPIO_ASPEED`/`GPIO_PCA953X` | `:1916` |
| PWM | **未配置** | `# CONFIG_PWM is not set`（`:4132`）；风扇 PWM 走 hwmon 的 `pwmN`，不走 PWM 子系统 |
| V4L2 | `:191-195` `VIDEO_ASPEED`、`MEDIA_SUPPORT` | `:2496` |
| USB gadget | `:206-210` `USB_GADGET`/`USB_CONFIGFS`/`F_HID` | `:3050` |
| watchdog | 默认开启 | `CONFIG_ASPEED_WATCHDOG=y`（`:2282`） |
| pstore/ramoops | **未配置** | `# CONFIG_PSTORE is not set`（`:4369`） |
| fs | `:242-253` `OVERLAY_FS`/`JFFS2_FS`/`SQUASHFS` | `:4273`,`:4333`,`:4344` |
| initramfs | `:16-21` `BLK_DEV_INITRD`/`RD_XZ` | `CONFIG_RD_XZ=y` |

> 两个容易误判的点：本构建**没有** `CONFIG_PWM` 和 `CONFIG_PSTORE`。前者不影响风扇调速（见 §4.2），意味着 ramoops dump 路径在本镜像里不会真的产生文件。

### 2.4 Device Tree

来自内核源码树（VM `github.com.openbmc.linux` @ `0bd8f836...`），`KERNEL_DEVICETREE` 由 `evb-ast2600.conf:1` 指定。

- `arch/arm/boot/dts/aspeed/aspeed-ast2600-evb.dts`：
  - `:13-15` `aliases { serial4 = &uart5; }` → ttyS4；`:17-19` `chosen.bootargs`
  - `:179-189` `&fmc` 下 `flash@0` 引入 `openbmc-flash-layout-64.dtsi`
  - `:191-203` `&spi1` 上整片 64MB `pnor` flash（独立第二片，不在 `.static.mtd` 内）
  - `:211-281` `&i2c0..&i2c15` 全开；`:239-252` `temp@2e`(adt7490)、`eeprom@50`(24c08)；`:254-261` `lm75@4d`
  - `:336-339` `&vhub`；`:341-344` `&video` + 64MB 保留内存；`:346-349` `&gfx`
- `openbmc-flash-layout-64.dtsi:11-34` 分区表与 `/proc/mtd` 逐项吻合：
  `u-boot@0 0xe0000`、`u-boot-env@0xe0000 0x20000`、`kernel@0x100000 0x900000`、`rofs@0xa00000 0x2000000`、`rwfs@0x2a00000 0x1600000`。
- `aspeed-g6.dtsi`：`fmc`(`:114`)、`spi1`(`:145`)、`vhub`(`:307`)、`gfx`(`:390`)、`video`(`:446`)、`gpio0`(`:456`)、`rtc`(`:512`)、`uart5`(`:549`)、`i2c0..15`(`:866-1076`)。

### 2.5 64MB static.mtd 如何组装

Yocto 侧偏移（`image_types_phosphor.bbclass:54-72`，单位 KB）：

- `:55` SPL 上限 64KB；`:56` SPL @0
- `:61` env @896KB（0xE0000）
- `:64` kernel @1024KB（0x100000，9MB）
- `:68` rofs @10240KB（0xA00000，32MB）
- `:71` rwfs @43008KB（0x2A00000，22MB）

`do_generate_static`（`:280-338`）：

1. `:261` `mk_empty_image` 生成全 `0xff` 的 64MB 文件（镜像头 `1f 00 00 ea` 即 ARM `B` 指令，来自 SPL）。
2. `:305-311` SPL @0；`:313-316` `u-boot.bin` @64KB。
3. `:318-321` FIT（`fitImage-obmc-phosphor-initramfs-...`）@1MB。
4. `:323-328` `${IMAGE_LINK_NAME}.squashfs-xz` @10MB → rofs。
5. `:330-335` `${IMAGE_LINK_NAME}.jffs2` @42MB → rwfs（初始为空，实测 VM 里 `.jffs2` = 0 B）。
6. `:340-351` 生成 `image-bmc`/`image-kernel`/`image-rofs`/`image-rwfs` 链接。

### 2.6 启动流程（上电 → systemd）

```
SPI flash 0x0：SPL（头 1f 00 00 ea）
  → U-Boot proper @0x10000（64KB）
  → bootspi：从 0x20100000 读 FIT 到 0x83000000，bootm
  → FIT @0x100000：zImage + dtb + initramfs.cpio.xz
  → zImage 启动，cmdline: console=ttyS4,115200n8 root=/dev/ram rw
  → /init = obmc-init.sh（initramfs 内）
       findmtd rofs/rwfs（:183-187）
       mount squashfs ro（:412）+ jffs2 rw（:439）
       mount overlay lowerdir=ro,upperdir=rw/cow（:470）
       switch_root /root /sbin/init（:489）
  → systemd → multi-user.target → D-Bus/socket 激活各服务
```

关键锚点：`obmc-phosphor-initramfs.bb:14,18,23`、`obmc-phosphor-initfs.bb:24-26`（`/init` 安装）、`rootfs-postcommands.bbclass:45,366-368`（`default.target → multi-user.target`）。

配套图：`embedded-boot-chain.svg`。

---

## 3. 南向硬件接口栈

### 3.1 hwmon / sysfs：温度与风扇读数

**phosphor-hwmon（配置驱动）**：

- udev：`hwmon-src/70-hwmon.rules:1-2` 对 `SUBSYSTEM=="hwmon", ACTION=="add"` 运行 `/usr/bin/start_hwmon.sh start %p %E{OF_FULLNAME}`。
- `start_hwmon.sh.in:54-62` 解析路径；`:30-43` 把 `.../i2c-3/3-0068` 转成 `i2c,3-0068`；`:89-92` `systemctl --no-block start xyz.openbmc_project.Hwmon@$path.service`。
- 服务模板：`xyz.openbmc_project.Hwmon@.service:3,8,10`，条件 `/etc/default/obmc/hwmon/%I.conf` 非空。
- 配置是 shell 变量（`env.hpp:58-69`）：`LABEL_*`（D-Bus 对象名，必需）、`MODE_*`、`INTERVAL`、`MAXVALUE/MINVALUE/GAIN/OFFSET`、`GPIOCHIP/GPIO`（MUX 锁）、`ENABLE`。
- 读路径：`sysfs.hpp:8-20` 拼 `<path>/<type><id>_<entry>`（`temp1_input`/`fan1_input`/`pwm1`）；`sensor.cpp:162-192` 做 gain/offset/scale；`mainloop.cpp:454-576` 周期读。
- D-Bus：`mainloop.cpp:180-205,227-233` 创建 `/xyz/openbmc_project/sensors/<ns>/<label>` + `Sensor.Value`。

**dbus-sensors（EntityManager 配置驱动）**：

- 温度扫描：`HwmonTempMain.cpp:293-299` 同时扫 `/sys/bus/iio/devices` 和 `/sys/class/hwmon`；`:312-348` 用 `bus-addr` 与配置的 `Bus`/`Address` 匹配。
- 换算：`HwmonTempMain.cpp:107-187`（m°C×0.001、IIO raw/scale/offset、pressure/humidity）。
- 风扇：`FanMain.cpp:75,299-300` 正则 `fan(\d+)_input`；`:80-89` compatible 表；`:178-201` 在同目录找 `pwm<pwm+1>`；`:572-576` 写 `pwmN_enable`。
- 读值：`TachSensor.cpp:117-129,149-198`（RPM 不缩放）、`HwmonTempSensor.cpp:145-206`（`async_read_some_at` + `from_chars`）。

### 3.2 GPIO / PWM：分工纠正

**风扇调速走的是 hwmon 的 `pwmN`，不是 `/sys/class/pwm`**：

- `dbus-sensors-src/src/PwmSensor.cpp:195-203` `setValue()` 直接 `ofstream(sysPath) << value`；路径由 `FanMain.cpp:553,564,642-644` 拼成 `.../hwmon/hwmonX/pwmN`。
- `hwmon-src/fan_pwm.cpp:21-31` 经 `hwmonio.cpp:179-193` 写 `<path>/pwmN`；`fan_speed.cpp:19-58` 写 `fanN_target`/`pwmN_enable`。
- `pid-control-src/sysfs/sysfswrite.cpp:13-38`（SYSFS 写）与 `dbus/dbuswrite.cpp:81-91`（`Properties.Set` 写 `Control.FanPwm.Target`）是 swampd 的两种输出后端；`examples/fan-info.json:3-17` 的 `writePath` 明确是 `hwmon/**/pwm1..4`。
- 所以 QEMU 里 `/sys/class/pwm` 不存在是正常的：`CONFIG_PWM` 未开，但 Aspeed pwm-tacho 控制器作为 hwmon 驱动直接暴露 `pwmN`。

**GPIO 负责选择/锁存/在位检测，不负责调速**：

- `gpioplus`（C++ 封装）：`hwmon-src/gpio_handle.cpp:16-47` 建 `Chip`/`Handle`；`sensor.cpp:37-48,297-313` 用作共享传感器 MUX 锁。
- `libgpiod`（C/C++ API）：`dbus-sensors-src/src/GPIOInterface.cpp:29-52` 风扇 presence/入侵检测；`obmc-console-src/console-mux.c:88-129` UART mux；`bmc-code-mgmt-src/common/src/gpio_controller.cpp:97-153` SPI flash/CPLD MUX；`power-control-src/utility.hpp:27-49` chassis kill。

### 3.3 I2C / SPI

- 命名规则：`dbus-sensors-src/src/DeviceMgmt.cpp:57-68` — `i2cBusPath(bus)=/sys/bus/i2c/devices/i2c-<bus>`，`deviceDirName(bus,addr)="<bus>-<4位hex>"`，所以 QEMU 里的 `7-0050` = bus 7 / addr 0x50、`7-002e` = 0x2e、`8-004d` = bus 8 / 0x4d。
- 动态实例化：`:113-146` 向 `i2c-N/new_device` 写 `"<devtype> <addr>\n"`；`:148-172` 写 `delete_device`；芯片表在 `HwmonTempMain.cpp:66-105`。
- `/dev/i2c-*` 直接访问：`MCUTempSensor.cpp:115-136`（`I2C_SLAVE_FORCE`+`I2C_FUNCS`）、`NVMeBasicContext.cpp:41,69`、`SmbpbiSensor.cpp:39,469`、`ChassisIntrusionSensor.cpp:49,367`。
- 工具：`upstream-layers/openembedded-core/meta/recipes-devtools/i2c-tools/i2c-tools_4.4.bb:39-44`；`meta-phosphor/recipes-devtools/i2c-tools/i2c-tools_%.bbappend:1-3` 加 4-byte read patch。
- SPI：flash 走 `/dev/mtd*`（MTD 子系统），SPI MUX 由 `gpio_controller.cpp:97-153` 用 libgpiod 控制。

### 3.4 V4L2 / USB gadget（ikvm）

- 视频：`obmc-ikvm-src/ikvm_video.cpp:441` `open(/dev/video0)`；`:451-471` `VIDIOC_QUERYCAP`；`:473-485` `VIDIOC_G_FMT`（不做 `S_FMT`，格式由驱动决定）；`:487-496` `VIDIOC_S_PARM` 设帧率；`:498-540` 设 `V4L2_CID_JPEG_CHROMA_SUBSAMPLING` / `COMPRESSION_QUALITY`；`:341-411` `REQBUFS(mmap)`/`QBUF`/`STREAMON`。
- JPEG 是**硬件编码**：`ikvm_server.cpp:231-245` 把设备输出的 JPEG 用 Tight 编码直接转发，用户态不做软件压缩。
- HID：`ikvm_input.hpp:63-71` 定义 `hidUdcPath=/sys/kernel/config/usb_gadget/obmc_hid/UDC`；`ikvm_input.cpp:46-79` 扫 vhub 找 UDC；`:93-118` `open(/dev/hidg0|hidg1)`；`:309-369` 写 8 字节键盘报告 / 6 字节鼠标报告。
- configfs 脚本：`create_usbhid.sh:3,41-180` 建 `functions/hid.0`(keyboard, report_length=8)、`hid.1`(mouse, 6)、`configs/c.1` 并写 UDC；`obmc-ikvm.service:7-8` 用 `ExecStartPre=create_usbhid.sh disconnect` + `-v /dev/video0 -k /dev/hidg0 -p /dev/hidg1`。
- QEMU 里 `/dev/video0` 已有但 `/dev/hidg*` 没有，说明 V4L2 驱动已 probe、gadget 尚未绑定 UDC（服务未启动）。

### 3.5 串口：ttyS4 / ttyVUART0 / obmc-console

- `ttyS4` = BMC 自身调试串口：`ast2600.inc:13` `SERIAL_CONSOLES="115200;ttyS4"` → `serial-getty@ttyS4.service`；U-Boot `u-boot-env-ast2600.txt:1` 传 `console=ttyS4`。
- `ttyVUART0` = 主机串口（Aspeed VUART，iomem `0x1E787000`）：`meta-aspeed/recipes-core/udev/udev-aspeed-vuart/61-aspeed-vuart.rules:1` 建符号链接并 `TAG+="systemd"`；`obmc-console-src/conf/80-obmc-console-uart.rules.in:1` 加 `ENV{SYSTEMD_WANTS}="obmc-console@ttyVUART0"`。
- obmc-console：`console-server.c:456-474` 取 `upstream-tty`，`:377-393` `open()`；`server.ttyVUART0.conf.in:1-6` 配置 `lpc-address=0x3f8`、`sirq=4`、`console-id=host`。UART mux 用 libgpiod（`console-mux.c:88-129`）。
- 二者是独立链路：内核 console 给 BMC 自己用，VUART 经 obmc-console 暴露给管理员。

### 3.6 watchdog / ramoops / rtc / ptp

| 子系统 | 内核侧 | 用户态消费者 |
|---|---|---|
| watchdog | `CONFIG_ASPEED_WATCHDOG=y`；`/sys/class/watchdog/watchdog0/bootstatus` | `state-manager-src/bmc_state_manager.cpp:336,353-365` 读 bootstatus 判重启原因；`host-ipmid-src/app/watchdog_service.cpp:24-39` 提供 host watchdog；`bmcweb-src/include/watchdog.hpp:29-42` 用 `sd_watchdog_enabled()` 自监控 |
| ramoops/pstore | 本构建**未开启**（`.config:4369`） | 代码仍在：`debug-collector-src/service_files/ramoops-monitor.service:3-8`、`ramoops_manager.cpp:24-123`，但不会产生真实 dump |
| rtc | `/sys/class/rtc`、`/dev/rtc0` | 组件不直接读；经 `org.freedesktop.timedate1.SetTime`（`bmcweb-src/redfish-core/lib/managers.hpp:530-537`）、`phosphor-time-manager_git.bb:26` |
| ptp | `/sys/class/ptp` class 存在 | 已分析组件中**无消费点**；可选 linuxptp（`upstream-layers/meta-openembedded/meta-oe/recipes-connectivity/linuxptp/linuxptp_4.4.bb`） |

配套图：`embedded-hardware-map.svg`。

---

## 4. 嵌入式 Linux 系统基础

### 4.1 systemd 作为 init

- `meta-phosphor/conf/distro/include/phosphor-base.inc:73` `INIT_MANAGER = "systemd"`。
- `meta-phosphor/recipes-core/systemd/systemd_%.bbappend:2-15` 打开 `networkd/resolved/timesyncd/pstore/pam/coredump` 等。
- `:78-82` 通过 update-alternatives 把 `/sbin/init` 指向 `/usr/lib/systemd/systemd` → 实测 PID 1 `{systemd} /sbin/init`。
- `obmc-phosphor-systemd.bbclass:52` `SYSTEMD_DEFAULT_TARGET="multi-user.target"`；真正 symlink 由 OE `rootfs-postcommands.bbclass:366-368` 创建。
- `obmc-phosphor-dbus-service.bbclass:16-20,55-70,132-155` 生成 D-Bus activation + `Type=dbus` 单元；`bmcweb_git.bb:25` 的 `bmcweb.socket` 做 80/443 socket activation。

### 4.2 rootfs：为什么是 squashfs + jffs2 + overlay

- 基线：`image_types_phosphor.bbclass:19` `IMAGE_BASETYPE="squashfs-xz"`、`:21` `OVERLAY_BASETYPE="jffs2"`。
- 运行时由 `obmc-init.sh:4-7` 定义 `rodir=run/initramfs/ro`、`rwdir=run/initramfs/rw`、`upper=$rwdir/cow`、`work=$rwdir/work`；`:27-32` `findmtd()` 找分区；`:412` 挂 squashfs ro；`:439` 挂 jffs2 rw；`:470` 挂 overlay；`:489` `exec switch_root /root /sbin/init`。
- 设计动机：squashfs-xz 压缩只读、防误改、省 flash；jffs2 承载可变状态；overlay 使根“看起来可写”，掉电只需 fsck upperdir。
- 持久化细节：`obmc-init.sh:129-146` `fast_clear_rwfs()` 按 `/whitelist` 保留配置；`:331-372` 升级时 `/update --save-files` 保留配置；`dropbear_%.bbappend:21-30` 把 SSH host key 迁到 `/etc`（落在 upperdir）。

### 4.3 用户与权限

- 默认 root 密码由 `meta-phosphor/conf/distro/include/phosphor-defaults.inc:159-169` 的 `extrausers`/`usermod -p` 设置；本机构建额外加了 `allow-empty-password`。
- root 加入 `ipmi|web|redfish|priv-admin` 组：`phosphor-rootfs-postcommands.bbclass:4-18`。
- `bmcweb_git.bb:78-83` 建系统用户 `bmcweb` 与组 `web/redfish/hostconsole`；`phosphor-ipmi-host_git.bb:95-99` 建 `ipmi` 组；`phosphor-logging_git.bb:83,93` 建 `phosphor-logging` 组。
- 运行时用户管理由 `phosphor-user-manager` 提供 D-Bus 接口，bmcweb 每次请求调 `GetUserInfo` 判权限（见 `openbmc-p0-modules.md`）。

### 4.4 网络与时间

- systemd-networkd：`systemd_%.bbappend:5`；`phosphor-network_git.bb:24,28-29,38` 提供 `xyz.openbmc_project.Network.service` 与 `60-phosphor-networkd-default.network`。QEMU eth0 的 `10.0.2.15/24` 来自 slirp DHCP。
- 时间：`phosphor-time-manager_git.bb:26` 提供 D-Bus 策略层；本构建 `DISTRO_FEATURES` 不含 chrony，实际对时由 `systemd-timesyncd`（`systemd_%.bbappend:14`）承担。
- SSH：`obmc-phosphor-image.bb:42` 默认 dropbear，本机构建 `local.conf` 追加 `ssh-server-openssh`，`core-image.bbclass:60-61,73` 中 openssh 替代 dropbear，故 manifest 只有 openssh。
- mDNS：`phosphor-base.inc:116-120` 默认 `avahi`；`avahi_%.bbappend:3-11` 关闭 `MulticastDNS/LLMNR` 避免与 systemd-resolved 冲突。

### 4.5 工具链与 C 库

- `upstream-layers/openembedded-core/meta/conf/distro/include/tcmode-default.inc:12,14`：`GCCVERSION="16.%"`、`GLIBCVERSION="2.44%"` → **glibc，不是 musl**；manifest 印证 `libc6 2.44`、`libstdc++6 16.2.0`。
- 三元组：`TARGET_PREFIX="arm-openbmc-linux-gnueabi-"`（`TARGET_VENDOR="-openbmc"`，`phosphor-base.inc:67`）；tune 包 `armv7ahf-vfpv4d16`。
- LTO：`phosphor-defaults.inc:149-156` 给 meson 加 `-Db_lto=true`，并加 `DEBUG_PREFIX_MAP` 规避构建路径泄漏。
- 构建系统混用：meson 主导（bmcweb、phosphor-logging、dbus-sensors…），autotools 遗留（dropbear、mboxd、libmctp），内核/U-Boot 走 kconfig；`webui-vue_git.bb:1-7,19,31-35` 是 `allarch` 特例，用 `BUILD_CC/BUILD_CXX` 在宿主机跑 npm/vite，产物装到 `/usr/share/www/`。

### 4.6 小 flash 的存储约束

- `phosphor-logging_git.bb:51-58` `get_info_cap(d)`：flash ≤32MB → 10；≤64MB → 128；更大 → 256。本板 64MB → `ERR_INFO_CAP=128`（`:67` 传入 meson）。
- journald 限流：`phosphor-systemd-policy.bb:9,15,19` + `journald-maxlevel-policy.conf:1-6` `MaxLevelStore/Syslog=info`（不存 debug）。
- rsyslog：`rsyslog_%.bbappend` 装 `server.conf`（默认 `*.* /dev/null`）与 `imjournal.conf`（`RateLimit.Interval=60`、`Burst=4000`），避免刷爆 rwfs；`logrotate` 配合轮转。
- `/var/log` 默认持久到 rwfs；仅 `PHOSPHOR_VOLATILE_VARLOG=1` 切到 tmpfs（`phosphor-base.inc:79-83`）。

---

## 5. 与已有笔记的关系

| 已有笔记 | 本文补充的视角 |
|---|---|
| `openbmc-tech-stack.md` | 那篇讲 Yocto 构建链 + 六层运行时栈；本篇讲芯片/启动/硬件接口/系统基础 |
| `evb-ast2600-构建与验证报告.md` | 那篇讲怎么编出镜像；本篇讲镜像在 flash 里怎么排布、上电后怎么跑起来 |
| `openbmc-fan-sensor-dbus.md`、`openbmc-sensor-sourcecode.md` | 那两篇讲 D-Bus 链；本篇讲 D-Bus 下面的 sysfs/hwmon/i2c/gpio 物理层 |
| `openbmc-p0-modules.md` | 那篇讲北向服务；本篇讲这些服务依赖的嵌入式基础设施 |
| `openbmc-firmware-update.md` | 那篇讲升级协议；本篇讲 rofs/rwfs 分区与 initramfs 的 `--save-files` 持久化机制 |

---

## 6. 常见误区与实测纠正

1. **AST2600 是 32 位 ARMv7-A，不是 aarch64**：`zImage` + `qemu-system-arm` + `armv7ahf-vfpv4d16`。
2. **风扇 PWM 不在 `/sys/class/pwm`**：在 `hwmonX/pwmN`，本构建 `CONFIG_PWM` 未开。
3. **`u-boot-env` 分区在静态镜像里是空的**：保持 0xff，使用编译进 U-Boot 的默认环境。
4. **`pnor` 不是 BMC 根文件系统所在 flash**：是 `spi1` 上的独立 64MB host firmware flash。
5. **本镜像没有 pstore/ramoops**：`phosphor-ramoops-monitor` 代码在，但没有内核支撑，不会产出真实 dump。
6. **没有 chrony**：NTP 由 `systemd-timesyncd` 承担，time-manager 只做 D-Bus 策略。
7. **没有 musl**：用的是 glibc 2.44 + GCC 16。
8. **webui-vue 是 `allarch`**：用宿主机 Node 编译，产物是纯静态文件，不受 ARM 交叉编译影响。
9. **`/dev/hidg*` 不会自动出现**：必须启动 `obmc-ikvm.service`，由 `create_usbhid.sh` + `Input::connect()` 绑定 UDC。
10. **QEMU 只有一个 `hwmon0` 且无传感器 D-Bus 对象**：若配置缺失，`phosphor-hwmon` 的 `mainloop.cpp:426-430` 会直接 `exit(0)`。

---

## 7. 小结

OpenBMC 的嵌入式栈可以概括为四句话：

- **启动**：SPL → U-Boot → FIT(zImage+dtb+initramfs) → `obmc-init.sh` → squashfs/jffs2 overlay → systemd。
- **硬件**：设备树 + 内核驱动把芯片变成 `/sys/class/*` 和 `/dev/*`，用户态 daemon 读 sysfs/dev 再发布到 D-Bus。
- **系统**：systemd 管生命周期，只读 rofs + 可写 rwfs 兼顾安全与持久化，日志/dump 按 flash 容量限流。
- **构建**：Yocto 用 GCC 16/glibc 把上百个仓交叉编译成 64MB 裸闪镜像，配方里的 `FLASH_SIZE`/`SRCREV` 是复现的关键。

理解这套栈的两个抓手：**看 flash 分区表理解“系统放在哪”**，**看 `/sys/class` 与 DTS 理解“硬件怎么被看到”**。
