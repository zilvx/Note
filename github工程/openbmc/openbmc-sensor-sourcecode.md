# OpenBMC sensor 侧源码精读（phosphor-hwmon + dbus-sensors）

> 本文是 `openbmc-fan-sourcecode.md` 的姊妹篇，整理 sensor 侧两个生产者的核心源码，逐段标注真实文件路径与行号。二者共同回答一个问题：**`xyz.openbmc_project.Sensor.Value.Value` 属性是谁、怎样写上去的**——也就是 fan 侧订阅链路（`getMatch()` / `handleSensorValue()`）的数据源头。
> 分析版本：`phosphor-hwmon` @ `8b1bcac`、`dbus-sensors` @ `2fe55719c`，源码位于 `/tmp/obmc-analysis/hwmon-src` 与 `/tmp/obmc-analysis/dbus-sensors-src`（从配方 `SRCREV` checkout）。

## 1. 两个生产者：为什么有两套 sensor 实现

OpenBMC 里发布 `Sensor.Value` 的主流实现有两个，机制相同（都是 sdbusplus 属性 setter 自动发 `PropertiesChanged`），但来源模型不同：

| 维度 | phosphor-hwmon | dbus-sensors |
|---|---|---|
| 触发方式 | udev 规则按硬件实例拉起 `phosphor-hwmon-readd` | systemd 常驻服务，从 EntityManager 读配置 |
| 配置来源 | `/etc/default/obmc/hwmon/%I.conf`（环境变量 GAIN/OFFSET/LABEL…） | EntityManager 的 `xyz.openbmc_project.Configuration.*` 对象 |
| 采集模型 | 一个进程轮询一个 hwmon 设备的所有 channel（同步 sdevent 定时器） | 每类 sensor 一个守护进程，异步 `boost::asio` 逐对象读 sysfs |
| 典型 sensor | 温度、电压、电流、功率（板载 hwmon 芯片） | fan_tach（风扇转速）、hwmontemp、ADC、IPMB、NVMe、PSU… |
| 默认周期 | `INTERVAL` 环境变量（常见 1000ms） | TachSensor 固定 `pwmPollMs = 500`ms |
| 本例关联 | 温度 → fan 热环的输入 | `fan_tach` → fan 风扇环的反馈 |

两者都写到同一个接口 `xyz.openbmc_project.Sensor.Value`（`dbus-sensors/src/sensor.hpp:32` 有常量 `sensorValueInterface`；hwmon 用生成的 `ValueObject`）。

```mermaid
graph TD
    U[udev 70-hwmon.rules] -->|ACTION=add| H[phosphor-hwmon-readd<br/>每设备一实例]
    SM[systemd + EntityManager] --> D[dbus-sensors<br/>fansensor/hwmontempsensor...]
    H -->|读 /sys/class/hwmon/hwmonX/tempY_input| HS[sysfs]
    D -->|读 /sys/class/hwmon/.../fanY_input| DS[sysfs]
    H -->|adjustValue: GAIN/OFFSET/10^scale| V1[xyz.openbmc_project.Sensor.Value.Value]
    D -->|updateValue: (raw+offset)*scale + 迟滞| V1
    V1 -->|setter 自动发 PropertiesChanged| F[fan 侧 swampd<br/>handleSensorValue()]
```

---

## 2. phosphor-hwmon：udev 触发 + 同步轮询 + 发布

### 2.1 启动链路：udev 规则 → systemd 模板 → main()

硬件枚举时由 udev 拉起（`70-hwmon.rules`）：

```udev
# 70-hwmon.rules
SUBSYSTEM=="hwmon", ACTION=="add", RUN="/usr/bin/start_hwmon.sh start %p %E{OF_FULLNAME}"
SUBSYSTEM=="hwmon", ACTION=="remove", RUN="/usr/bin/start_hwmon.sh stop %p %E{OF_FULLNAME}"
```

systemd 模板单元（`xyz.openbmc_project.Hwmon@.service`）把配置文件注入环境变量：

```ini
[Unit]
Description=Phosphor Hwmon Poller
ConditionFileNotEmpty=/etc/default/obmc/hwmon/%I.conf
After=xyz.openbmc_project.ObjectMapper.service

[Service]
Restart=on-failure
ExecStart=/usr/bin/phosphor-hwmon-readd -i ${HW_SENSOR_ID} -o %I
SyslogIdentifier=phosphor-hwmon-readd
EnvironmentFile=/etc/default/obmc/hwmon/%I.conf
```

