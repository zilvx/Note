# OpenBMC fan 微组件（phosphor-pid-control / swampd）源码精读

> 本文整理 fan 微组件的核心源码，逐段标注真实文件路径与行号，作为 `openbmc-fan-sensor-dbus.md`（通信流程）与功能介绍的代码级索引。
> 分析版本：`phosphor-pid-control` @ `60fafd1`；源码持久副本位于 `~/Desktop/Projects/openbmc-sources/pid-control-src`（从配方 `SRCREV` checkout，早期分析用的 `/tmp/obmc-analysis/pid-control-src` 已不再依赖）。
> 快速导航（CodeBuddy 打开方式 + 按行号跳转的代码导读）见 `openbmc-fan-codebuddy-guide.md`。

## 1. 源码版本与整体结构

| 项 | 值 |
|---|---|
| 上游仓库 | `openbmc/phosphor-pid-control` |
| 进程名 | `swampd`（daemon） |
| 分析 commit | `60fafd1` |
| systemd 单元 | `phosphor-pid-control.service` |
| 核心配置 | `/usr/share/swampd/config.json`（或 `/var/lib/swampd/`，命令行 `-c` 可覆盖） |

代码目录按职责划分，先建立整体地图：

```mermaid
graph TD
    A[main.cpp<br/>入口/配置加载/信号] --> B[sensors/*<br/>传感器构建与管理]
    A --> C[pid/builder.cpp<br/>构建 zone/controller]
    B --> D[dbus/dbuspassive.cpp<br/>D-Bus 订阅 sensor 值]
    B --> E[sysfs/sysfsread.cpp<br/>直接读 sysfs]
    B --> F[ipmi/*<br/>主机注入 sensor 值]
    C --> G[pid/pidloop.cpp<br/>控制循环调度]
    G --> H[pid/thermalcontroller.cpp<br/>热环]
    G --> I[pid/fancontroller.cpp<br/>风扇环]
    H --> J[pid/ec/pid.cpp<br/>PID 算法核心]
    I --> J
    I --> K[sysfs/sysfswrite.cpp<br/>写 PWM 到硬件]
    I --> L[dbus/dbuswrite.cpp<br/>写 PWM 到 D-Bus]
    B --> M[failsafeloggers/*<br/>失效安全记录]
    C --> N[pid/zone.cpp<br/>zone 状态/failsafe 判定]
```

顶层目录职责（取自 `README.md` 的 "Code Layout"）：

| 目录 | 职责 |
|---|---|
| `dbus/` | D-Bus 读（订阅 sensor）、写（设 PWM）、服务发现、动态配置 |
| `sensors/` | 传感器抽象层：`pluggable`（可插拔读取）、`host`（IPMI 注入）、`manager` |
| `pid/` | PID 全部逻辑：zone、`controller`、`ec/pid.cpp` 算法核心 |
| `sysfs/` | 直接读写 sysfs 的后端 |
| `ipmi/` | 主机侧手工控制命令（Set Sensor Value / Set Fan PWM / Get Fan Tach） |
| `failsafeloggers/` | 失效安全触发时的原因记录 |
| `buildjson/` | 解析并校验 `config.json` |

---

## 2. 主入口：main.cpp

守护进程入口 `main()`（`main.cpp:307`）。关键动作有三类：

**(1) 命令行与运行时开关**（`main.cpp:317-401`）：`-c` 配置路径、`-l` 日志、`-t` 整定、`-d` 调试、`-g` 核心 PID 日志；并检测 `/etc/thermal.d/{logging,tuning,debugging,corelogging}` 文件动态开启。

**(2) 占用 D-Bus 服务名**（`main.cpp:403-409`）：

```cpp
// main.cpp:403-409
static constexpr auto modeRoot = "/xyz/openbmc_project/settings/fanctrl";
sdbusplus::server::manager_t manager(
    static_cast<sdbusplus::bus_t&>(modeControlBus), modeRoot);
hostBus.request_name("xyz.openbmc_project.Hwmon.external");
modeControlBus.request_name("xyz.openbmc_project.State.FanCtrl");
sdbusplus::server::manager_t objManager(modeControlBus, modeRoot);
```

- `xyz.openbmc_project.State.FanCtrl`：fan 控制模式的管理服务名
- `xyz.openbmc_project.Hwmon.external`：允许外部（主机 IPMI）注入 sensor 值

**(3) 配置搜索顺序**（`main.cpp:92-108`）：

