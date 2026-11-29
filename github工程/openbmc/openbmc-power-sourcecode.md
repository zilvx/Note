# OpenBMC 上下电代码源码精读

> 本文整理自"请你详细完整的介绍上下电代码"一问的回复。
> 分析对象：**`phosphor-state-manager`**（决策层，commit `f5b1e9c91f`）+ **`phosphor-power-control`**（GPIO 执行层，commit `a820c58e0d`），均为 `evb-ast2600` 镜像配方锁定的版本。
> 每段代码均标注真实文件路径与精确行号，可直接对照 `~/Desktop/Projects/openbmc-sources/{state-manager-src,power-control-src}` 阅读。

---

## 1. 源码版本与整体结构

### 1.1 两个仓库

| 仓库 | 配方 | commit | 源码副本 | 源文件数 | 职责 |
|---|---|---|---|---|---|
| `phosphor-state-manager` | `phosphor-state-manager_git.bb` | `f5b1e9c91f` | `~/Desktop/Projects/openbmc-sources/state-manager-src` | 53 | 决策层：状态机 + D-Bus 属性 + systemd target 编排 |
| `phosphor-power-control` | `obmc-phosphor-power_git.bb` | `a820c58e0d` | `~/Desktop/Projects/openbmc-sources/power-control-src` | 2 | 执行层：`chassiskill` 按 GPIO 配置完成掉电动作 |

两者来源均为 VM git2 缓存 `~/yocto-cache/downloads/git2/`，checkout 到配方 `SRCREV`。

### 1.2 state-manager 源码地图

```mermaid
graph TD
    subgraph 状态机
        A[chassis_state_manager.cpp/.hpp] --> A1[Chassis 电源状态机]
        B[host_state_manager.cpp/.hpp] --> B1[Host 主机状态机]
        C[bmc_state_manager.cpp/.hpp] --> C1[BMC 状态机]
        D[chassis_state_manager_smp.cpp] --> D1[多机箱聚合]
    end
    subgraph 入口与策略
        E[obmcutil bash 脚本] --> E1[CLI 调试工具]
        F[discover_system_state.cpp] --> F1[APR 自动恢复上电]
        G[scheduled_host_transition.cpp] --> G1[定时开关机]
        H[settings.cpp/.hpp] --> H1[策略对象读取]
    end
    subgraph systemd 监控
        I[systemd_target_signal.cpp] --> I1[JobRemoved 订阅]
        J[systemd_target_monitor.cpp] --> J1[错误日志映射器]
        K[systemd_target_parser.cpp] --> K1[JSON 配置解析]
        L[host_check.cpp] --> L1[主机运行探测]
        M[host_reset_recovery.cpp] --> M1[BMC 重启恢复]
    end
    subgraph 基础设施
        N[utils.cpp/.hpp] --> N1[systemd/GPIO/属性工具]
        O[meson.build / meson.options] --> O1[编译开关与持久化路径]
    end
```

### 1.3 完整链路图

![上下电代码完整链路](power-control-调用链.svg)

三条入口写 D-Bus 的 `RequestedXxxTransition` 属性 → 三个状态机调用 `Manager.StartUnit(target, "replace")` → systemd 执行 target → `JobRemoved("done")` 回读更新 `CurrentXxxState`；掉电的最终 GPIO 动作由 `chassiskill` 完成。

---

## 2. Chassis 状态机：机箱电源的核心

### 2.1 主入口 `chassis_state_manager_main.cpp:25-132`

```cpp
// 27-30 行：解析 -c/--chassis，chassisId 默认 0
auto bus = sdbusplus::bus::new_default();                          // 34
auto chassisBusName = ChassisState::interface + std::to_string(chassisId);  // 36
const auto* objPath = ChassisState::namespace_path::value;         // 37
auto chassisName = std::string(ChassisState::namespace_path::chassis) +
                   std::to_string(chassisId);                     // 38-39
sdbusplus::object_path objPathInst = sdbusplus::object_path(objPath) / chassisName;  // 40-41
sdbusplus::server::manager_t objManager(bus, objPath);             // 84 注册 ObjectManager
// 88-103 行：SMP 开启且 id==0 → ChassisSMP 聚合器
// 105-129 行：否则 → Chassis 实例 + startPOHCounter()
while (true) { bus.process_discard(); bus.wait(); }                // 98-102 / 122-126
```

`ChassisState` 是 `sdbusplus::server::xyz::openbmc_project::state::Chassis`（23 行），生成的常量实际值：

- interface = `xyz.openbmc_project.State.Chassis`
- `namespace_path::value` = `/xyz/openbmc_project/state`
- `namespace_path::chassis` = `chassis`

故 chassis 0 的对象路径为 `/xyz/openbmc_project/state/chassis0`，bus name 为 `xyz.openbmc_project.State.Chassis0`（另申请无后缀兼容名）。

构造时基类传入 `defer_emit`（`chassis_state_manager.hpp:47`），待初始状态确定后 `emit_object_added()`（73 行）。

### 2.2 target 字符串常量与映射表 `chassis_state_manager.cpp:43-67`