入口 `main()` 在 `readd.cpp:33`，负责解析 `-i`/`-o` 参数后构造 `MainLoop` 并 `run()`。

### 2.2 类型映射表：sysfs 类型 → 单位/scale/namespace（hwmon.hpp:48-65）

这张表决定了物理量如何换算和对象路径落在哪个 layer：

```cpp
// hwmon.hpp:48-65
static constexpr auto typeAttrMap = {
    // 1 - hwmon class, 2 - unit, 3 - sysfs scaling factor, 4 - namespace
    std::make_tuple(hwmon::type::ctemp, ValueInterface::Unit::DegreesC, -3,
                    "temperature"),
    std::make_tuple(hwmon::type::cfan, ValueInterface::Unit::RPMS, 0,
                    "fan_tach"),
    std::make_tuple(hwmon::type::cvolt, ValueInterface::Unit::Volts, -3,
                    "voltage"),
    std::make_tuple(hwmon::type::ccurr, ValueInterface::Unit::Amperes, -3,
                    "current"),
    std::make_tuple(hwmon::type::cenergy, ValueInterface::Unit::Joules, -6,
                    "energy"),
    std::make_tuple(hwmon::type::cpower, ValueInterface::Unit::Watts, -6,
                    "power"),
};
```

温度 scale = -3（sysfs 读毫摄氏度 → D-Bus 用摄氏度），风扇 scale = 0（RPM 原值）。对应访问器 `getUnit()/getScale()/getNamespace()`（`:72-85`）。

### 2.3 数值换算 adjustValue()（sensor.cpp:95-118）

从环境变量读 `GAIN`/`OFFSET`（构造函数 `sensor.cpp:50-60`），应用线性变换后再乘 10^scale：

```cpp
// sensor.cpp:95-118（节选）
SensorValueType Sensor::adjustValue(SensorValueType value)
{
#if NEGATIVE_ERRNO_ON_FAIL
    if (value < 0) { return value; }   // 负值视为错误码
#endif
    // Adjust based on gain and offset
    value = static_cast<decltype(value)>(
        static_cast<double>(value) * _sensorAdjusts.gain +
        _sensorAdjusts.offset);

    if constexpr (std::is_same<SensorValueType, double>::value)
    {
        value *= std::pow(10, _scale);  // 温度 -3 → 毫度转度
    }
    return value;
}
```

### 2.4 定时器初始化与周期（mainloop.cpp:336-379, 445-452）

`sdeventplus` 定时器绑定 `MainLoop::read()`；周期来自环境变量 `INTERVAL`（微秒）：

```cpp
// mainloop.cpp:344-345
_event(sdeventplus::Event::get_default()),
_timer(_event, std::bind(&MainLoop::read, this))

// mainloop.cpp:376-379（run()）
std::function<void()> callback(std::bind(&MainLoop::read, this));
_timer.restart(std::chrono::microseconds(_interval));

// mainloop.cpp:445-450（init() 读 INTERVAL）
auto interval = env::getEnv("INTERVAL");
if (!interval.empty())
{
    _interval = std::strtoull(interval.c_str(), nullptr, 10);
}
```

### 2.5 读取主循环 read() 与发布（mainloop.cpp:454-576）

每轮遍历所有 sensor channel，按类型选 sysfs 属性（`input` / `average`），读值 → 换算 → 发布：

```cpp
// mainloop.cpp:470-484（选输入文件）
std::string input = hwmon::entry::input;
if (sensorSysfsType == hwmon::type::pwm) { input = ""; }
else if ((sensorSysfsType == hwmon::type::power) &&
         (phosphor::utility::isAverageEnvSet(sensorSetKey)))
{
    input = hwmon::entry::average;
}

// mainloop.cpp:528-538（读值 + 换算）
// Retry for up to a second if device is busy or has a transient error.
value = _ioAccess->read(sensorSysfsType, sensorSysfsNum, input,
                        hwmonio::retries, hwmonio::delay);
statusIface->functional(true);
value = sensor->adjustValue(value);

// mainloop.cpp:576（发布）
updateSensorInterfaces(obj, value);
```

`updateSensorInterfaces()`（`:109-132`）把值写入三个接口，其中 `VALUE` 分支是 fan 侧观察的那一步：