```cpp
// main.cpp:92-108
std::filesystem::path searchConfigurationPath()
{
    static constexpr auto name = "config.json";
    for (const auto& pathSeg : {std::filesystem::current_path(),
                                std::filesystem::path{"/var/lib/swampd"},
                                std::filesystem::path{"/usr/share/swampd"}})
    {
        auto file = pathSeg / name;
        if (std::filesystem::exists(file))
        {
            return file;
        }
    }
    return name;
}
```

**(4) 构建 sensor / zone / failsafe 并启动每个 zone 的控制环**（`main.cpp:164-186`，`restartControlLoops()`）：

```cpp
// main.cpp:164-186
state::mgmr = buildSensors(sensorConfig, passiveBus, hostBus);
state::zones =
    buildZones(zoneConfig, zoneDetailsConfig, *state::mgmr, modeControlBus);
// 限制每秒日志量，避免资源耗尽（通常 zone<=3，实际限制 <=100/s）
buildFailsafeLoggers(state::zones, /* logMaxCountPerSecond = */ 20);

if (0 == state::zones.size())
{
    lg2::error("No zones defined, exiting");
    std::exit(EXIT_FAILURE);
}

for (const auto& i : state::zones)
{
    std::shared_ptr<boost::asio::steady_timer> timer =
        state::timers.emplace_back(
            std::make_shared<boost::asio::steady_timer>(io));
    pidControlLoop(i.second, timer, &state::isCanceling);
}
```

`SIGHUP` 触发配置重载（`signalHandler()`，`main.cpp:274`），`SIGTERM` 走 `tryTerminateControlLoops()` 优雅停机。

---

## 3. 输入侧：fan 如何订阅 sensor 值

这是 fan↔sensor 解耦的核心。fan 侧不轮询，靠 **两跳服务发现 + 一次快照 + 信号订阅**。

### 3.1 服务发现：DbusHelper::getService()（`dbus/dbushelper.cpp:37-67`）

把对象路径映射到拥有它的 bus name（对应 ObjectMapper）：

```cpp
// dbus/dbushelper.cpp:37-67
std::string DbusHelper::getService(const std::string& intf,
                                   const std::string& path)
{
    auto mapper = _bus.new_method_call(
        ObjectMapper::default_service, ObjectMapper::instance_path,
        ObjectMapper::interface, ObjectMapper::method_names::get_object);

    mapper.append(path);
    mapper.append(std::vector<std::string>({intf}));

    std::map<std::string, std::vector<std::string>> response;
    try
    {
        auto responseMsg = _bus.call(mapper);
        responseMsg.read(response);
    }
    catch (const sdbusplus::exception_t& ex)
    {
        lg2::error("ObjectMapper call failure: {ERROR}", "ERROR", ex);
        throw;
    }
    if (response.begin() == response.end())
    {
        throw std::runtime_error("Unable to find Object: " + path);
    }
    return response.begin()->first;  // 返回 bus name
}
```

### 3.2 取初值快照：DbusHelper::getProperties()（`dbus/dbushelper.cpp:69-99+`）

用 `org.freedesktop.DBus.Properties.GetAll` 一次性取 `Sensor.Value` 的所有属性。源码注释（`:90-95`）明确给出返回值结构：

```cpp
// dbus/dbushelper.cpp:69-95（节选）
auto pimMsg = _bus.new_method_call(service.c_str(), path.c_str(),
                                   propertiesintf, "GetAll");
pimMsg.append(SensorValue::interface);   // "xyz.openbmc_project.Sensor.Value"
PropertyMap propMap;
auto valueResponseMsg = _bus.call(pimMsg);
valueResponseMsg.read(propMap);

// The PropertyMap returned will look like this because it's always
// reading a Sensor.Value interface.
// a{sv} 3:
//   "Value" x 24875
//   "Unit"  s "xyz.openbmc_project.Sensor.Value.Unit.DegreesC"
//   "Scale" x -3
```

其中 `propertiesintf = "org.freedesktop.DBus.Properties"`（`dbus/dbushelper.cpp:28`），`SensorValue` 是 sdbusplus 生成的 `xyz::openbmc_project::sensor::Value` 绑定类型（`:25`）。

### 3.3 注册订阅：getMatch()（`dbus/dbusutil.cpp:144-148`）

```cpp
// dbus/dbusutil.cpp:144-148
std::string getMatch(const std::string& path)
{
    return sdbusplus::match_rules::propertiesChangedNamespace(
        path, "xyz.openbmc_project");
}
```

