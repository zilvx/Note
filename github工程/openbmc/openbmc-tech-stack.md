# OpenBMC 工程涉及的技术栈

> 从三个维度梳理 OpenBMC 的技术栈：**构建链**（Yocto/BitBake）、**运行时分层**（六层架构）、**语言与框架**。
> 结合本机实际编译 `evb-ast2600` 镜像与 fan/sensor 源码分析的经验说明。
> 配套文档：`openbmc-architecture.md`、`openbmc-protocols.md`、`openbmc-fan-sourcecode.md`、`openbmc-sensor-sourcecode.md`。嵌入式侧（BSP/启动链/硬件接口/系统基础）的深入解析见 `openbmc-embedded-stack.md`。

## 1. 一句话概括

OpenBMC 的技术栈可以概括为：**Yocto 造系统 + D-Bus 做解耦 + C++ 写服务 + Redfish 做接口**。

- **Yocto** 负责把上百个上游组件交叉编译、组装成一个针对特定 BMC SoC 的嵌入式 Linux 发行版；
- **D-Bus** 是运行时灵魂，所有 `phosphor-*` 组件互不直接调用，全在总线上发布/订阅；
- **C++** 是守护进程的主力语言（boost::asio 异步 + sdbusplus IPC）；
- **Redfish** 是面向管理员的现代管理接口，由 bmcweb 提供。

## 2. 运行时六层栈

![技术栈分层全景](tech-stack-分层图.svg)

自上而下六层：

| 层 | 关键技术 | 代表组件 |
|---|---|---|
| 北向接口 | Redfish、Web UI、IPMI、SSH/SOL、SNMP/NTP | bmcweb、webui-vue、phosphor-ipmi-* |
| 应用服务 | phosphor-\* 系列 C++ 守护进程 | swampd、dbus-sensors、obmc-ikvm、phosphor-network |
| 通信骨架 | D-Bus、sdbusplus、phosphor-dbus-interfaces | ObjectMapper、EntityManager |
| 系统基础 | Linux kernel、U-Boot、systemd、glibc | linux-aspeed、systemd |
| 硬件抽象 | sysfs/hwmon、i2c/spi、device tree、udev | 70-hwmon.rules |
| 硬件 | ASPEED AST2500/2600、SPI flash、传感器、PWM 风扇 | — |

## 3. 构建技术栈（编译侧）

这是从源码到可烧录镜像的完整链路，也是本次实际编译 `evb-ast2600` 所走的路径：

![源码到 static.mtd 构建流程](tech-stack-构建流程.svg)

七个阶段的关键技术：

| 阶段 | 技术 | 本次编译的实证 |
|---|---|---|
| 配方与源码 | Yocto/OpenEmbedded、`.bb`/`.bbappend`、layer 叠加 | `. ./setup evb-ast2600`，配方 `SRCREV` 锁定 commit |
| do_fetch | DL_DIR 下载缓存、git2 裸仓库、镜像站加速 | ghfast + HTTP/1.1 解决 GitHub early EOF |
| 编译 | GCC 12 交叉编译、meson/cmake/autotools | nodejs24 需 GCC12（GCC11 constexpr 不兼容） |
| sstate 复用 | sstate-cache、setscene 任务 | 换 machine 时 3274 个任务从缓存恢复 |
| 打包 | do_install / do_package、sysroot、rootfs | — |
| 镜像组装 | U-Boot + kernel + rootfs 合成 | 头部 `1f 00 00 ea`（有效 ARM 复位向量） |
| 生成镜像 | `obmc-phosphor-image` → 64MB `.static.mtd` | 6486 任务全成功，ERROR=0 |

### 组件自身的构建系统

Yocto 是"外层"构建系统，每个上游组件内部还各有自己的构建工具：

- **meson**：dbus-sensors 等新组件
- **cmake**：部分 C++ 组件（曾在 QEMU/TCG 下因 LSE 指令触发 SIGILL）
- **autotools**：传统组件
- **BitBake 配方语言**：串联这些异构构建系统，统一到 `bitbake obmc-phosphor-image` 一条命令

## 4. 语言与框架

| 类别 | 技术 | 用途 |
|---|---|---|
| 主语言 | **C++17/20** | 绝大多数 daemon，boost::asio 异步 + sdbusplus IPC |
| 前端 | **Vue.js** + HTML/CSS | `webui-vue` 前端，调 Redfish API |
| 接口定义 | **YAML / D-Bus XML** | `phosphor-dbus-interfaces` 定义接口 → 代码生成 C++ 绑定 |
| 配置 | **JSON** | swampd `config.json`、EntityManager 配置 |
| 脚本 | **Python / Shell** | 构建测试工具、udev 启动脚本（start_hwmon.sh） |
| 构建描述 | **BitBake 配方语言** | `.bb`/`.bbappend`/`.inc` |

## 5. 运行时通信骨架（D-Bus 生态）

D-Bus 是 OpenBMC 最具特色的一层，值得单独列出其配套技术：

| 技术 | 作用 |
|---|---|
| **D-Bus** | 系统总线，进程间发布/订阅，属性变更自动发 `PropertiesChanged` |
| **sdbusplus** | C++ 绑定库，从接口定义生成类型安全代码，提供 match_rules |
| **phosphor-dbus-interfaces** | 用 YAML 集中定义接口（如 `Sensor.Value.interface.yaml`） |
| **ObjectMapper** | 对象路径 → 拥有它的 bus name 映射（fan 侧 `getService()` 靠它） |
| **EntityManager** | 把硬件配置表示成 D-Bus 对象树，dbus-sensors 据此建 sensor |
| **systemd D-Bus 激活** | `Type=dbus` 服务按需拉起 |

这套机制使得 fan 与 sensor 完全解耦——详见 `openbmc-fan-sensor-dbus.md`。

## 6. 北向协议栈

| 协议 | 承载 | 组件 |
|---|---|---|
| Redfish | HTTPS REST/JSON | bmcweb |
| Web UI | HTTPS（Vue 前端 + Redfish 后端） | webui-vue + bmcweb |
| IPMI | UDP 623（RMCP+）/ 板内 KCS | phosphor-ipmi-host / phosphor-ipmi-net |
| KVM over IP | RFB/VNC | obmc-ikvm |
| SOL | SSH / IPMI 串口重定向 | obmc-console |
| 网络服务 | SNMP、NTP、DHCP、DNS/mDNS、Syslog | phosphor-network 等 |

协议细节见 `openbmc-protocols.md`。

## 7. 小结

OpenBMC 的技术栈是一个**纵向分层、横向解耦**的体系：

- **纵向**：从 Yocto 构建 → Linux/SoC → sysfs/设备树 → D-Bus → C++ 服务 → Redfish 接口，层层抽象；
- **横向**：应用服务之间不直接耦合，统一挂在 D-Bus 上通过对象树协作。

理解这套栈的两个关键抓手：**构建看 BitBake 配方，运行时看 D-Bus 对象树**。前者决定了镜像里有什么，后者决定了组件间怎么通信。