```cpp
// mainloop.cpp:109-132（节选）
void updateSensorInterfaces(InterfaceMap& ifaces, SensorValueType value)
{
    for (auto& iface : ifaces)
    {
        switch (iface.first)
        {
            case InterfaceType::VALUE:
            {
                auto& valueIface =
                    std::any_cast<std::shared_ptr<ValueObject>&>(iface.second);
                valueIface->value(value);   // ← sdbusplus setter，自动发 PropertiesChanged
            }
            break;
            case InterfaceType::WARN:
                checkThresholds<WarningObject>(iface.second, value);
                break;
            case InterfaceType::CRIT:
                checkThresholds<CriticalObject>(iface.second, value);
                break;
        }
    }
}
```

> `valueIface->value(value)` 是 sdbusplus 生成的属性 setter，`xyz.openbmc_project.Sensor.Value` 的 `Value` 属性带 `emits-change`，赋值即向总线广播 `PropertiesChanged(sa{sv}as)`——这正是 fan 侧 `getMatch()` 监听、`handleSensorValue()` 解析的信号。

对象路径在首次建对象时按 `typeAttrMap` 的 namespace 拼出（`/xyz/openbmc_project/sensors/<namespace>/<Label>`）；构造完成时 `emit_object_added()`（`:327`），供 `GetSubTreePaths` / `ObjectMapper` 发现。

---

## 3. dbus-sensors：EntityManager 配置 + 异步读取 + 迟滞发布

### 3.1 服务启动（xyz.openbmc_project.fansensor.service）

```ini
[Unit]
Description=Fan Sensor
Requires=xyz.openbmc_project.EntityManager.service
After=xyz.openbmc_project.EntityManager.service

[Service]
Type=dbus
BusName=xyz.openbmc_project.FanSensor
Restart=always
RestartSec=5
ExecStart=/usr/libexec/dbus-sensors/fansensor
```

`Requires/After=EntityManager` 说明配置来自 EntityManager 的对象树（与 hwmon 的环境变量模式完全不同）。`hwmontempsensor`、`adcsensor` 等服务同构。

### 3.2 基类 Sensor：迟滞参数初始化（sensor.hpp:73-92）

```cpp
// sensor.hpp:73-92（节选）
hysteresisTrigger = (max - min) * 0.01;     // 阈值触发迟滞 1%
hysteresisPublish = (max - min) * 0.0001;   // 属性发布迟滞 0.01%
```

这两个值按 sensor 的 Min/Max 动态计算——**值变化小于 0.01% 量程时不写 D-Bus**，抑制微小抖动，减少总线流量。

### 3.3 发布去抖 requiresUpdate()（sensor.hpp:551-560）

```cpp
// sensor.hpp:551-560
bool requiresUpdate(const double& lVal, const double& rVal) const
{
    const auto lNan = std::isnan(lVal);
    const auto rNan = std::isnan(rVal);
    if (lNan || rNan)
    {
        return (lNan != rNan);   // NaN 与非 NaN 之间变化必须发布
    }
    return std::abs(lVal - rVal) > hysteresisPublish;
}
```

### 3.4 属性写入 updateProperty()（sensor.hpp:534-549）

```cpp
// sensor.hpp:534-549
void updateProperty(
    std::shared_ptr<sdbusplus::asio::dbus_interface>& interface,
    double& oldValue, const double& newValue,
    const char* dbusPropertyName) const
{
    if (requiresUpdate(oldValue, newValue))
    {
        oldValue = newValue;
        if (interface && !(interface->set_property(dbusPropertyName, newValue)))
        {
            lg2::error("error setting property '{NAME}' to '{VALUE}'", ...);
        }
    }
}
```

`updateValueProperty()`（`:600-606`）以 `"Value"` 为属性名调用它，`internalSet` 标志区分内部采集与外部覆盖：

```cpp
// sensor.hpp:600-606
void updateValueProperty(const double& newValue)
{
    internalSet = true;                                   // 内部 set，非外部 overwrite
    updateProperty(sensorInterface, value, newValue, "Value");
    internalSet = false;
}
```

### 3.5 统一入口 updateValue()（sensor.hpp:498-526）

所有 dbus-sensors 的子类读到位后都调这个基类方法；读数状态不好时写 NaN 并把 sensor 标为 unavailable——这正是 fan 侧 `updateValue()` 把 NaN 判为 failed 并触发 failsafe 的上游来源：