```cpp
constexpr auto CHASSIS_STATE_POWEROFF_TGT_FMT =
    "obmc-chassis-poweroff@{}.target";
constexpr auto CHASSIS_STATE_HARD_POWEROFF_TGT_FMT =
    "obmc-chassis-hard-poweroff@{}.target";
constexpr auto CHASSIS_STATE_POWERON_TGT_FMT = "obmc-chassis-poweron@{}.target";
constexpr auto CHASSIS_BLACKOUT_TGT_FMT = "obmc-chassis-blackout@{}.target";
constexpr auto CHASSIS_STATE_POWERCYCLE_TGT_FMT =
    "obmc-chassis-powercycle@{}.target";
constexpr auto AUTO_POWER_RESTORE_SVC_FMT =
    "phosphor-discover-system-state@{}.service";

void Chassis::createSystemdTargetTable()
{
    systemdTargetTable = {
        // Use the hard off target to ensure we shutdown immediately
        {Transition::Off, std::format(CHASSIS_STATE_HARD_POWEROFF_TGT_FMT, id)},
        {Transition::On, std::format(CHASSIS_STATE_POWERON_TGT_FMT, id)},
        {Transition::PowerCycle,
         std::format(CHASSIS_STATE_POWERCYCLE_TGT_FMT, id)}};
}
```

> **关键点**：`Off` 映射到 **`obmc-chassis-hard-poweroff@N.target`**（立即掉电），不是 `obmc-chassis-poweroff@N.target`；后者只用于状态回读判定（见 2.4）。

### 2.3 请求 setter `Chassis::requestedPowerTransition()` — `chassis_state_manager.cpp:584-627`

```cpp
Chassis::Transition Chassis::requestedPowerTransition(Transition value)  // 584
{
    // 589-600：ONLY_ALLOW_BOOT_WHEN_BMC_READY 时，非 Off 请求且 BMC 非 Ready
    //          → throw State.Chassis.Error.BMCNotReady
    // 602-615：CHECK_FWUPDATE_BEFORE_DO_TRANSITION 时，固件升级中
    //          → throw Common.Error.Unavailable
    auto iter = systemdTargetTable.find(value);                     // 617
    if (iter == systemdTargetTable.end())                           // 619
        throw sdbusplus::xyz::openbmc_project::Common::Error::InvalidArgument();
    startUnit(iter->second);                                        // 625 触发 target
    return server::Chassis::requestedPowerTransition(value);        // 626 落盘属性
}
```

`startUnit()`（486-506 行）：

```cpp
auto method = this->bus.new_method_call(SYSTEMD_SERVICE, SYSTEMD_OBJ_PATH,
                                        SYSTEMD_MANAGER_INTERFACE, "StartUnit");
method.append(sysdUnit);
method.append("replace");
this->bus.call_noreply(method);
```

systemd 常量定义在 `utils.hpp:10-13`：

```cpp
constexpr auto PROPERTY_INTERFACE        = "org.freedesktop.DBus.Properties";
constexpr auto SYSTEMD_SERVICE           = "org.freedesktop.systemd1";
constexpr auto SYSTEMD_OBJ_PATH          = "/org/freedesktop/systemd1";
constexpr auto SYSTEMD_MANAGER_INTERFACE = "org.freedesktop.systemd1.Manager";
constexpr auto SYSTEMD_UNIT_INTERFACE    = "org.freedesktop.systemd1.Unit";
```

`restartUnit()`（508-528 行）几乎相同，方法名换成 `"RestartUnit"`，用于 APR。

### 2.4 状态回读 `Chassis::sysStateChange()` — `chassis_state_manager.cpp:530-582`

```cpp
msg.read(newStateID, newStateObjPath, newStateUnit, newStateResult);  // 532-543

if ((newStateUnit == std::format(CHASSIS_STATE_POWEROFF_TGT_FMT, id)) &&
    (newStateResult == "done") && (utils::stateActive(bus, newStateUnit)))  // 552-555
{
    this->currentPowerState(server::Chassis::PowerState::Off);       // 556
    this->setStateChangeTime();                                      // 557
}
if ((newStateUnit == systemdTargetTable[Transition::On]) &&          // 560-561
    (newStateResult == "done") && (utils::stateActive(bus, newStateUnit)))
{
    this->currentPowerState(server::Chassis::PowerState::On);        // 572
    this->setStateChangeTime();                                      // 573
    // 574-578：删除 /run/openbmc/chassis@N-on 哨兵文件
}
```

`utils::stateActive()`（`utils.cpp:330-372`）用 `Manager.GetUnit` 拿 unit 对象路径后读 `org.freedesktop.systemd1.Unit.ActiveState`，只有 `"active"` 或 `"activating"`（常量 `ACTIVE_STATE`/`ACTIVATING_STATE`，30-31 行）才返回 true——这是 `result=="done"` 之外的第二重校验。

`currentPowerState()` 覆写（629-642 行）在置 `On` 时调用 `pohTimer.resetRemaining()` 重置上电时长计时。

`setStateChangeTime()`（784-808 行）写毫秒 epoch，但先 `deserializeStateChangeTime()` 比对上次状态（798-804 行），状态未变则直接返回，避免 BMC 重启误更新时间。

### 2.5 监听 systemd 信号 `chassis_state_manager.hpp:49-54`

```cpp
systemdSignals(
    bus,
    sdbusRule::type::signal() + sdbusRule::member("JobRemoved") +
        sdbusRule::path(SYSTEMD_OBJ_PATH) +
        sdbusRule::interface(SYSTEMD_MANAGER_INTERFACE),
    [this](sdbusplus::message_t& m) { sysStateChange(m); }),
```

构造函数还调用 `utils::subscribeToSystemdSignals(bus)`（hpp:60；utils.cpp:33-53），后者调用 systemd Manager 的 `"Subscribe"` 方法，并把 D-Bus 超时特意放宽到 `60s`（utils.cpp:45，默认 25s 在启动期不够）。