即监听该对象路径上、命名空间为 `xyz.openbmc_project` 的所有 `PropertiesChanged` 信号。

对象路径的构造规则（`dbus/dbusutil.cpp:120-142`）也在这里——按 sensor 类型映射到 layer：

```cpp
// dbus/dbusutil.cpp:141
return std::string("/xyz/openbmc_project/sensors/" + layer + "/" + id);
// type=temp/margin → layer="temperature"；fan → "fan_tach"；power → "power"
```

### 3.4 信号回调：handleSensorValue()（`dbus/dbuspassive.cpp:417-434`）

`PropertiesChanged` 信号的解析入口，只认 `Sensor.Value` 接口的 `Value` 属性：

```cpp
// dbus/dbuspassive.cpp:417-434
int handleSensorValue(sdbusplus::message_t& msg, DbusPassive* owner)
{
    std::string msgSensor;
    std::map<std::string, std::variant<int64_t, double, bool>> msgData;

    msg.read(msgSensor, msgData);

    if (msgSensor == SensorValue::interface)   // xyz.openbmc_project.Sensor.Value
    {
        auto valPropMap = msgData.find(SensorValue::property_names::value);
        if (valPropMap != msgData.end())
        {
            double value =
                std::visit(VariantToDoubleVisitor(), valPropMap->second);
            owner->updateValue(value, false);   // 写入本地缓存
        }
    }
    // 后续分支处理 threshold critical/warning → setFailed()（:435+）
```

`updateValue()` 内部做 `10^Scale` 换算、按 Min/Max 归一化（复用 `scaleSensorReading()`，`dbusutil.cpp:157-165`）：

```cpp
// dbus/dbusutil.cpp:157-165
void scaleSensorReading(const double min, const double max, double& value)
{
    if (max <= 0 || max <= min) { return; }
    value -= min;
    value /= (max - min);
}
```

> **关键**：控制环读的是这份由信号驱动更新的本地缓存，不是实时 D-Bus 调用——保证控制实时性不受总线负载影响。

---

## 4. PID 算法核心：pid/ec/pid.cpp

### 4.1 参数结构 pid_info_t（`pid/ec/pid.hpp:19-42`）

```cpp
// pid/ec/pid.hpp:19-42（节选）
struct pid_info_t
{
    bool initialized = false;
    bool checkHysterWithSetpt = false;
    double ts = 0.0;                // 采样周期（秒）
    double integral = 0.0;          // 误差积分累积
    double lastOutput = 0.0;
    double lastError = 0.0;
    double proportionalCoeff = 0.0; // P 系数
    double integralCoeff = 0.0;     // I 系数
    double derivativeCoeff = 0.0;   // D 系数
    double feedFwdOffset = 0.0;     // 前馈 offset
    double feedFwdGain = 0.0;       // 前馈增益
    limits_t integralLimit;         // 积分限幅
    limits_t outLim;                // 输出限幅
    double slewNeg = 0.0;           // 下降斜率限制
    double slewPos = 0.0;           // 上升斜率限制
    double positiveHysteresis = 0.0;
    double negativeHysteresis = 0.0;
};
```

### 4.2 计算函数 ec::pid()（`pid/ec/pid.cpp:37-179`）

标准 PID + 前馈 + 限幅 + 斜率控制，核心几步：

```cpp
// pid/ec/pid.cpp:73-110（节选）
error = setpoint - input;
proportionalTerm = pidinfoptr->proportionalCoeff * error;

// pId：积分带限幅
if (0.0f != pidinfoptr->integralCoeff)
{
    integralTerm = pidinfoptr->integral;
    integralTerm += error * pidinfoptr->integralCoeff * pidinfoptr->ts;
    integralTerm = clamp(integralTerm, pidinfoptr->integralLimit.min,
                         pidinfoptr->integralLimit.max);
}

// piD：微分
derivativeTerm = pidinfoptr->derivativeCoeff *
                 ((error - pidinfoptr->lastError) / pidinfoptr->ts);

// FF：前馈
feedFwdTerm = (setpoint + pidinfoptr->feedFwdOffset) *
              pidinfoptr->feedFwdGain;

output = proportionalTerm + integralTerm + derivativeTerm + feedFwdTerm;
output = clamp(output, pidinfoptr->outLim.min, pidinfoptr->outLim.max);
```