```cpp
// sensor.hpp:498-526（节选）
void updateValue(const double& newValue)
{
    if (overriddenState) { return; }          // IPMI 等外部覆盖时忽略采集值
    if (!readingStateGood())
    {
        markAvailable(false);
        for (auto& threshold : thresholds) { ... }
        updateValueProperty(std::numeric_limits<double>::quiet_NaN());
        return;
    }
    updateValueProperty(newValue);
    updateInstrumentation(newValue);
    // 随后 checkThresholds() 处理阈值迟滞
}
```

### 3.6 风扇转速 TachSensor（fan/TachSensor.cpp）

**常量与接口创建**（`:45`、`:62-90`）：轮询周期 500ms；对象路径 `/xyz/openbmc_project/sensors/fan_tach/<name>`，接口 `xyz.openbmc_project.Sensor.Value`：

```cpp
// fan/TachSensor.cpp:45
static constexpr unsigned int pwmPollMs = 500;

// fan/TachSensor.cpp:62-76（构造节选）
inputDev(io, path, boost::asio::random_access_file::read_only),
sensorInterface = objectServer.add_interface(
    "/xyz/openbmc_project/sensors/fan_tach/" + name,
    "xyz.openbmc_project.Sensor.Value");
```

**异步读取 + 故障降频**（`:117-198`）：正常 500ms 轮询，读失败切到 `sensorFailedPollTimeMs` 慢轮询；读到整数 RPM 后 `updateValue(nvalue)`：

```cpp
// fan/TachSensor.cpp:172-197（handleResponse 节选）
if (!missing)
{
    if (!err)
    {
        const char* bufEnd = readBuf.data() + bytesRead;
        int nvalue = 0;
        std::from_chars_result ret =
            std::from_chars(readBuf.data(), bufEnd, nvalue);
        if (ret.ec != std::errc())
        {
            incrementError();
            pollTime = sensorFailedPollTimeMs;
        }
        else
        {
            updateValue(nvalue);          // 走基类 → updateValueProperty("Value")
        }
    }
    else { incrementError(); pollTime = sensorFailedPollTimeMs; }
}
restartRead(pollTime);
```

`restartRead()`（`:131-147`）用 `waitTimer` 定时后再次 `setupRead()`，形成异步循环。

### 3.7 温度 HwmonTempSensor（hwmon-temp/HwmonTempSensor.cpp）

同类机制，但读数带偏移/比例换算（`:43-50` 注释：温度毫摄氏度→摄氏度，IIO RAW 用 `(raw+offset)*scale`）：

```cpp
// hwmon-temp/HwmonTempSensor.cpp:174-206（handleResponse 节选）
if (!err)
{
    const char* bufEnd = readBuf.data() + bytesRead;
    int nvalue = 0;
    std::from_chars_result ret =
        std::from_chars(readBuf.data(), bufEnd, nvalue);
    if (ret.ec != std::errc()) { incrementError(); }
    else
    {
        updateValue((nvalue + offsetValue) * scaleValue);
    }
}
else { incrementError(); }
restartRead();
```

读数状态不佳时在 `setupRead()`（`:134-142`）直接写 NaN：

```cpp
if (!readingStateGood())
{
    markAvailable(false);
    updateValue(std::numeric_limits<double>::quiet_NaN());
    restartRead();
    return;
}
```

---

## 4. 两个生产者的对比与分工

| 环节 | phosphor-hwmon | dbus-sensors |
|---|---|---|
| 读 sysfs | `_ioAccess->read(...)` 同步读，带 retries（`mainloop.cpp:530`） | `inputDev.async_read_some_at()` 异步读（`TachSensor.cpp:120`） |
| 换算 | `adjustValue()`：gain/offset + 10^scale（按 `typeAttrMap`） | 各自实现：`(raw+offset)*scale` 或直接整数 RPM |
| 发布接口 | `valueIface->value(value)`（生成的 ValueObject setter） | `updateValueProperty()` → `set_property("Value", ...)` |
| 去抖 | 无显式迟滞（每周期直接 setValue） | `requiresUpdate()` 用 `hysteresisPublish=(max-min)*0.0001` |
| 故障处理 | `statusIface->functional()`；读失败 `exit(EXIT_FAILURE)` 由 systemd 重启 | 写 NaN + `markAvailable(false)`，慢轮询降频 |
| 服务模型 | udev 每设备一个 `Hwmon@.service` 实例 | 每类 sensor 一个常驻服务 + EntityManager 配置 |