---

## 3. Host 状态机：主机开关与重启

### 3.1 主入口 `host_state_manager_main.cpp:22-96`

流程与 chassis 类似：`--host` 参数（24-27）→ bus（31）→ 对象路径 `/xyz/openbmc_project/state/hostN`（33-38）→ 迁移旧持久化文件（40-62）→ `manager_t objManager(bus, objPath)`（65）→ `Host manager(bus, objPathInst, hostId)`（67）→ 申请 bus name（83-88）→ 事件循环（90-94）。

`Host` 构造函数（`host_state_manager.hpp:52-87`）依次：

```cpp
// 55-60：订阅 JobRemoved → sysStateChangeJobRemoved
// 61-66：订阅 JobNew → sysStateChangeJobNew
settings::HostObjects settings(bus, id);   // 67
utils::subscribeToSystemdSignals(bus);      // 70
createSystemdTargetMaps();                 // 73
determineInitialState();                   // 76
setupSupportedTransitions();               // 79
attemptsLeft(retryAttempts());             // 82-83
emit_object_added();                       // 86
```

### 3.2 target 映射表 `host_state_manager.cpp:91-130`

状态类 target（93-98 行）：

```cpp
stateTargetTable = {
    {HostState::Off, std::format("obmc-host-stop@{}.target", id)},
    {HostState::Running, std::format("obmc-host-startmin@{}.target", id)},
    {HostState::Quiesced, std::format("obmc-host-quiesce@{}.target", id)},
    {HostState::DiagnosticMode,
     std::format("obmc-host-diagnostic-mode@{}.target", id)}};
```

转换类 target（100-127 行）：

```cpp
transitionTargetTable = {
    {Transition::Off,    std::format("obmc-host-shutdown@{}.target", id)},
    {Transition::On,     std::format("obmc-host-start@{}.target", id)},
    {Transition::Reboot, std::format("obmc-host-reboot@{}.target", id)}};
if constexpr (ENABLE_WARM_REBOOT) {
    {GracefulWarmReboot, std::format("obmc-host-warm-reboot@{}.target", id)},
    {ForceWarmReboot,    std::format("obmc-host-force-warm-reboot@{}.target", id)},
} else {  // 118-127：关闭时两者都退化为 obmc-host-reboot@N.target
    ...
}
hostCrashTarget = std::format("obmc-host-crash@{}.target", id);  // 129
```

`setupSupportedTransitions()`（76-89 行）默认支持 `{On, Off, Reboot, GracefulWarmReboot}`，`ENABLE_FORCE_WARM_REBOOT` 时加入 `ForceWarmReboot`。

### 3.3 请求 setter `Host::requestedHostTransition()` — `host_state_manager.cpp:390-434`

```cpp
// 395-403：BMC 非 Ready 门控
// 410-426：非 Off 请求时查固件升级 + decrementRebootCount()（425）
executeTransition(value);                                    // 428
server::Host::requestedHostTransition(value);                // 430 写属性
serialize();                                                 // 432 持久化
```

`executeTransition()`（142-165 行）与 chassis 同构：`Manager.StartUnit(sysdUnit, "replace")`。

### 3.4 状态更新 `Host::sysStateChangeJobRemoved()` — `host_state_manager.cpp:269-317`

| 条件（279-316 行） | 动作 |
|---|---|
| `obmc-host-stop@N.target` done | `currentHostState(Off)` + 清 `BootProgress`/`OperatingSystemState` + 删运行哨兵 |
| `obmc-host-startmin@N.target` done | `currentHostState(Running)` + 删 `/run/openbmc/host@N-on` |
| `obmc-host-quiesce@N.target` done | `isAutoReboot()` 为真 → `requestedHostTransition(Reboot)`（309）；否则 `Quiesced` |

`sysStateChangeJobNew()`（319-347 行）处理 `DiagnosticMode` 与 crash target。

### 3.5 warm reboot 与 cold reboot 的区别

**靠映射的 target 不同，而非 RestartCause**：

- `Reboot` → `obmc-host-reboot@N.target`（target 文件有 `OnFailure=obmc-chassis-poweroff@%i.target`，会掉电）
- `GracefulWarmReboot` → `obmc-host-warm-reboot@N.target`（保持 chassis 电源，不断电）
- `ForceWarmReboot` → `obmc-host-force-warm-reboot@N.target`

### 3.6 RestartCause 的写入与清除

`RestartCause` 在 state-manager 内只有三个写入点，均通过 `utils::setProperty` 外部写：

| 位置 | 值 |
|---|---|
| `discover_system_state.cpp:199-203` | `PowerPolicyAlwaysOn` |
| `discover_system_state.cpp:262-266` | `PowerPolicyPreviousState` |
| `scheduled_host_transition.cpp:105-112` | `ScheduledPowerOn` |

清除点：`Host::bootProgress()`（`host_state_manager.cpp:436-462`）在 `BootProgress` 达到 `SystemInitComplete` 或 `OSRunning` 且 RestartCause 非 `Unknown` 时清为 `Unknown`（452-459 行）——先让主机固件有机会读取原因执行策略。

自动重启计数 `decrementRebootCount()`（349-357 行）配合 `BOOT_COUNT_MAX_ALLOWED=3`（`meson.options:52-57`），耗尽后写 `State.Error.HostQuiesce` 并创建 BMC dump（225-234 行）。