斜率控制与抗积分饱和（`:121-168`）：输出超过 `slewNeg/slewPos` 限制的先钳位，再**反算积分项**（`integralTerm = output - proportionalTerm`，`:154`），避免 windup；最后更新 `integral/lastError/lastOutput` 供下一周期使用。

---

## 5. 双环控制：pidloop / thermalcontroller / fancontroller

### 5.1 控制循环调度 pidControlLoop()（`pid/pidloop.cpp:33-139`）

基于 `boost::asio::steady_timer` 的递归异步循环。核心是**风扇环每轮都跑，热环按周期比降频**（`:112-126`）：

```cpp
// pid/pidloop.cpp:112-137（节选）
uint64_t msPerThermalCycle = zone->getUpdateThermalsCycle();

// 热环频率低于风扇环；若非整数倍则用 cycleCnt 保持相位正确
if (cycleCnt >= msPerThermalCycle)
{
    cycleCnt -= msPerThermalCycle;
    processThermals(zone);       // 热环：updateSensors → 清 setpoint → PID → 求最大 RPM
}

zone->processFans();             // 风扇环：每轮都跑
cycleCnt += msPerFanCycle;
pidControlLoop(zone, timer, isCanceling, false, cycleCnt);
```

热环本体 `processThermals()`（`:20-31`）：

```cpp
// pid/pidloop.cpp:20-31
static void processThermals(const std::shared_ptr<ZoneInterface>& zone)
{
    zone->updateSensors();          // 从缓存刷新传感器值
    zone->clearSetPoints();
    zone->clearRPMCeilings();
    zone->processThermals();        // 跑热环 PID
    zone->determineMaxSetPointRequest();  // 取各热 PID 输出的最大值
}
```

### 5.2 热环输入融合 ThermalController::inputProc()（`pid/thermalcontroller.cpp:100-173`）

多个温度/margin 输入按类型融合（`max`/`min`/`summation`），跳过非有限值：

```cpp
// pid/thermalcontroller.cpp:137-155（节选）
double oldValue = value;
if (doSummation) { value += cachedValue; }
else             { value = compare(value, cachedValue); }  // 取 max 或 min

if (oldValue != value) { ... _owner->updateThermalPowerDebugInterface(...); }
acceptable = true;
```

若所有输入都不可用，用 setpoint 作为输入使 error=0（`pid.cpp:157-164`），让 PID 空转进入安全状态。热环输出走 `outputProc()` → `zone->addSetPoint(value, _id)`（`:182-185`），产出的是**目标 RPM**。

margin 类型支持 `TempToMargin` 转换（`:114-135`）：`marginValue = Tjmax - cachedValue`。

### 5.3 风扇环输入 FanController::inputProc()（`pid/fancontroller.cpp:55-99`）

风扇转速反馈取所有输入的**最小值**（源码注释：平均值不稳定，最小值效果更好）：

```cpp
// pid/fancontroller.cpp:86-98
value = 0.0;
if (values.size() > 0)
{
    // the fan PID algorithm was unstable with average, and seemed to work
    // better with minimum.
    result = std::min_element(values.begin(), values.end());
    value = *result;
}
```

风扇环设定值来自热环输出（`setptProc()`，`:101-124`）：`maxRPM = _owner->getMaxSetPointRequest()`，并记录转速方向（UP/DOWN/NEUTRAL）。

风扇环输出 `outputProc()`（`:126+`）做 failsafe 兜底：

```cpp
// pid/fancontroller.cpp:142-163（节选）
if (failsafeCurrState)
{
    double failsafePercent = _owner->getFailSafePercent();
    if constexpr (STRICT_FAILSAFE_PWM)
    {
        percent = failsafePercent;              // 严格模式：强制替换
    }
    else
    {
        if (percent < failsafePercent)          // 默认：只保证不低于
        { percent = failsafePercent; }
    }
}
```

---

## 6. 输出侧：写 PWM 到硬件 / D-Bus

### 6.1 sysfs 写入 SysFsWritePercent::write()（`sysfs/sysfswrite.cpp:13-28`）

把 0~1 的百分比映射到 min~max 并写入 sysfs 文件（如 `/sys/class/hwmon/hwmonX/pwmY`）：

```cpp
// sysfs/sysfswrite.cpp:13-28
void SysFsWritePercent::write(double value)
{
    double minimum = getMin();
    double maximum = getMax();
    double range = maximum - minimum;
    double offset = range * value;
    double ovalue = offset + minimum;

    std::ofstream ofs;
    ofs.open(_writePath);
    ofs << static_cast<int64_t>(ovalue);   // 典型 0~255
    ofs.close();
}
```

