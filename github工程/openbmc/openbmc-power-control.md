# OpenBMC 的上下电功能与上游仓库

> 本文整理自"openbmc 有上下电功能吗？由哪个上游仓库实现的？"一问的回复。
> 结论：**有**，且在 `evb-ast2600` 镜像中实际安装。核心上游仓库是 **`phosphor-state-manager`**（commit `f5b1e9c91f`）。
> 所有信息均从本机主仓库配方、VM 编译缓存、镜像 manifest 与 D-Bus 接口 YAML 实测核对，非推测。

---

## 1. 一句话定位

OpenBMC 的"上下电"不是一个单一程序，而是**状态机 + 电源时序 + 入口适配**三层协作：

- **决策层**：`phosphor-state-manager` 决定主机/机箱/BMC 该处于什么状态；
- **执行层**：`phosphor-power-control` 按 systemd target 编排真正驱动 GPIO 完成上电/掉电时序；
- **入口层**：Redfish/WebUI（bmcweb）、IPMI（phosphor-ipmi-host）、CLI（obmcutil）都只写同一个 D-Bus 属性。

这与前面分析的 fan↔sensor、固件升级一样，是典型的 **D-Bus 解耦架构**。

## 2. 核心上游仓库：`phosphor-state-manager`

| 项目 | 值 |
|---|---|
| 配方 | `meta-phosphor/recipes-phosphor/state/phosphor-state-manager_git.bb` |
| 仓库 | `github.com/openbmc/phosphor-state-manager` |
| HOMEPAGE | `https://github.com/openbmc/phosphor-state-manager` |
| 本次锁定 commit | `f5b1e9c91f071bd77186dbb2a44fb525877d4be7` |
| 构建方式 | meson + pkgconfig，依赖 sdbusplus / sdeventplus / phosphor-logging / phosphor-dbus-interfaces / libcereal / nlohmann-json / cli11 / libgpiod |
| VM 缓存目录 | `~/yocto-cache/downloads/git2/github.com.openbmc.phosphor-state-manager` |

镜像中实际安装的 10 个子包（manifest 实证）：

`phosphor-state-manager-bmc`、`-chassis`、`-chassis-poweron-log`、`-discover`、`-host`、`-host-check`、`-obmc-targets`、`-reset-sensor-states`、`-systemd-target-monitor`（另含 chassis-availability 等可选包）。

三个主要守护进程：

| 子包 | 可执行文件 | 职责 | DBus service |
|---|---|---|---|
| `*-host` | `phosphor-host-state-manager` | 主机开/关/重启 | `xyz.openbmc_project.State.Host@.service` |
| `*-chassis` | `phosphor-chassis-state-manager` | 机箱电源 On/Off/Cycle | `xyz.openbmc_project.State.Chassis@.service` |
| `*-bmc` | `phosphor-bmc-state-manager` | BMC 自身状态、重启，附 `obmcutil` | `xyz.openbmc_project.State.BMC.service` |

## 3. 配套上游仓库

| 仓库 | 配方名 | 本次 commit | 角色 |
|---|---|---|---|
| `phosphor-power-control` | `obmc-phosphor-power` | `a820c58e0d` | 驱动 GPIO 完成机箱上电/掉电时序（SUMMARY: Chassis Power Control） |
| `phosphor-host-ipmid` | `phosphor-ipmi-host` | `2ee4dab884` | IPMI `Chassis Power On/Off/Cycle` 带内/带外命令入口 |
| `phosphor-net-ipmid` | `phosphor-ipmi-net` | `1d6c85f05a` | 网络 IPMI（UDP 623） |
| `bmcweb` | `bmcweb` | — | Redfish `ComputerSystem.Reset` 与 WebUI 电源按钮 |
| `phosphor-dbus-interfaces` | 同名 | `ba0d5ba0e` | 定义 `State.Host` / `State.Chassis` / `State.BMC` 接口 YAML |
| `phosphor-power` | `phosphor-power` | — | PSU/电源输入监控（与"控制"分工不同） |
| `x86-power-control` | `x86-power-control` | — | x86 平台专用上电时序（本板未用） |

> 分工一句话：**state-manager 决定"要不要上电"，power-control 负责"怎么把电供上去"**。

## 4. 组件分工图

![上下电组件分工](power-control-组件分工.svg)

三条入口（Redfish/WebUI、IPMI、obmcutil）都汇聚到 D-Bus 的 `xyz.openbmc_project.State.*` 属性上，由 state-manager 消费后驱动 systemd targets，最终落到 power-control 与硬件。

## 5. D-Bus 接口契约

接口定义文件位于 `phosphor-dbus-interfaces/yaml/xyz/openbmc_project/State/`：

### 5.1 `xyz.openbmc_project.State.Host`（对象 `/xyz/openbmc_project/state/host0`）

| 属性 | 类型 | 说明 |
|---|---|---|
| `RequestedHostTransition` | enum[Transition] | 可写，触发主机状态切换；错误 `xyz.openbmc_project.State.Host.Error.BMCNotReady` |
| `AllowedHostTransitions` | set[enum[Transition]] | 只读，当前允许的转换集合，空集表示全部支持 |
| `CurrentHostState` | enum[HostState] | 只读，当前主机状态 |
| `RestartCause` | enum[RestartCause] | 重启原因 |

- `Transition`：`Off` / `On` / `Reboot` / `GracefulWarmReboot` / `ForceWarmReboot`
- `HostState`：`Off` / `TransitioningToOff` / `Standby` / `Running` / `TransitioningToRunning` / `Quiesced` / `DiagnosticMode`
- `RestartCause`：`Unknown` / `RemoteCommand` / `ResetButton` / `PowerButton` / `WatchdogTimer` / `PowerPolicyAlwaysOn` / `PowerPolicyPreviousState`