---

## 4. BMC 状态机：重启与 Ready/Quiesced

### 4.1 主入口 `bmc_state_manager_main.cpp:9-33`

```cpp
auto bus = sdbusplus::bus::new_default();                          // 11
const auto* objPath = BMCState::namespace_path::value;             // 15
sdbusplus::object_path objPathInst =
    sdbusplus::object_path(objPath) / BMCState::namespace_path::bmc; // 16-17
sdbusplus::server::manager_t objManager(bus, objPath);             // 20
phosphor::state::manager::BMC manager(bus, objPathInst);           // 22
bus.request_name(BMCState::interface);                             // 24 → xyz.openbmc_project.State.BMC
while (true) { bus.process_discard(); bus.wait(); }                // 26-30
```

对象路径 `/xyz/openbmc_project/state/bmc0`。

### 4.2 请求 setter `BMC::requestedBMCTransition()` — `bmc_state_manager.cpp:236-257`

```cpp
BMC::Transition BMC::requestedBMCTransition(Transition value)      // 236
{
    if constexpr (CHECK_FWUPDATE_BEFORE_DO_TRANSITION)             // 242
        if ((Reboot == value) && utils::isFirmwareUpdating(bus))   // 247-248
            throw Common::Error::Unavailable();                    // 251
    executeTransition(value);                                      // 255
    return server::BMC::requestedBMCTransition(value);             // 256
}
```

### 4.3 真正的重启 `BMC::executeTransition()` — `bmc_state_manager.cpp:139-205`

**HardReboot 分支**（143-165 行）调用 systemd Manager 的 `Reboot` 方法：

```cpp
server::BMC::currentBMCState(BMCState::NotReady);   // 151 直接调基类避免事件日志
this->stateSignal.reset();                          // 152 停止监听
auto method = this->bus.new_method_call(SYSTEMD_SERVICE, SYSTEMD_OBJ_PATH,
                                        SYSTEMD_MANAGER_INTERFACE, "Reboot");  // 154-156
this->bus.call(method);                             // 159
```

**Reboot 分支**（166-203 行）启动 `reboot.target`：

```cpp
const std::map<server::BMC::Transition, const char*> SYSTEMD_TABLE = {
    {server::BMC::Transition::Reboot, "reboot.target"}};   // 39-40
auto iter = SYSTEMD_TABLE.find(tranReq);                    // 169
auto method = this->bus.new_method_call(SYSTEMD_SERVICE, SYSTEMD_OBJ_PATH,
                                        SYSTEMD_MANAGER_INTERFACE, "StartUnit"); // 177-179
method.append(sysdUnit, "replace-irreversibly");           // 183
server::BMC::currentBMCState(BMCState::NotReady);          // 191
this->stateSignal.reset();                                 // 192
this->bus.call(method);                                    // 196
```

> **纠正一个常见误解**：代码里**没有**直接调用 glibc 的 `reboot()` 系统调用。重启完全通过 systemd D-Bus 完成：`Manager.Reboot()`（HardReboot）或 `StartUnit("reboot.target", "replace-irreversibly")`（Reboot），由 systemd 内部执行 reboot。

### 4.4 状态发现与更新

`discoverInitialState()`（112-137 行）：

```cpp
auto currentStateStr = getUnitState(obmcQuiesceTarget);  // "obmc-bmc-service-quiesce@0.target"
if (currentStateStr == activeState) { bmcIsQuiesced(); return; }
currentStateStr = getUnitState(obmcStandbyTarget);       // "multi-user.target"
if (currentStateStr == activeState)
    this->currentBMCState(BMCState::Ready);              // 128
else
    this->currentBMCState(BMCState::NotReady);           // 133
```

运行时回调 `bmcStateChange()`（207-234 行）监听同一 `JobRemoved`，匹配 `obmc-bmc-service-quiesce@0.target` → `Quiesced`，匹配 `multi-user.target` → `Ready`，都要求 `result=="done"` 且 `getUnitState()=="active"` 双重校验。

`bmcIsQuiesced()`（42-63 行）进入 Quiesced 后调用 `Manager.Unsubscribe`（48-54 行）并销毁 `stateSignal`——注释明确该状态不可逆（除非 BMC 重启）。

其他常量（33-36 行）：`obmcQuiesceTarget = "obmc-bmc-service-quiesce@0.target"`、`obmcStandbyTarget = "multi-user.target"`、`signalDone = "done"`、`activeState = "active"`。

---

## 5. systemd 信号机制：状态如何被驱动

### 5.1 JobRemoved 订阅

三个状态机都用同样的 match 规则（以 `systemd_target_signal.hpp:39-45` 为例）：

```cpp
systemdJobRemovedSignal(
    bus,
    sdbusplus::match_rules::type::signal() +
        sdbusplus::match_rules::member("JobRemoved") +
        sdbusplus::match_rules::path(SYSTEMD_OBJ_PATH) +
        sdbusplus::match_rules::interface(SYSTEMD_MANAGER_INTERFACE),
    [this](sdbusplus::message_t& m) { systemdUnitChange(m); }),
```

展开为：`type='signal',member='JobRemoved',path='/org/freedesktop/systemd1',interface='org.freedesktop.systemd1.Manager'`。

信号签名 `(u id, o object, s unit, s result)`，`result` 为 `"done"`/`"failed"`/`"timeout"`/`"dependency"`。

