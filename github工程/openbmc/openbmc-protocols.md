# OpenBMC 经典协议梳理

> 按通信方向与层次整理 OpenBMC 工程中的经典协议：从对外的管理接口，到内部服务总线，再到主机与硬件接口。
> 结合本机编译出的 `evb-ast2600` 镜像中的实际组件说明。
>
> **源码精读版**：[`openbmc-protocols-sourcecode.md`](./openbmc-protocols-sourcecode.md) —— 逐协议给出报文结构、状态机、`file:line` 代码锚点、本构建启用状态，并纠正本文若干不准确表述（RMCP 头长度、KCS 仓库边界、PLDM PDU 长度、SNMP/time-manager 职责等）。

---

## 1. 协议分层总览

```mermaid
graph TD
    subgraph L1["北向管理协议（对外）"]
        Redfish["Redfish<br/>REST + JSON"]
        IPMI["IPMI<br/>KCS + LAN"]
        WebUI["WebUI / KVM<br/>HTTP + RFB/VNC"]
        SSH["SSH / SOL<br/>Shell + 串口重定向"]
    end
    subgraph L2["网络基础服务"]
        SNMP["SNMP<br/>告警 Trap"]
        NTP["NTP<br/>时间同步"]
        DHCP["DHCP / DNS<br/>mDNS 发现"]
        Syslog["Syslog<br/>远程日志"]
    end
    subgraph L3["内部通信骨架"]
        DBus["D-Bus / sdbusplus<br/>所有 phosphor-* 服务通过它通信"]
    end
    subgraph L4["主机与硬件接口"]
        KCS["KCS / eSPI<br/>主机管理接口"]
        PLDM["PLDM / MCTP<br/>设备管理与传输"]
        I2C["I2C / SMBus<br/>传感器与 EEPROM"]
        SPI["SPI / LPC<br/>Flash 与主机总线"]
    end
    L1 --> L2 --> L3 --> L4
```

---

## 2. 北向管理协议（管理员 / 上层系统访问 BMC）

### Redfish
当下最核心的协议，RESTful + JSON，通过 HTTPS 提供服务树（`/redfish/v1/...`）。它正在全面替代 IPMI，是现在新增功能的首选接口。编译镜像中的 `bmcweb` 就是它的服务端实现，`webui-vue` 前端也是直接调 Redfish API。

### IPMI
老牌经典，1998 年的标准，至今仍是兼容性基石。分两种形态：
- 板内走 **KCS**（主机与 BMC 的共享内存 / IO 端口）
- 网络上走 **RMCP+**（UDP 623）

`ipmitool` 是它的标配命令行工具，`phosphor-ipmi-host`、`phosphor-ipmi-net` 负责实现。

### KVM over IP / RFB (VNC)
远程图形控制台（键盘、视频、鼠标重定向），由 `obmc-ikvm` 实现。WebUI 里点开的"远程控制台"就是它。

### SSH / SOL (Serial over LAN)
- **SSH**：登录 BMC shell（如 `root@127.0.0.1:2222`）
- **SOL**：把主机串口通过 IPMI 重定向到网络，用于远程查看主机 BIOS / 内核启动日志

---

## 3. 内部通信骨架

### D-Bus
OpenBMC 架构的灵魂。虽然它不是"网络协议"而是进程间通信总线，但每个 OpenBMC 工程师都必须熟悉。

- 所有 `phosphor-*` 服务不直接互相调用，而是通过 D-Bus 暴露对象和方法，形成一棵对象树（如 `/xyz/openbmc_project/sensors/temperature/...`）
- 接口定义集中在 `phosphor-dbus-interfaces`
- C++ 绑定是 `sdbusplus`
- **Redfish 本质上是把 D-Bus 对象映射成 REST 资源**

---

## 4. 网络基础服务

| 协议 | 作用 | 相关组件 |
|---|---|---|
| SNMP | 告警 Trap，接入传统网管系统 | `phosphor-snmp` |
| NTP | 时间同步，日志时间戳依赖它 | systemd-timesyncd |
| DHCP / DNS / mDNS | 网络配置与服务发现 | `phosphor-networkd`（mDNS 由 avahi-daemon 提供） |
| Syslog | 远程日志 | rsyslog |

这些属于"配好就不用管"但出问题时绕不开的协议。

---

## 5. 主机与硬件接口（BMC 对下）

### I2C / SMBus
最经典的板级总线，接温度传感器、EEPROM（FRU）、风扇控制器。`phosphor-hwmon` 通过它读传感器。

### KCS / eSPI / LPC
主机与 BMC 的物理管理通道。IPMI 就跑在 KCS 之上；eSPI 是新一代替代 LPC 的总线。

### PLDM / MCTP
现代数据中心协议（DMTF 标准），用于主机与 BMC、BMC 与周边设备之间的固件管理、传感器、BIOS 配置，正逐步承担更多原本由 IPMI 做的事。

### SPI / LPC
SPI 接 BMC 的启动 Flash——编译出的 `.static.mtd` 镜像就是烧进这颗 Flash 的。

---

## 6. 小结

如果只挑三个最经典的协议：

1. **IPMI** — 传统管理
2. **Redfish** — 现代管理
3. **D-Bus** — 内部架构

理解了这三个，OpenBMC 的主干就通了；其余协议都是围绕这三者做外围支撑。