### 6.2 D-Bus 写入 DbusWritePercent::write()（`dbus/dbuswrite.cpp:56-105`）

通过 `org.freedesktop.DBus.Properties.Set` 写 `xyz.openbmc_project.Control.FanPwm.Target`：

```cpp
// dbus/dbuswrite.cpp:81-99（节选）
auto writeBus = sdbusplus::bus::new_default();
auto mesg =
    writeBus.new_method_call(connectionName.c_str(), path.c_str(),
                             "org.freedesktop.DBus.Properties", "Set");
mesg.append(ControlFanPwm::interface, ControlFanPwm::property_names::target,
            std::variant<uint64_t>(static_cast<uint64_t>(ovalue)));
auto resp = writeBus.call(mesg);
oldValue = static_cast<int64_t>(ovalue);
```

写前做变化检测（`:70-80`），值未变且非 force 则直接返回，减少总线流量。创建时同样用 `getService()` 做服务发现（`:38-54`）。读回风扇转速（`fan_tach`）走的是第 3 节完全相同的 D-Bus 订阅路径——**fan 自己也是 sensor**。

---

## 7. 失效安全：pid/zone.cpp

### 7.1 failsafe 判定与等级（zone.cpp:86-125, 186-210）

只要 `_failSafeSensors` 非空即进入 failsafe；每个失效传感器可带自己的安全占空比，取最大值作为最终值：

```cpp
// pid/zone.cpp:86-90
bool DbusPidZone::getFailSafeMode(void) const
{
    // If any keys are present at least one sensor is in fail safe mode.
    return !_failSafeSensors.empty();
}

// pid/zone.cpp:186-210（节选）
double DbusPidZone::getFailSafePercent(void)
{
    if (_failSafeSensors.empty()) { return _zoneFailSafePercent; }
    FailSafeSensorsMap::iterator maxData = std::max_element(
        _failSafeSensors.begin(), _failSafeSensors.end(),
        [](const FailSafeSensorPair& a, const FailSafeSensorPair& b) {
            return a.second.second < b.second.second;   // 取最大 failsafe duty
        });
    if ((*maxData).second.second == 0)  // 0 表示未配置，回退到 zone 级
    { return _zoneFailSafePercent; }
    return (*maxData).second.second;
}
```

`markSensorMissing()`（`:97-125`）在传感器缺失时登记原因；若在 `MissingIsAcceptable` 白名单内则不触发 failsafe。

### 7.2 setpoint 汇总（zone.cpp:132-167）

多个热 PID 的输出按 profile 聚合（累加或取最大），并跟踪全局最大值 `_maximumSetPoint`——它就成为风扇环的 RPM 目标：

```cpp
// pid/zone.cpp:132-167（节选）
if (getAccSetPoint()) { setPoints[profileName] += setPoint; }   // 累加模式
else { if (setPoints[profileName] < setPoint) { setPoints[profileName] = setPoint; } }
if (_maximumSetPoint < setPoints[profileName])
{
    _maximumSetPoint = setPoints[profileName];
    _maximumSetPointName = profileName;
}
```

---

## 8. 配置与启动

### 8.1 示例配置 examples/fan-info.json

结构为 `sensors[] + zones[]`，每个 zone 内嵌 `pids[]`。关键字段：sensor 的 `readPath`（D-Bus 对象路径）/ `writePath`（sysfs pwm）/ `min` / `max` / `timeout`；PID 的 `samplePeriod`、各系数、限幅、斜率。

```json
{
  "sensors": [
    { "name": "fan1", "type": "fan",
      "readPath": "/xyz/openbmc_project/sensors/fan_tach/fan1",
      "writePath": "/sys/devices/platform/ahb/ahb:apb/1e786000.pwm-tacho-controller/hwmon/**/pwm1",
      "min": 0, "max": 255 },
    { "name": "fleeting0", "type": "margin",
      "readPath": "/xyz/openbmc_project/extsensors/margin/fleeting0",
      "timeout": 4 }
  ],
  "zones": [
    { "id": 1, "minThermalOutput": 3000.0, "failsafePercent": 75.0,
      "pids": [
        { "name": "fan1-5", "type": "fan", "inputs": ["fan1", "fan5"],
          "setpoint": 90.0,
          "pid": { "samplePeriod": 0.1, "feedFwdGainCoeff": 0.01,
                   "outLim_min": 30.0, "outLim_max": 100.0,
                   "slewNeg": 0.0, "slewPos": 0.0 } },
        { "name": "fleetingpid0", "type": "margin", "inputs": ["fleeting0"],
          "setpoint": 10,
          "pid": { "samplePeriod": 1, "proportionalCoeff": 750.0,
                   "integralCoeff": 16.0, "integralLimit_min": 3000,
                   "integralLimit_max": 10000, "outLim_min": 3000,
                   "outLim_max": 10000, "slewNeg": -100.0, "slewPos": 0.0 } }
      ] }
  ]
}
```