**注意**：JobRemoved 没有独立 `status` 成员；"状态"另一路来自 PropertiesChanged 的 `ActiveState`（见 5.3）。

### 5.2 让信号真正发出：Subscribe

`utils::subscribeToSystemdSignals()`（utils.cpp:33-53）调用 `Manager.Subscribe`，超时 60s（45 行）；`SystemdTargetLogging::subscribeToSystemdSignals()`（`systemd_target_signal.cpp:192-229`）功能相同但额外处理 `ServiceUnknown`（202-211 行）并等待 NameOwnerChanged（175-190 行）。

### 5.3 target monitor 是"错误映射器"，不是状态更新器

`phosphor-systemd-target-monitor`（入口 `systemd_target_monitor.cpp:29-78`）的 main：

```cpp
CLI::App app{"OpenBmc systemd target and service monitor"};          // 35
app.add_option("-f,--file", targetFilePaths, ...);                   // 36-37
app.add_option("-s,--service", serviceFilePaths, ...);               // 38-39
TargetErrorData targetData = parseFiles(targetFilePaths);            // 51
serviceResult = parseServiceFiles(serviceFilePaths);                 // 61
SystemdTargetLogging targetMon(targetData, serviceResult.services, ...); // 69-71
targetMon.subscribeToSystemdSignals();                               // 74
bus.process_loop();                                                  // 76
```

service 文件（`service_files/phosphor-systemd-target-monitor.service:9-11`）：

```ini
ExecStart=/usr/libexec/phosphor-state-manager/phosphor-systemd-target-monitor \
          -f /etc/phosphor-systemd-target-monitor/phosphor-target-monitor-default.json \
          -s /etc/phosphor-systemd-target-monitor/phosphor-service-monitor-default.json
```

`systemdUnitChange()`（`systemd_target_signal.cpp:151-173`）只在 `result != "done"` 时记录错误：

```cpp
msg.read(id, objPath, unit, result);                          // 158
if (result != "done") {                                      // 161
    const std::string error = processError(unit, result);     // 163
    if (!error.empty()) {
        auto logEntryPath = logError(error, result, unit);    // 168
        utils::createBmcDump(this->bus, logEntryPath);        // 169
    }
}
```

`processError()`（100-149 行）用 `fnmatch` 匹配 target/服务通配符，关键服务失败时 `startBmcQuiesceTarget()`（143 行）。

JSON 配置（`data/phosphor-target-monitor-default.json`）：

```json
{
  "targets": {
    "multi-user.target": {
      "errorsToMonitor": ["default"],
      "errorToLog": "xyz.openbmc_project.State.BMC.Error.MultiUserTargetFailure"
    },
    "obmc-chassis-poweron@*.target": {
      "errorsToMonitor": ["default"],
      "errorToLog": "xyz.openbmc_project.State.Chassis.Error.PowerOnFailure"
    },
    "obmc-host-start@*.target": { "...": "HostStartFailure" }
  }
}
```

`validErrorsToMonitor = {"default", "timeout", "failed", "dependency"}`（`systemd_target_parser.cpp:17-18`），`"default"` 展开为后三者（39-42 行）。

> **重要区分**：`phosphor-systemd-target-monitor` 与三个状态机**并列订阅同一个 JobRemoved**，前者负责"result → error log + BMC dump"，后者负责"result done → 更新 D-Bus 属性"。它并**不**更新属性。

immediate-quiesce 路径（`systemd_target_signal.cpp:321-513`）另装 `propertiesChanged(unitPath, SYSTEMD_UNIT_INTERFACE)`，`ActiveState=="failed"` 立即拉起 quiesce（507-512 行），并在建立 match 后立刻 `Get ActiveState`（374-392 行）以关闭竞态窗口。

---

## 6. APR：自动恢复上电

APR 分两段：**chassis 侧触发** + **discover 侧执行策略**。

### 6.1 chassis 侧触发 `Chassis::determineStatusOfPower()` — `chassis_state_manager.cpp:195-224`

```cpp
// 211-222：电源状态从非 Good → Good 且 chassis 当前 Off 时
restartUnit(std::format(AUTO_POWER_RESTORE_SVC_FMT, this->id));  // 221
// → RestartUnit("phosphor-discover-system-state@N.service")
```

UPS 判定 `determineStatusOfUPSPower()`（226-342 行）、PSU 输入判定 `determineStatusOfPSUPower()`（344-416 行）负责写 `PowerStatus::UninterruptiblePowerSupply` / `BrownOut`。

### 6.2 策略对象定位 `settings.cpp:20-98`

```cpp
constexpr auto defaultRoot = "/";                                    // settings.hpp:16
// interface 字符串：
//   xyz.openbmc_project.Control.Boot.RebootPolicy   (autoRebootIntf)
//   xyz.openbmc_project.Control.Power.RestorePolicy (powerRestoreIntf)
Objects(bus, Path("/"));                                             // settings.cpp
// 22-29：ObjectMapper.GetSubTree(root, 0, {autoRebootIntf, powerRestoreIntf})
// 69/86：path.find("one_time") 区分一次性设置与持久用户设置
```

`HostObjects`（settings.cpp:131-133）把 root 换成 `/xyz/openbmc_project/control/hostN`。

### 6.3 策略执行 `discover_system_state.cpp:52-282`

> 该服务只在 chassis 电源 off 时运行：service 文件有 `ConditionPathExists=!/run/openbmc/chassis@%i-on`。

关键步骤：

