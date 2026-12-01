# OpenBMC fan 微组件功能介绍

> 本文整理自"请你介绍 openbmc 的 fan 微组件实现了什么功能"一问的回复。
> fan 微组件指守护进程 **`phosphor-pid-control`（进程名 `swampd`）**——一个按配置运行的**闭环温控/风扇调速器**。
> 配套文档：`openbmc-fan-sensor-dbus.md`（通信流程）、`openbmc-fan-sourcecode.md`（源码精读）、`openbmc-sensor-sourcecode.md`（sensor 侧源码）、`openbmc-fan-codebuddy-guide.md`（IDE 打开与代码导航）。

## 1. 一句话定位

它的核心使命：**把机箱内各区域的温度维持在安全范围内，靠动态调节风扇转速实现，同时兼顾功耗、噪声和失效安全**。

下面这张图把 fan 微组件的职责按"输入 → 核心控制 → 输出 → 安全兜底"分层展示：

```mermaid
graph TD
    subgraph IN[输入：多源传感器融合]
        DB[(D-Bus<br/>Sensor.Value)]
        SYS[(sysfs<br/>/sys/class/hwmon)]
        IPMI[(IPMI OEM<br/>Set Sensor Value)]
    end

    subgraph CORE[核心控制：分区闭环调速]
        Z[Zone 温区<br/>每个 zone 独占风扇 + 关联传感器]
        TH[热环 ThermalController<br/>1s：温度/margin → PID → 目标 RPM]
        FN[风扇环 FanController<br/>100ms：目标 RPM vs 实际转速 → PID → PWM]
        Z --> TH --> FN
    end

    subgraph OUT[输出]
        PWM[写 /sys/class/hwmon/hwmonX/pwmY<br/>0~255 占空比]
        PUB[(发布 D-Bus<br/>FanPwm / fan_tach)]
    end

    subgraph SAFE[安全兜底]
        FS[Failsafe<br/>传感器失效 → 安全转速]
        CD[Chassis delta<br/>进出风口温差 ≤15℃]
        LOG[调优与日志<br/>-t 整定 / -l CSV]
    end

    IN --> CORE
    CORE --> OUT
    SAFE -.约束.-> CORE
    OUT -.转速反馈.-> IN
```

## 2. 核心功能：分区闭环调速

系统被划分为若干 **zone（温区）**。每个 zone 独占至少一组风扇、关联若干温度传感器（传感器可跨 zone 共享）。swampd 为每个 zone 跑一条独立控制回路，采用**两级 PID 串级控制**：

| 环 | 控制器 | 周期 | 输入 | 输出 |
|---|---|---|---|---|
| 热环（外环） | `ThermalController` | 1 秒 | 该区温度（取最大值）、margin（取最小值） | **目标转速 RPM** |
| 风扇环（内环） | `FanController` | 100 毫秒 | 目标 RPM + `fan_tach` 实际转速反馈 | **PWM 占空比** |

串级的好处：外环管"温度够不够凉"，内环管"风扇有没有听话转到目标转速"，抗扰动能力比单环强。

> 代码层面对应 `pid/thermalcontroller.cpp`、`pid/fancontroller.cpp`、`pid/ec/pid.cpp`，详见 `openbmc-fan-sourcecode.md`。

## 3. 输入：多源传感器融合

温度/转速数据不局限于一种来源，源码支持三路输入：

- **D-Bus**：订阅 `xyz.openbmc_project.Sensor.Value`（前面实测的那条链路，`phosphor-hwmon` 与 `dbus-sensors` 两个生产者写入）；
- **sysfs**：直接读 `/sys/class/hwmon`；
- **IPMI OEM 命令**：主机侧可注入 BMC 读不到的温度或 margin 值（`Set Sensor Value`），用于风道依赖主机业务的场景。

## 4. 输出：写硬件 + 对外发布

- 把 PID 算出的百分比换算成 0~255，写入 `/sys/class/hwmon/hwmonX/pwmY` 控制风扇（或经 D-Bus `Properties.Set` 写 `xyz.openbmc_project.Control.FanPwm.Target`）；
- 同时把风扇转速等信息发布到 D-Bus（`FanPwm`、`fan_tach`），供 Redfish/WebUI 展示和 IPMI `Get Fan Tach` 读取。

风扇转速（`fan_tach`）走的是与温度**完全相同**的订阅路径，作为风扇环的反馈输入，构成"温度 → RPM 设定 → PWM → 实际转速 → 再比较"的完整闭环。

## 5. 安全与运维功能

这部分是它作为"生产级组件"的关键：

| 功能 | 作用 |
|---|---|
| **Failsafe** | 传感器失效/值非法（NaN、超时）时把风扇拉到安全转速，避免过热烧机；`failsafeloggers` 记录触发原因 |
| **Chassis delta** | 强制出风口与进风口温差 ≤15℃，满足数据中心规格 |
| **margin / fleeting 传感器** | 支持带 timeout 的"瞬时裕量"传感器，超时按失效处理 |
| **调优与日志** | `-t` 从 `/etc/thermal.d/setpoint` 读固定 RPM 目标做整定；`-l` 输出 CSV（`epoch_ms,setpt,fan1..N,fleeting,failsafe`）便于 PID 参数调优 |
| **配置灵活** | 从 `/usr/share/swampd/config.json` 或 D-Bus 对象读取 zone/fan/sensor/PID 参数，改动后重启生效 |

配置重载由 `SIGHUP` 触发（`ExecReload=/bin/kill -HUP $MAINPID`），无需重启进程。

## 6. 需要注意：两代 fan 组件

OpenBMC 里 fan 相关其实有**两代组件**：

| 代际 | 组件 | 特点 |
|---|---|---|
| 新版（当前主流） | `phosphor-pid-control`（swampd） | D-Bus 配置 + 两级 PID 串级，本文分析对象 |
| 旧版 | `phosphor-fan-control` | 基于 `Control.Thermal` 接口的简单调速 |

之前在 evb-ast2600 的 QEMU 镜像上看到的是旧的 `phosphor-fan-control`（inactive）；而源码分析与本文聚焦的是 swampd 这套。

## 7. 小结

fan 微组件本质是一个**配置驱动的分区闭环控制器**：以温度为输入、PWM 为输出、两级 PID 为算法、failsafe 为安全底线。它与 sensor 微组件没有直接调用关系，完全通过 D-Bus 的 `Sensor.Value` / `PropertiesChanged` 解耦协作——这也正是 `openbmc-fan-sensor-dbus.md` 里详述的通信契约。
