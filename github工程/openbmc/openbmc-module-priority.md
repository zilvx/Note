# OpenBMC 重点模块关注优先级

> 整理时间：2026-11-30。起因是回答“BMC 还有哪些重点关注的模块？”——在已经梳理完 fan/sensor、固件升级、上下电三条主线之后，把剩余值得投入的模块按优先级排一份清单。
>
> 仓库名以 `openbmc-repo-inventory.md` 里实测的 124 个 git 缓存为准，纠正了几处口语化叫法：`settings-manager` 实为 `phosphor-settingsd`，`object-manager` 实为 `phosphor-objmgr`，IPMI 主机面实为 `phosphor-host-ipmid` / `phosphor-net-ipmid`。

---

## 1. 优先级总览

| 优先级 | 模块方向 | 主要上游仓 | 为什么值得看 | 关联已有笔记 |
|---|---|---|---|---|
| 已梳理 | 风扇 / 传感器 | `phosphor-hwmon`、`dbus-sensors`、`phosphor-pid-control` | 已完成 D-Bus 链路实测与源码精读 | `openbmc-fan-sensor-dbus.md`、`openbmc-fan-function.md`、`openbmc-fan-sourcecode.md`、`openbmc-sensor-sourcecode.md` |
| 已梳理 | 固件升级 | `phosphor-bmc-code-mgmt` | 已完成 TFTP → MANIFEST → Activation 全链路分析 | `openbmc-firmware-update.md`、`openbmc-firmware-sourcecode.md` |
| 已梳理 | 上下电 | `phosphor-state-manager`、`phosphor-power-control` | 已完成 systemd target + D-Bus 调用链分析 | `openbmc-power-control.md`、`openbmc-power-sourcecode.md` |
| **P0** | 日志 / SEL / dump | `phosphor-logging`、`phosphor-debug-collector` | 现场排障入口，与已验证的 D-Bus 事件链直接衔接 | 无 |
| **P0** | Redfish / IPMI | `bmcweb`、`webui-vue`、`phosphor-host-ipmid`、`phosphor-net-ipmid` | 用户真正触达 BMC 的界面；尚未读过 HTTP → D-Bus 的转换 | `evb-ast2600-构建与验证报告.md`（仅验证过 80/443 可用） |
| **P0** | 串口 / KVM | `obmc-console`、`obmc-ikvm` | 远程运维基础能力，镜像里已启用 `obmc-ikvm` | `evb-ast2600-构建与验证报告.md` |
| **P1** | 网络 / 时间 | `phosphor-networkd`、`phosphor-time-manager` | 静态 IP、主机名、NTP 是其它服务的前置条件 | 无 |
| **P1** | 用户 / 证书 / 安全 | `phosphor-user-manager`、`phosphor-certificate-manager` | 鉴权、TLS、账户体系；安全启动/签名校验视发行版配置而定 | 无 |
| **P1** | 配置 / D-Bus 骨架 | `phosphor-settingsd`、`phosphor-dbus-interfaces`、`phosphor-objmgr` | 所有模块共用的持久化配置与对象注册地基 | `openbmc-protocols.md` |
| **P2** | 硬件拓扑 / FRU | `entity-manager`、`phosphor-inventory-manager` | 决定“这块板子有哪些传感器和风扇”，与具体板卡强相关 | `openbmc-repo-inventory.md` |
| **P2** | LED / watchdog | `phosphor-led-manager`、`phosphor-watchdog` | 状态指示与硬件复位兜底 | 无 |
| **P2** | SNMP / 遥测 | `phosphor-snmp`、`telemetry` | 告警上报与指标采集，面向监控系统 | `openbmc-protocols.md` |

> 图例：P0 = 优先补，P1 = 基础面，P2 = 按板卡/项目需要再深入。

---

## 2. P0：先把“出问题时怎么看”补齐

### 2.1 `phosphor-logging`

- 把 D-Bus 上的 error log 落盘，并维护 SEL（System Event Log）。
- 前面 fan/sensor 分析里提到的“异常发布”“阈值越过”最终会被这里记录成事件。
- 典型链路：组件调用 `xyz.openbmc_project.Logging.Create` → 生成 error log 对象 → 按配置决定是否进 SEL / 上报 Redfish `LogEntry`。
- 关注点：`Entry` 对象的属性、AdditionalData、Resolution、与 systemd journald 的关系。

### 2.2 `phosphor-debug-collector`

- 负责 BMC crash dump、日志打包、离线 dump 生成与下载，是现场排障的主要入口。
- 关注点：dump 的触发条件（error log 匹配 `errors_watch.yaml`、core 文件、ramoops/pstore、手动/外部 `CreateDump`；本版本仓库内部没有 watchdog 触发逻辑）、文件落点、通过 bmcweb 下载的接口。详见 `openbmc-p0-modules.md`。

### 2.3 为什么先读这一组

QEMU 里的 D-Bus 链路已经实测过（`busctl` 直接看到 `PropertiesChanged`），顺着“事件怎么被记录、怎么被取出来”继续读，衔接最自然，也最容易形成闭环验证。

---

## 3. P0：管理入口——用户真正接触 BMC 的地方

### 3.1 `bmcweb` + `webui-vue`

