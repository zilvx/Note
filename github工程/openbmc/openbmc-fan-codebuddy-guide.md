# OpenBMC 风扇模块代码：CodeBuddy 打开与快速导读

> 整理自「用 CodeBuddy 打开 OpenBMC 风扇模块代码」这一步操作：把源码在 IDE 中打开，并建立一份按行号可跳转的代码导航索引。
> 详细逐段精读见 `openbmc-fan-sourcecode.md`；通信链路见 `openbmc-fan-sensor-dbus.md`；功能介绍见 `openbmc-fan-function.md`。

## 1. 打开的是什么

| 项 | 值 |
|---|---|
| 模块 | `phosphor-pid-control`（进程名 `swampd`） |
| 分析 commit | `60fafd1` |
| 本地路径 | `~/Desktop/Projects/openbmc-sources/pid-control-src` |
| 来源 | Yocto 配方 `SRCREV` checkout 的持久副本（非 `/tmp` 临时目录） |
| IDE | CodeBuddy CN v1.106.1，单根工作区，根目录即上述路径 |

它在 OpenBMC 里承担**按分区闭环调速**的职责：传感器值经 D-Bus 推送进来，两级 PID 算出 PWM，最后写进 hwmon 的 `pwmY` 节点。

## 2. 在 CodeBuddy 中打开（可复现）

CLI 位置：`~/.codebuddy/bin/buddycn`（软链到 `/Applications/CodeBuddy CN.app/Contents/Resources/app/bin/code`）。

```bash
S=~/Desktop/Projects/openbmc-sources/pid-control-src

# 文件夹 + 多个源文件在同一个新窗口打开（关键：一次性传参）
buddycn -n "$S" \
  "$S/main.cpp" \
  "$S/pid/ec/pid.cpp" \
  "$S/pid/pidloop.cpp" \
  "$S/pid/fancontroller.cpp" \
  "$S/pid/zone.cpp" \
  "$S/dbus/dbuspassive.cpp" \
  "$S/sysfs/sysfswrite.cpp"

# 需要跳到某一行时
buddycn -r -g "$S/main.cpp:307"
```

踩过的两个坑：

1. `buddycn -n <folder1> <folder2> ...` 传多个文件夹**不会**建立多根工作区，静默 `exit=0` 却没有新窗口；「单个文件夹 + 多个文件」才可靠。
2. `-r -g <file:line>` 会送到 CLI 认定的「最后活动窗口」，可能是屏幕后方的旧窗口，而非当前最前面的窗口。所以最好让文件夹和文件在**同一次调用**里打开；行号没跳对就手动 `Ctrl+G`。

窗口是否真打开，可以这样核实（比看命令行返回值可靠）：

```bash
# 新窗口的工作区根目录
cat ~/Library/Application\ Support/CodeBuddy\ CN/User/workspaceStorage/*/workspace.json

# 最近打开记录
python3 -c "import sqlite3,json,os; p=os.path.expanduser('~/Library/Application Support/CodeBuddy CN/User/globalStorage/state.vscdb'); c=sqlite3.connect('file:'+p+'?mode=ro',uri=True); d=json.loads(c.execute(\"select value from ItemTable where key='history.recentlyOpenedPathsList'\").fetchone()[0]); print(json.dumps(d['entries'][:3],ensure_ascii=False,indent=2))"
```

## 3. 代码导读（按阅读顺序）

| 顺序 | 文件 | 行 | 看什么 |
|---|---|---|---|
| ① | `main.cpp` | 307 | 入口：加载配置、构建 Zone、启动 D-Bus 与 PID 循环 |
| ② | `dbus/dbuspassive.cpp` | 417 | `handleSensorValue()`：订阅 `PropertiesChanged`，解析温度/转速写入缓存 |
| ③ | `pid/ec/pid.cpp` | 37 | `pid()`：P/I/D + 前馈、输出限幅与积分抗饱和 |
| ④ | `pid/pidloop.cpp` | 33 | 双环调度：风扇环 100ms / 热环 1s 的时间片推进 |
| ⑤ | `pid/fancontroller.cpp` | 126 | `outputProc()`：把 PID 输出转成 PWM |
| ⑥ | `pid/zone.cpp` | 200 | 分区 failsafe：传感器失效时抬到安全占空比 |
| ⑦ | `sysfs/sysfswrite.cpp` | 13 | 最终写 `/sys/class/hwmon/hwmonX/pwmY` |

配套导航图：![风扇模块代码导航图](fan-codebuddy-guide.svg)

## 4. 一句话串起控制链路

**传感器数据经 D-Bus 推送 → DbusPassive 接收 → 热环算 RPM 目标 → 风扇环算 PWM → SysFsWrite 落硬件**；`zone.cpp` 全程兜底。

```mermaid
graph LR
    A[Sensor.Value<br/>PropertiesChanged] --> B[dbuspassive.cpp:417<br/>handleSensorValue]
    B --> C[pidloop.cpp:33<br/>双环调度 1s / 100ms]
    C --> D[ec/pid.cpp:37<br/>PID + 限幅]
    D --> E[fancontroller.cpp:126<br/>outputProc]
    E --> F[sysfswrite.cpp:13<br/>写 pwmY]
    C -.失效时.-> G[zone.cpp:200<br/>failsafe 安全占空比]
    G --> F
```

## 5. 关联源码（对照阅读）

这些目录与 `pid-control-src` 同在 `~/Desktop/Projects/openbmc-sources/`，另一个已打开的 `openbmc-sources` 窗口里可以直接对照：

| 目录 | 作用 |
|---|---|
| `dbus-sensors-src` | TachSensor 转速采集、HwmonTempSensor 温度采集（数据生产者） |
| `hwmon-src` | phosphor-hwmon：轮询 sysfs、更新 `Sensor.Value.Value` |
| `dbus-if-src` | D-Bus 接口契约 YAML（`Sensor.Value`、`Control.FanPwm` 等） |

## 6. 小结

- 风扇模块本体是**一个守护进程 + 一份 JSON 配置**，不直接调用 sensor 侧代码，全靠 D-Bus 解耦。
- 读代码时优先抓「入口 → 订阅 → 双环 → PID → 输出」这条主线，`zone.cpp` 的 failsafe 是生产环境的关键兜底。
- 本页是导航索引；逐段代码解析（含 `builder.cpp`、`dbusconfiguration.cpp`、IPMI OEM 入口等）见 `openbmc-fan-sourcecode.md`。