```cpp
// 82-120：RUN_APR_ON_{PINHOLE,WATCHDOG,SOFTWARE}_RESET 关闭时
//         读 BMC LastRebootCause 决定是否跳过
// 127-139：Get power_restore_policy（one-time 优先，否则用户设置）
// 148-167：one-time 有值后重置回 None（163-166）
// 169-186：Get power_restore_delay（微秒）
// 36-50：APPLY_POWER_POLICY_WHEN_BMC_READY 时 waitBmcReady()，否则 sleep_for()
```

三种策略（192-272 行）：

| 策略 | 行号 | 动作 |
|---|---|---|
| `AlwaysOn` | 192-208 | 写 `restart_cause=PowerPolicyAlwaysOn` → 写 `requested_host_transition=On` |
| `AlwaysOff` | 223-243 | 非 Off 请求写回 `Off` |
| `Restore` | 244-272 | 若非 Off，写 `restart_cause=PowerPolicyPreviousState` → 写 `On` |

`ONLY_RUN_APR_ON_POWER_LOSS` 时（214-222 行）先用 `utils::checkACLoss(hostId)` 检查 `/run/openbmc/chassis@N-lost-power`（utils.cpp:257-264）。

编译开关默认（`meson.options`）：`ONLY_RUN_APR_ON_POWER_LOSS=false`（122-127）、`RUN_APR_ON_PINHOLE/WATCHDOG/SOFTWARE_RESET=true`（171-190）、`APPLY_POWER_POLICY_WHEN_BMC_READY=true`（157-162）。

---

## 7. 重启后的状态探测

BMC 重启后必须搞清楚"主机/机箱实际是不是还开着"，否则 D-Bus 状态会与硬件脱节。

### 7.1 chassis 探测 `Chassis::determineInitialState()` — `chassis_state_manager.cpp:72-193`

```cpp
sdbusplus::object_path powerControlPath =
    std::format("/org/openbmc/control/power{}", id);                 // 92-93
auto method = this->bus.new_method_call("org.openbmc.control.Power",
                                        powerControlPath,
                                        PROPERTY_INTERFACE, "Get");
method.append("org.openbmc.control.Power", "pgood");                 // 97
// 105-111：pgood==1 → currentPowerState(On) + requestedPowerTransition(On) 后返回
// 113-165：pgood!=1 且上次为 On → 启动 obmc-chassis-blackout@N.target（134）
//          创建 /run/openbmc/chassis@N-lost-power（138-143）
//          读 reset-cause-pinhole / regulator-standby-faulted GPIO 区分错误类型
```

注意这里调用的是 `server::Chassis::` 显式限定的基类 setter，**不会**触发 systemd target——这是探测而非真实转换。

### 7.2 host 探测 `Host::determineInitialState()` — `host_state_manager.cpp:51-74`

```cpp
if (utils::stateActive(bus, getTarget(HostState::Running)) || isHostRunning(id)) {
    server::Host::currentHostState(HostState::Running, true);       // true = skip emit
    server::Host::requestedHostTransition(Transition::On, true);
} else { ... Off / Off ... }
if (!deserialize()) {
    server::Host::requestedHostTransition(Transition::Off, true);
    reboot::RebootAttempts::retryAttempts(BOOT_COUNT_MAX_ALLOWED);
}
```

`isHostRunning()`（`host_check.cpp:161-217`）：

- `isChassiPowerOn()`（125-159）先查 `CurrentPowerState != On` 直接返回 false
- `MAX_MAPPER_RETRIES=5`、`MAPPER_RETRY_DELAY=1000ms`（168-170）
- `checkFirmwareConditionRunning()`（41-122）用 ObjectMapper 查 `xyz.openbmc_project.Condition.HostFirmware`，属性 `CurrentFirmwareCondition == Running`
- 特意**逆序遍历**（81 行）：PLDM 缓存实现优先于 IPMI 实时查询（后者主机不在时 3s 超时）
- 确认运行后创建 `/run/openbmc/host@N-on`（201 行）

### 7.3 崩溃恢复 `host_reset_recovery.cpp`

常量（31-34 行）：

```cpp
constexpr auto HOST_STATE_SVC = "xyz.openbmc_project.State.Host";
constexpr auto HOST_STATE_PATH = "/xyz/openbmc_project/state/host0";
constexpr auto HOST_STATE_QUIESCE_TGT = "obmc-host-quiesce@0.target";
```

`main()`（143-189）：先等 `/run/openbmc/chassis@0-on` 消失（`isChassisTargetComplete()`，110-116），再用 `wasHostBooting()`（36-72）查 `BootProgress`——若 BMC 重启前主机正在启动，则 `createErrorLog()`（`State.Error.HostNotRunning`）+ `moveToHostQuiesce()`（118-139，StartUnit quiesce target）。

### 7.4 上电前电源健康检查 `chassis_check_power_status.cpp:24-61`

读 `current_power_status`，若非 `Good` → 记 `State.ChassisPowerBad` 日志并 `return -1` 阻止上电。

---

## 8. GPIO 执行层：`phosphor-power-control`

只有 2 个源文件，是极简的掉电执行器。

### 8.1 `chassiskill.cpp:14-75`