- `type` 决定输入融合与控制器类型：`fan`→风扇环、`temp`/`margin`→热环、`power`/`powersum`→功耗
- `timeout`（fleeting 传感器）：超时按失效处理，触发 failsafe
- `samplePeriod`：该 PID 的周期；热环通常 1s、风扇环 0.1s

### 8.2 systemd 单元 phosphor-pid-control.service.in

```ini
[Unit]
Description=Phosphor-Pid-Control Margin-based Fan Control Daemon
After=xyz.openbmc_project.fansensor.service

[Service]
Restart=always
ExecStart=@BINDIR@/swampd
ExecReload=/bin/kill -HUP $MAINPID
RestartSec=5
StartLimitInterval=0
Type=simple

[Install]
WantedBy=@SYSTEMD_TARGET@
```

`ExecReload` 发 `SIGHUP` → 触发 `main.cpp:290-301` 的配置热重载；`After=fansensor.service` 保证先有风扇转速 sensor 再启动控制。

---

## 9. 关键文件速查索引

| 功能点 | 文件 | 关键函数 / 行号 |
|---|---|---|
| 入口 / 配置加载 / 信号 | `main.cpp` | `main():307`、`restartControlLoops():128`、`searchConfigurationPath():92` |
| 服务发现 | `dbus/dbushelper.cpp` | `getService():37`、`getProperties():69` |
| 对象路径 / match / 归一化 | `dbus/dbusutil.cpp` | `getMatch():144`、`scaleSensorReading():157`、路径构造 `:141` |
| 信号解析 | `dbus/dbuspassive.cpp` | `handleSensorValue():417`、`updateValue()` |
| PID 参数结构 | `pid/ec/pid.hpp` | `pid_info_t:19` |
| PID 算法 | `pid/ec/pid.cpp` | `ec::pid():37` |
| 循环调度 | `pid/pidloop.cpp` | `pidControlLoop():33`、`processThermals():20` |
| 热环 | `pid/thermalcontroller.cpp` | `inputProc():100`、`setptProc():176`、`outputProc():182` |
| 风扇环 | `pid/fancontroller.cpp` | `inputProc():55`、`setptProc():101`、`outputProc():126` |
| zone 状态 / failsafe | `pid/zone.cpp` | `getFailSafeMode():86`、`getFailSafePercent():186`、`addSetPoint():132` |
| sysfs 写 PWM | `sysfs/sysfswrite.cpp` | `SysFsWritePercent::write():13` |
| D-Bus 写 PWM | `dbus/dbuswrite.cpp` | `DbusWritePercent::write():56` |
| 失效日志 | `failsafeloggers/` | `builder.cpp`、`failsafe_logger.cpp` |
| 示例配置 | `examples/fan-info.json` | 全文 |
| systemd 单元 | `phosphor-pid-control.service.in` | 全文 |

## 10. 一句话贯通

`main.cpp` 读 `config.json` 构建 sensor / zone → 每个 zone 起 `pidControlLoop` → 热环（1s）从信号驱动的缓存融合温度/margin 跑 `ec::pid()` 得到目标 RPM → 风扇环（100ms）以该 RPM 为目标、以 `fan_tach` 实际转速（同样经 D-Bus 订阅）为反馈再跑一次 PID → 输出 PWM 经 `sysfs`/`DbusWritePercent` 写到硬件，全程由 zone 的 failsafe 逻辑兜底。

> **姊妹篇**：sensor 侧生产者（`phosphor-hwmon` + `dbus-sensors`）如何把物理值写成 `Sensor.Value.Value` 属性并发出 `PropertiesChanged`，见 `openbmc-sensor-sourcecode.md`。两份文档合起来即 fan↔sensor 的完整源码链路。