### 5.2 `xyz.openbmc_project.State.Chassis`（对象 `/xyz/openbmc_project/state/chassis0`）

| 属性 | 类型 | 说明 |
|---|---|---|
| `RequestedPowerTransition` | enum[Transition] | 可写，`Off` / `On` / `PowerCycle` |
| `CurrentPowerState` | enum[PowerState] | `Off` / `TransitioningToOff` / `On` / `TransitioningToOn` |
| `CurrentPowerStatus` | enum[PowerStatus] | `Undefined` / `BrownOut` / `UninterruptiblePowerSupply` / `Good` |
| `LastStateChangeTime` | uint64 | 上次状态变更的 epoch 毫秒时间 |

### 5.3 `xyz.openbmc_project.State.BMC`（对象 `/xyz/openbmc_project/state/bmc0`）

| 属性 | 类型 | 说明 |
|---|---|---|
| `RequestedBMCTransition` | enum[Transition] | 可写，`Reboot` / `HardReboot` / `None` |
| `CurrentBMCState` | enum[BMCState] | `Ready` / `NotReady` / `UpdateInProgress` / `Quiesced` |
| `LastRebootTime` | uint64 | 上次重启时间 |
| `LastRebootCause` | enum[RebootCause] | `POR` / `PinholeReset` / `Watchdog` / `Software` / `Unknown` |

> 注意属性名是 **`RequestedBMCTransition`**（不是 `RequestedBMCState`）——后者容易望文生义写错，以 YAML 定义为准。

属性由 sdbusplus setter 自动发出 `PropertiesChanged` 信号，与 `Sensor.Value`、`Metric.Value` 是同一套机制，因此上层无需轮询。

## 6. systemd target 编排

配方中定义了完整的同步点（synchronization）与动作（action）目标：

- **机箱同步点**：`obmc-power-{start-pre,start,on,stop-pre,stop,off,reset-on}@.target`
- **机箱动作**：`obmc-chassis-{poweron,poweroff,powercycle,powered-off,powerreset,hard-poweroff,blackout}@.target`
- **主机同步点**：`obmc-host-{start-pre,starting,started,stop-pre,stopping,stopped,reset-running}@.target`
- **主机动作**：`obmc-host-{start,startmin,stop,quiesce,graceful-quiesce,reset,shutdown,crash,timeout,reboot,warm-reboot,force-warm-reboot,diagnostic-mode}@.target`

关键依赖关系：

- 启动主机 `obmc-host-startmin@.target` **requires** `obmc-chassis-poweron@.target`（先上机箱电再开机）；
- 机箱断电 `obmc-chassis-poweroff@.target` **requires** `obmc-host-stop@.target`（先停主机再断电）；
- 强制断电 `obmc-chassis-hard-poweroff@.target` **requires** `obmc-chassis-poweroff@.target`。

## 7. 不止"开/关"的运维能力

从 `PACKAGECONFIG` 可见的能力：

| 配置项 | 作用 |
|---|---|
| `only-run-apr-on-power-loss` | 仅在市电丢失后执行 APR（自动恢复上电） |
| `only-allow-boot-when-bmc-ready` | BMC Ready 前禁止开机操作 |
| `run-apr-on-{pinhole,watchdog,software}-reset` | 各类 BMC 重置后是否执行 APR |
| `no-warm-reboot` / `no-force-warm-reboot` | 禁用不断电的主机热重启 |
| `check-fwupdate-before-do-transition` | 状态切换前检查固件升级是否在进行 |
| `host-gpio` | 通过 GPIO 反馈主机电源状态 |
| `multi-chassis-smp` | 多机箱电源聚合管理 |

此外还有 `phosphor-scheduled-host-transition`（定时开关机）、`phosphor-chassis-check-power-status`（电源状态检查）、watchdog/crash 触发重启、BMC quiesce 自动重启等配套服务。

## 8. 验证来源

- 配方：`~/Desktop/Projects/openbmc/meta-phosphor/recipes-phosphor/state/phosphor-state-manager_git.bb`（第 308-309 行 `SRC_URI` / `SRCREV`）
- 接口 YAML：`~/Desktop/Projects/openbmc-sources/dbus-if-src/yaml/xyz/openbmc_project/State/{Host,Chassis,BMC}.interface.yaml`
- 镜像 manifest：`~/openbmc/build/evb-ast2600/tmp/deploy/images/evb-ast2600/obmc-phosphor-image-evb-ast2600-*.manifest`（VM）
- VM git2 缓存：`~/yocto-cache/downloads/git2/` 中 `phosphor-state-manager`、`phosphor-power-control`、`phosphor-host-ipmid`、`phosphor-net-ipmid` 等裸仓库

## 9. 后续可做

- **源码精读已完成**：见 `openbmc-power-control.md` 的姊妹篇 **`openbmc-power-sourcecode.md`**（`phosphor-state-manager` @ `f5b1e9c91f` + `phosphor-power-control` @ `a820c58e0d`，含 host/chassis/bmc 三个状态机、APR、systemd 信号、GPIO 执行的逐行分析）。
- QEMU BMC 仍在运行（SSH 端口 2222 开放），可用 `busctl` 实测 `/xyz/openbmc_project/state` 对象树并写入 `RequestedPowerTransition` 观察属性变化。

---

配套文档：`openbmc-power-sourcecode.md`（上下电源码精读）、`openbmc-firmware-update.md`（固件升级）、`openbmc-fan-sensor-dbus.md`（fan↔sensor 通信）、`openbmc-tech-stack.md`（技术栈）。