```cpp
constexpr auto gpioDefsFile = "/etc/default/obmc/gpio/gpio_defs.json";  // 12
int main(void)                                                          // 14 无参数
{
    std::ifstream gpioDefsStream(gpioDefsFile);                          // 16
    auto data = json::parse(gpioDefsStream, nullptr, false);             // 25
    auto gpios = data["gpio_configs"]["power_config"]["power_up_outs"];  // 38
    auto defs = data["gpio_definitions"];                                // 47
    for (const auto& gpio : gpios) {                                     // 49
        auto gpioEntry = std::find_if(defs.begin(), defs.end(), ...);    // 51-54
        if (gpioEntry != defs.end()) {
            std::string pin = (*gpioEntry)["pin"];                       // 58
            bool activeLow = gpio["polarity"];                           // 59
            if (!gpioSetValue(pin, !activeLow, false))                   // 61 去断言
                lg2::error("chassiskill::gpioSetValue() failed: {PIN}", ...);
        }
    }
}
```

- 编译产物 `/usr/libexec/chassiskill`（meson.build:27-34），与 `obmcutil chassiskill` 调用路径一致。
- 配置驱动：GPIO 名字/pin/极性全来自 JSON；`power_up_outs` 是"上电时需要 deassert 的输出"（34-37 行注释）。
- **没有** `/sys/class/gpio` 或 `/dev/gpiochipN` 字符串；用 `gpioplus` 库（底层 libgpiod 字符设备）。
- **没有** delay / 命令行参数（`main(void)`）；时序体现为按 `power_up_outs` 数组顺序逐个操作。

### 8.2 `utility.hpp:22-54` — 唯一的辅助函数

```cpp
bool gpioSetValue(const std::string& gpioName, bool activeLow, bool asserted)
{
    uint32_t gpioOffset;
    gpioOffset = gpioplus::utility::aspeed::nameToOffset(gpioName);      // 27 Aspeed 专用
    gpioplus::Chip chip(0);                                              // 39 硬编码 gpiochip0
    gpioplus::HandleFlags flags(chip.getLineInfo(gpioOffset).flags);     // 40
    flags.output = true;                                                 // 41
    gpioplus::Handle handle(chip, {{gpioOffset, 0}}, flags, "chassiskill"); // 42
    bool value = (asserted ^ activeLow);                                 // 44 极性反转
    handle.setValues({value});                                           // 45 实际写 GPIO
    return true;
}
```

L37-38 有 TODO：gpiochip 非 0 的情况未处理。错误用 `lg2::error` + `bool` 返回，不抛异常。

### 8.3 state-manager 侧的 GPIO 读（另一套实现）

`utils.cpp:150-177` 的 `getGpioValue()` 用 **libgpiod C API**：

```cpp
gpiod_line* line = gpiod_line_find(gpioName.c_str());          // 153
if (0 != gpiod_line_request_input(line, "state-manager")) ...  // 158
gpioval = gpiod_line_get_value(line);                          // 165
gpiod_line_close_chip(line);                                   // 174
```

用途：`bmc_state_manager.cpp:370-374` 读 `reset-cause-pinhole` 判断 pinhole reset。

> **注意**：chassiskill 用 `gpioplus` C++ 封装（写），state-manager 用 libgpiod C API（读），是两套不同实现。

---

## 9. obmcutil CLI 与重启守卫

### 9.1 obmcutil 是 bash 脚本

`obmcutil`（`#!/bin/bash -e`，1 行）不是 Python，命令分发核心是 `handle_cmd()`（512-695 行），用**位置子命令**而非 `--state` 选项。

常量（8-14 行）：

```bash
INTERFACE_ROOT="xyz.openbmc_project"
STATE_INTERFACE="${INTERFACE_ROOT}.State"
STATE_OBJECT="/xyz/openbmc_project/state"
CONTROL_OBJECT="/xyz/openbmc_project/control"
```

选项：`-w/--wait`（30s 默认）、`-h`、`-v`、`-i=/--id=`、`-f/--force`（702-742 行）。

### 9.2 底层全是 busctl

```bash
function set_property() { run_cmd busctl set-property "$@"; }          # 206-209
function get_property() { G_WAIT=""; run_cmd busctl get-property "$@"; } # 211-215
function query_state()                                                  # 226-237
{
    local object="${STATE_OBJECT}/${object_type}${instance}"           # 233
    service=$(get_service "$object" "$interface")                      # 235
    state_query "$service" "$object" "$interface" "$property"          # 236
}
function set_state_transition()                                         # 240-252
{
    set_property "$service" "$object" "$interface" "$property" "s" "$value"
}
```

### 9.3 子命令映射（handle_cmd 514-695）

| 子命令 | 行号 | 操作 |
|---|---|---|
| `chassisoff` | 515-521 | 写 `RequestedPowerTransition = ...Transition.Off` |
| `chassison` | 522-529 | 写 `...Transition.On` |
| `poweroff` | 530-536 | 写 `RequestedHostTransition = ...Transition.Off` |
| `poweron` | 537-544 | 写 `...Transition.On` |
| `bmcstate` | 545-546 | 读 `CurrentBMCState` |
| `chassisstate` | 548-549 | 读 `CurrentPowerState` |
| `hoststate` | 551-552 | 读 `CurrentHostState` |
| `state\|status` | 557-568 | 聚合以上全部 |
| `chassiskill` | 589-591 | 直接执行 `/usr/libexec/chassiskill` |

### 9.4 BMC 重启守卫

`bmcrebootoff/on` 通过 drop-in 文件阻止 reboot/poweroff/halt（`obmcutil:301-329`）：

```bash
BMC_REBOOT_GUARD_UNITS=("reboot" "poweroff" "halt")            # 27
# 在 /run/systemd/system/${unit}.target.d/reboot-guard.conf 写入
# [Unit]\nRefuseManualStart=yes                                # 306
```