**共同点（对 fan 侧的契约一致）**：都把值写进 `xyz.openbmc_project.Sensor.Value.Value`，都由 sdbusplus 属性 setter 自动发 `PropertiesChanged`，对象路径都在 `/xyz/openbmc_project/sensors/<layer>/<name>`。因此 fan 侧的订阅代码无需关心值来自 hwmon 还是 dbus-sensors。

---

## 5. 与 fan 侧源码的闭环对照

把三个文件串起来看，一条温度值的完整旅程：

```
phosphor-hwmon mainloop.cpp:530   读 sysfs temp1_input（毫摄氏度）
        ↓ :538 adjustValue()  →  ×10^-3 → 摄氏度
        ↓ :576 updateSensorInterfaces() → valueIface->value(value)
        ↓ sdbusplus setter 自动发 PropertiesChanged(sa{sv}as)
D-Bus 总线  ←  fan 侧 dbusutil.cpp:144 getMatch() 订阅此信号
        ↓ fan 侧 dbuspassive.cpp:417 handleSensorValue() 解析 Value
        ↓ fan 侧 dbusutil.cpp:157 scaleSensorReading() 归一化入缓存
fan 侧 thermalcontroller.cpp:105 getCachedValue() → ec::pid() → 目标 RPM
```

若 sensor 侧写的是 NaN（`HwmonTempSensor.cpp:139` 或 `sensor.hpp:514`），fan 侧 `handleSensorValue()` 判定非有限值 → zone 进入 failsafe → `FanController::outputProc()` 把 PWM 钳到安全占空比（`fancontroller.cpp:142-163`）。这条异常路径同样跨越两个仓库。

---

## 6. 关键文件速查索引

### phosphor-hwmon @ 8b1bcac

| 功能点 | 文件 | 关键函数 / 行号 |
|---|---|---|
| 入口 | `readd.cpp` | `main():33` |
| 类型/单位/scale/namespace 表 | `hwmon.hpp` | `typeAttrMap:48`、`getScale():77` |
| GAIN/OFFSET 读取 | `sensor.cpp` | 构造函数 `:50`、`:56` |
| 数值换算 | `sensor.cpp` | `adjustValue():95` |
| 定时器 / 周期 | `mainloop.cpp` | 构造 `:344`、run `:379`、INTERVAL `:445` |
| 读主循环 | `mainloop.cpp` | `read():454`、读值 `:530`、换算 `:538` |
| D-Bus 发布 | `mainloop.cpp` | `updateSensorInterfaces():109`、`valueIface->value():119`、`:576` |
| udev 触发 | `70-hwmon.rules` | 全文 |
| systemd 模板 | `xyz.openbmc_project.Hwmon@.service` | 全文 |

### dbus-sensors @ 2fe55719c

| 功能点 | 文件 | 关键函数 / 行号 |
|---|---|---|
| 接口常量 | `src/sensor.hpp` | `sensorValueInterface:32` |
| 迟滞参数 | `src/sensor.hpp` | `hysteresisTrigger/Publish:89-90` |
| 发布去抖 | `src/sensor.hpp` | `requiresUpdate():551` |
| 属性写入 | `src/sensor.hpp` | `updateProperty():534`、`updateValueProperty():600` |
| 统一更新入口 | `src/sensor.hpp` | `updateValue():498` |
| 风扇转速采集 | `src/fan/TachSensor.cpp` | `setupRead():117`、`handleResponse():149`、`updateValue(nvalue):187` |
| 温度采集 | `src/hwmon-temp/HwmonTempSensor.cpp` | `setupRead():134`、`handleResponse():174`、换算 `:197` |
| fansensor 服务 | `service_files/xyz.openbmc_project.fansensor.service` | 全文 |

## 7. 一句话贯通

两个生产者把硬件物理值变成 D-Bus 属性：**phosphor-hwmon** 由 udev 按设备拉起，每秒同步读 sysfs、按 `typeAttrMap` 做 gain/offset/10^scale 换算后调 `valueIface->value()`；**dbus-sensors** 由 EntityManager 配置驱动，各类 sensor 守护进程异步读 sysfs、经基类 `updateValue()` 做 `(max-min)*0.0001` 迟滞后 `set_property("Value", ...)`。两者写的是同一个 `xyz.openbmc_project.Sensor.Value.Value`，setter 自动广播 `PropertiesChanged`——fan 侧的 `swampd` 正是订阅这个信号来驱动两级 PID 闭环。