- `bmcweb`：C++ 实现的 HTTP/HTTPS 服务器，提供 Redfish REST API，并把 REST 请求翻译成 D-Bus 调用。
- `webui-vue`：前端 Vue 应用，构建时被打包进镜像，由 bmcweb 提供静态资源。
- 当前进度：只在 QEMU 里验证了 80/443 返回 200、`bmcweb.service` active，**尚未读过请求路由与 D-Bus 映射代码**。
- 建议切入点：Redfish `/redfish/v1/Systems/{id}`、`/redfish/v1/Chassis/{id}/Thermal` 的处理函数 → `sdbusplus` 调用 `ObjectMapper.GetObject` + `Properties.GetAll`。

### 3.2 IPMI 命令面：`phosphor-host-ipmid` / `phosphor-net-ipmid`

- `phosphor-host-ipmid`：主机侧 IPMI（通过 BT/KCS 或 shared memory）。
- `phosphor-net-ipmid`：网络侧 IPMI（UDP 623），是 `ipmitool -I lanplus` 的服务端。
- 大量老运维工具仍然依赖 IPMI，理解它与 Redfish 的并存关系很重要。

### 3.3 `obmc-console` / `obmc-ikvm`

- `obmc-console`：把主机串口转发到 TCP/SSH，支持多客户端。
- `obmc-ikvm`：远程 KVM（键盘/视频/鼠标），evb-ast2600 镜像已通过 `EXTRA_IMAGE_FEATURES` 和 `IMAGE_INSTALL` 启用。
- 这两块和 WebUI 的“远程控制”页面直接对应。

---

## 4. P1：基础服务

### 4.1 网络与时间

- `phosphor-networkd`：BMC 网络配置层，负责静态 IP、DHCP、主机名、MAC 等，最终落到 systemd-networkd 配置。
- `phosphor-time-manager`：时间源管理（NTP/手动时间），与 chrony 配合。
- 为什么重要：SSH、Redfish、TFTP 升级、NTP 同步都依赖它；QEMU 里 eth0 拿到 `10.0.2.15/24` 就是这一层在起作用。

### 4.2 用户、证书与安全

- `phosphor-user-manager`：本地账户、密码策略、IPMI 用户与权限映射。
- `phosphor-certificate-manager`：TLS 证书 lifecycle，bmcweb 的 HTTPS 依赖它。
- 安全启动 / 镜像签名校验：与具体 meta 层配置相关，本次 124 个缓存仓库里没有单独出现对应组件，后续按实际发行版确认。

### 4.3 配置与 D-Bus 骨架

- `phosphor-settingsd`：持久化配置服务（注意不是 `phosphor-settings-manager`）。
- `phosphor-dbus-interfaces`：所有 D-Bus 接口的 YAML 定义，生成 C++ 绑定；前面 fan/sensor 用到的 `Sensor.Value`、`Metric.Value` 就来自这里。
- `phosphor-objmgr`：ObjectMapper 实现，提供 `GetObject` / `GetSubTree` / `GetSubTreePaths`，是所有跨组件寻址的入口。
- 这一组是前面所有模块的“地基”，建议在读完一个上层模块后回头补。

---

## 5. P2：按板卡或项目需要再深入

### 5.1 硬件拓扑 / FRU

- `entity-manager`：以 JSON 描述板卡上的芯片、总线、传感器布局，决定系统里应实例化哪些设备。
- `phosphor-inventory-manager`：资产/FRU 信息，向 Redfish 暴露 Chassis、Assembly、FRU 等资源。
- 与具体硬件强相关：换 machine（romulus → x570d4u → evb-ast2600）时，变化最大的就是这一层。

### 5.2 LED / watchdog

- `phosphor-led-manager`：LED 状态与行为组（如 BMC 心跳、主机状态灯）。
- `phosphor-watchdog`：硬件/软件看门狗，超时后可触发复位或产生 SEL 事件；若要联动 dump，是由外部组件调用 `Dump.Create.CreateDump`，而非 debug-collector 内部监听 watchdog。

### 5.3 SNMP / 遥测

- `phosphor-snmp`：SNMP agent，把 D-Bus 上的状态暴露成 OID，并支持 trap。
- `telemetry`：指标采集与历史数据，Redfish `TelemetryService` 的后端。
- 面向监控/告警系统集成，不是单机功能闭环所必需。

---

## 6. 建议阅读顺序

1. `phosphor-logging` + `phosphor-debug-collector`：先建立“事件如何产生与留存”的心智模型。
2. `bmcweb` 的 Redfish 路由：跟一个具体 GET 请求走到 D-Bus，补上 HTTP → D-Bus 这一环。
3. `phosphor-networkd` + `phosphor-time-manager` + `phosphor-user-manager`：补齐网络、时间、鉴权三件套。
4. `phosphor-settingsd` + `phosphor-dbus-interfaces` + `phosphor-objmgr`：回头补地基。
5. `entity-manager` + `phosphor-inventory-manager`：理解板卡描述如何变成运行期对象。
6. `phosphor-led-manager` / `phosphor-watchdog` / `phosphor-snmp` / `telemetry`：按项目需要选读。

---

## 7. 与本地源码目录的关系

当前 `~/Desktop/Projects/openbmc-sources/` 只有 7 个仓：

```
hwmon-src          dbus-sensors-src     dbus-if-src
pid-control-src    bmc-code-mgmt-src    state-manager-src
power-control-src
```

按本清单推进时，需要陆续从 VM 的 `~/yocto-cache/downloads/git2/` 或上游复制新增仓库。建议优先补：

```
phosphor-logging-src
phosphor-debug-collector-src
bmcweb-src
phosphor-host-ipmid-src
phosphor-networkd-src
phosphor-settingsd-src
```

每完成一组，同步产出一份 Markdown 精读到本笔记目录，并按需补一张调用链 SVG。