`hostrebootoff/on`（592-603）写 `/xyz/openbmc_project/control/host0/auto_reboot` 的 `AutoReboot` 属性。

---

## 10. 关键文件速查索引

| 功能点 | 文件 | 函数/行号 |
|---|---|---|
| chassis 入口 | `chassis_state_manager_main.cpp` | `main()` 25-132 |
| chassis target 表 | `chassis_state_manager.cpp` | `createSystemdTargetTable()` 59-67 |
| chassis Off/On 请求 | `chassis_state_manager.cpp` | `requestedPowerTransition()` 584-627 |
| chassis 状态回读 | `chassis_state_manager.cpp` | `sysStateChange()` 530-582 |
| chassis 初始探测 | `chassis_state_manager.cpp` | `determineInitialState()` 72-193 |
| host 入口 | `host_state_manager_main.cpp` | `main()` 22-96 |
| host target 表 | `host_state_manager.cpp` | `createSystemdTargetMaps()` 91-130 |
| host 开关/重启请求 | `host_state_manager.cpp` | `requestedHostTransition()` 390-434 |
| host 状态回读 | `host_state_manager.cpp` | `sysStateChangeJobRemoved()` 269-317 |
| RestartCause 清除 | `host_state_manager.cpp` | `bootProgress()` 436-462 |
| BMC 入口 | `bmc_state_manager_main.cpp` | `main()` 9-33 |
| BMC 重启执行 | `bmc_state_manager.cpp` | `executeTransition()` 139-205 |
| BMC 状态更新 | `bmc_state_manager.cpp` | `bmcStateChange()` 207-234 |
| systemd 订阅 | `utils.cpp` | `subscribeToSystemdSignals()` 33-53 |
| systemd 错误处理 | `systemd_target_signal.cpp` | `systemdUnitChange()` 151-173 |
| target JSON 解析 | `systemd_target_parser.cpp` | `parseFiles()` 46-87 |
| APR 策略执行 | `discover_system_state.cpp` | `main()` 52-282 |
| host 运行探测 | `host_check.cpp` | `isHostRunning()` 161-217 |
| BMC 重启恢复 | `host_reset_recovery.cpp` | `main()` 143-189 |
| CLI 工具 | `obmcutil` | `handle_cmd()` 512-695 |
| GPIO 写 | `power-control-src/utility.hpp` | `gpioSetValue()` 22-54 |
| GPIO 执行器 | `power-control-src/chassiskill.cpp` | `main()` 14-75 |

---

## 11. 几个纠正认知的关键点

1. **Off 不是普通 poweroff target**：`Transition::Off` 映射到 `obmc-chassis-hard-poweroff@N.target`（`chassis_state_manager.cpp:62-63`），代码注释明说 "Use the hard off target to ensure we shutdown immediately"。`obmc-chassis-poweroff@N.target` 只用于状态回读。

2. **BMC 重启不调 `reboot()` 系统调用**：走 systemd D-Bus——`Manager.Reboot()`（HardReboot）或 `StartUnit("reboot.target", "replace-irreversibly")`（Reboot）。

3. **`phosphor-systemd-target-monitor` 不更新状态属性**：它与三个状态机并列订阅 `JobRemoved`，只做"result → error log + BMC dump + quiesce"映射；更新 `CurrentXxxState` 的是状态机自己的回调。

4. **`PowerCycle` 的真实时序不在本仓库**：`obmc-chassis-powercycle@.target` 文件是空壳（只有 `Description` 和 `After`），实际 `Wants` 由下游 recipe/layer 叠加。状态回读仍靠 poweroff/poweron 中间 target 的 `JobRemoved` 依次置 `Off` 再 `On`。

5. **`obmcutil` 是 bash 脚本**，底层全是 `busctl` 调用，不是 Python/C++ 程序。

6. **两套 GPIO 实现**：执行层用 `gpioplus`（C++，写 gpiochip0），探测层用 libgpiod C API（读 pinhole 等）。

---

## 12. 一句话贯通

以 WebUI 点"Power On"为例：

```
bmcweb → busctl set-property xyz.openbmc_project.State.Chassis0
         /xyz/openbmc_project/state/chassis0 ...Chassis RequestedPowerTransition "s" On
 → Chassis::requestedPowerTransition() [chassis_state_manager.cpp:584]
 → startUnit("obmc-chassis-poweron@0.target") [:625] → Manager.StartUnit(...,"replace") [:486-506]
 → systemd 执行 target 链（Wants obmc-power-start-pre/start/on）
 → JobRemoved("done") → Chassis::sysStateChange() [:530] → currentPowerState(On) [:629]
```

以 IPMI `Chassis Power Off` 为例：

```
phosphor-ipmi-host → 写 RequestedPowerTransition = Off
 → systemdTargetTable[Off] = "obmc-chassis-hard-poweroff@0.target" [:62]
 → Manager.StartUnit(...) → 掉电
 → obmcutil chassiskill / 电源服务 → chassiskill.cpp main() [:14]
 → gpio_defs.json 的 power_up_outs → utility::gpioSetValue() [:22] → gpioplus 写 gpiochip0
 → JobRemoved("done") → CurrentPowerState = Off
```

配套文档：`openbmc-power-control.md`（功能与接口总览）、`openbmc-firmware-sourcecode.md`（升级代码精读）、`openbmc-fan-sourcecode.md`（fan 源码精读）。
