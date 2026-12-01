# OpenBMC 协议源码精读：从报文到代码

> 配套文档：`openbmc-protocols.md`（协议分层总览）、`openbmc-p0-modules.md`（管理面模块）、`openbmc-embedded-stack.md`（嵌入式栈）。
> 本文不复述"某协议是什么"，而是回答：**协议在 OpenBMC 代码里以什么数据结构、什么状态机、什么 D-Bus 调用落地**。
> 所有 `file:line` 锚点基于 `~/Desktop/Projects/openbmc-sources/` 中已固化的 22 个上游仓快照，以及 `~/Desktop/Projects/openbmc` metadata 主仓。

---

## 0. 先纠正高层文档里的几处不准确表述

| `openbmc-protocols.md` 的说法 | 源码事实 | 证据 |
|---|---|---|
| RMCP 头 6 字节 | **基础头 4 字节**（version/reserved/seq/class）；IPMI 2.0 另有 session 头（payloadType/sessID/seq/len） | `net-ipmid-src/message_parsers.hpp:51-72`、`:149-165` |
| IPMI 板内"走 KCS" | KCS 物理状态机**不在** host-ipmid 仓，而在内核 `ipmi_kcs` + `kcsbridge`（`phosphor-ipmi-kcs`）；host-ipmid 只接 D-Bus 信号 `org.openbmc.HostIpmi.ReceivedMessage` | `host-ipmid-src/ipmid-new.cpp:871-875`；`meta-phosphor/recipes-phosphor/ipmi/phosphor-ipmi-kcs_git.bb:16,29` |
| Chassis Power Off = cmd 0x02 data 0x02 | cmd 0x02 是 Chassis Control，**data 0x00 才是 Power Off，0x02 是 Power Cycle** | `host-ipmid-src/chassishandler.hpp:11-16`、`:1450-1485` |
| `phosphor-network` 管 DHCP/DNS | 实际仓名是 **`phosphor-networkd`**；它把 D-Bus 属性翻译成 `/etc/systemd/network/*.network` | `networkd-src/src/ethernet_interface.cpp:947-988` |
| `phosphor-snmp` 实现 SNMP agent | 它只生成 **trap 目标配置守护进程** + libsnmp 封装；`snmpd.conf` 来自 net-snmp 配方 | `snmp-src/meson.build:77-104`；`net-snmp_5.9.5.2.bb:13,127` |
| time-manager 有 `SetTime/GetTime` 方法 | 当前版本只有 `Time.EpochTime.Elapsed`（uint64 微秒）属性；同步模式是 `Time.Synchronization.TimeSyncMethod` | `dbus-if-src/yaml/xyz/openbmc_project/Time/EpochTime.interface.yaml:3-15`；`time-manager-src/bmc_epoch.cpp:113-126` |
| PLDM PDU 头 8 字节 | **PLDM PDU 头是 3 字节**；EID/SOM/EOM/CRC 是 MCTP 包字段 | `libpldm-src/include/libpldm/base.h:190-211` |
| GetTID = 0x01 | 本版本 `SetTID=0x01`、`GetTID=0x02`；GetDateTime 属 BIOS 类型 0x0c | `libpldm-src/include/libpldm/base.h:37-44`；`bios.h:44` |
| hwmon 配置是 JSON | phosphor-hwmon 用 `/etc/default/obmc/hwmon/*.conf` 环境变量；JSON 属 entity-manager | `hwmon-src/xyz.openbmc_project.Hwmon@.service:3,8`；`hwmon-src/README.md:72-88` |
| 本构建启用 eSPI / PLDM | eSPI 无 `CONFIG_ASPEED_ESPI`；PLDM 无 `pldm.inc`、无服务进程 | `meta-aspeed/.../aspeed-g6/defconfig:150-162`；`evb-ast2600.conf:24` |

---

## 1. 协议全景：报文形态 → 实现仓 → 代码锚点

| 层次 | 协议 / 报文形态 | 实现组件 | 源码锚点 |
|---|---|---|---|
| 北向 | HTTPS/1.1 + Redfish JSON；`OData-Version: 4.0` | bmcweb | `bmcweb-src/http/http_server.hpp:68-90`、`redfish-core/include/query.hpp:124-142` |
| 北向 | RMCP/RMCP+ over UDP 623；netfn/cmd/checksum | net-ipmid | `net-ipmid-src/message_parsers.hpp:51-72`、`message.hpp:57-109` |
| 北向 | RFB/VNC（5900）+ WebSocket 透传 | obmc-ikvm + bmcweb | `obmc-ikvm-src/ikvm_server.cpp:30-59`、`bmcweb-src/features/kvm/kvm_websocket.hpp:32-53` |
| 北向 | SOL payload + `\0obmc-console.default` 裸字节流 | net-ipmid + obmc-console | `net-ipmid-src/sol/sol_manager.hpp:23`、`obmc-console-src/console-socket.c:29-54` |
| 内部 | D-Bus method/signal/property；`sias`、`a{sas}`、`sa{sv}as` | sdbusplus + phosphor-dbus-interfaces | `sdbusplus-src/include/sdbusplus/message/types.hpp:220-260`、`dbus-if-src/yaml/xyz/openbmc_project/ObjectMapper.interface.yaml:8-95` |
| 网络 | SNMPv2c Trap（OID 1.3.6.1.4.1.49871） | phosphor-snmp + dbus-monitor | `snmp-src/snmp_notification.cpp:60-97`、`dbus-monitor-src/src/snmp_trap.cpp:23-50` |
| 网络 | `.network` 的 DHCP/DNS/NTP/Address | phosphor-networkd | `networkd-src/src/ethernet_interface.cpp:923-1043` |
| 网络 | `timedate1.SetTime/SetNTP` | phosphor-time-manager | `time-manager-src/bmc_epoch.cpp:175-195`、`manager.cpp:140-158` |
| 南向 | hwmon sysfs `temp1_input/fan1_input/pwmN` | phosphor-hwmon / dbus-sensors | `hwmon-src/sysfs.hpp:8-20`、`hwmonio.cpp:120-131` |
| 南向 | `/dev/i2c-N` + `I2C_SLAVE_FORCE`/SMBus ioctl | dbus-sensors | `dbus-sensors-src/src/mcu/MCUTempSensor.cpp:115-150` |
| 南向 | SPI-NOR MTD 分区 + `flashcp` | image_types_phosphor + obmc-update.sh | `meta-phosphor/classes/image_types_phosphor.bbclass:54-72`、`:288-335` |
| 南向 | KCS/BT over LPC | kernel + kcsbridge | `aspeed-g6/defconfig:150-153`、`phosphor-ipmi-kcs_git.bb:16,29` |
| 南向 | PLDM PDU（3B）over MCTP msg type 1 | libpldm + mctpd/demux | `libpldm-src/include/libpldm/base.h:190-211`、`src/transport/mctp-demux.c:51-65` |

配套图：`protocol-stack-impl.svg`（分层实现图）、`protocol-request-chains.svg`（Redfish 与 IPMI 两条请求链对照）。

---

## 2. 北向管理协议

### 2.1 Redfish / HTTP：一个 GET 请求经历了什么

#### (1) 监听端口来自 systemd，不在 C++ 里写死

`bmcweb.socket.in` 把端口、协议、认证级别编码进 fd 名：

```
config/bmcweb.socket.in:4-9
ListenStream=@BMCWEB_PORT@
FileDescriptorName=bmcweb_@BMCWEB_PORT@_@HTTP_LEVEL_ALLOWED@_@HTTP_AUTH_LEVEL@
```

`App::setupSocket()` 用 `sd_listen_fds_with_names` 取出 fd，拆分第 3 段决定 HTTP/HTTPS：

```
http/app.hpp:134-181  // name looks like bmcweb_443_https_auth
httpType = getHttpType(socknameComponents[2]);
// 无 fd 时 fallback 18080
```

meson 默认 `https_port=443`（`meson.options:397-403`）；`insecure-disable-ssl` 时自动改 80（`config/meson.build:127-135`）。这解释了实测中 80/443 同时可用：一个 socket 单元对两个端口各起一个 fd。

#### (2) TLS 与解析循环

- TLS context：`src/ssl_key_handler.cpp:505-576`，OpenSSL、密码表、`verify_peer`（mTLS 严格模式）、ALPN `h2`、session cache。
- 连接入口：`http/http_connection.hpp:207-235` 用 `async_detect_ssl` 嗅探首字节，决定握手还是明文。
- 解析循环：`doReadHeaders()` → `afterReadHeaders()`（认证）→ `doRead()` → `handle()` → keep-alive 回到 `doReadHeaders()`（`http_connection.hpp:646-702`、`:840-847`）。

#### (3) 路由是编译期参数化的 trie

```cpp
// http/app.hpp:30-32
#define BMCWEB_ROUTE(app, url) app.template route<crow::utility::getParameterTag(url)>(url)
```

`getParameterTag` 数 `<str>` 占位符个数（`http/utility.hpp:36-66`），`Router::newRuleTagged` 据此选 `TaggedRule<std::string>` 等（`http/routing.hpp:52-70`）。`Router::validate()` 按 methods 位图展开成每个 verb 的 trie，另建 404/405/upgrade 表（`routing.hpp:130-180`）；404/405 的区别就是 `Allow` 头是否为空（`:303-341`）。

具体绑定：

```cpp
// redfish-core/lib/service_root.hpp:127-137
BMCWEB_ROUTE(app, "/redfish/v1/")
    .privileges(redfish::privileges::getServiceRoot)
    .methods(boost::beast::http::verb::get)(...handleServiceRootGet...);
// redfish-core/lib/systems.hpp:3609-3622
BMCWEB_ROUTE(app, "/redfish/v1/Systems/<str>/")...
```

注册总表在 `redfish-core/src/redfish.cpp:74-92` 的 `RedfishService` 构造函数。

#### (4) Redfish 语义在 JSON 字段里

`nlohmann::json` 是唯一 JSON 库（`http_response.hpp:49-51`）。ServiceRoot 直接写 `@odata.type` / `@odata.id` / `RedfishVersion` / `Links`（`service_root.hpp:45-108`）；集合的 `Members` 来自 D-Bus `GetSubTreePaths`，再逐条填 `@odata.id` 和 `Members@odata.count`（`systems_utils.hpp:90-97`）；单资源的 `Actions["#ComputerSystem.Reset"]["target"]` 在 `systems.hpp:3110-3116`。

协议层前置处理 `setUpRedfishRoute` 校验 `OData-Version` 必须为 `4.0`、回写同名头、解析 `$expand/$select/$filter`（`query.hpp:124-204`）。ETag 用 `std::hash<nlohmann::json>` 生成，命中 `If-None-Match` 则清空 body 返回 **304**（`http_response.hpp:257-277`、`:320-333`）。默认序列化 `application/json`，缩进 2 空格（`complete_response_fields.hpp:129-164`）。

#### (5) 认证是"四选一"的协议栈

`include/authentication.hpp:263-303` 按顺序尝试：mTLS → `X-Auth-Token` → Cookie → `Authorization: Token` → `Authorization: Basic`。

- Basic：base64 解码按 `:` 切分，再 `pam_start("webserver", ...)`（`authentication.hpp:43-67`、`pam_authenticate.hpp:146-157`）；PAM 配置还要求用户属于 `redfish` 组（`config/pam-webserver:3-8`）。
- Cookie：`BMCWEB-SESSION`（HttpOnly）+ `XSRF-TOKEN`，写请求必须带 `X-XSRF-TOKEN` 且常量时间比较（`authentication.hpp:139-196`、`cookies.hpp:13-22`）。GET 免 CSRF。
- Session POST：`/redfish/v1/SessionService/Sessions` → PAM → `generateUserSession()`；WebUI（带 `X-Requested-With`）拿 cookie，标准 Redfish 客户端拿 `X-Auth-Token` 响应头 + `Location`，状态 **201**（`redfish_sessions.hpp:202-216`、`:242-287`）。token 20 字符、默认 1800s 超时（`sessions.hpp:32-56`、`:444-484`）。
- 未认证时：浏览器 Accept 为 HTML 则 **302** 到 `/?next=...#/login`，否则 **401 + `WWW-Authenticate: Basic`**（`forward_unauthorized.hpp:24-66`）。

#### (6) WebSocket 只是隧道

`doUpgrade()` 检查 `Connection: upgrade` + `Upgrade: websocket`（`http_connection.hpp:320-337`），Beast 完成 101 握手并计算 `Sec-WebSocket-Accept`；cookie 认证时把 `Sec-WebSocket-Protocol` 当 CSRF token 比较（`websocket_impl.hpp:75-99`）。后端桥接：

- KVM：`/kvm/0/` → TCP `127.0.0.1:5900`，WS 二进制帧 ↔ RFB 字节流透明转发（`features/kvm/kvm_websocket.hpp:32-53`、`:108-117`、`:183-211`）。
- 串口：`/console0/` → D-Bus `Console.Access.Connect` 拿 unix fd → `socket.assign()`（`features/serial/obmc_console.hpp:264-271`、`:134-152`）。

#### (7) 前端闭环

`webui-vue-src/src/store/api.js:1-34` 是统一 axios 封装：`Accept: application/json`、`X-Requested-With: XMLHttpRequest`、`withCredentials: true`、开启 `etag: true`（正好对上后端 ETag）。登录从响应头取 `location` 与 `x-auth-token`（`AuthenticanStore.js:71-85`），CSRF token 存 `XSRF-TOKEN` cookie 并作为 WebSocket subprotocol：`new WebSocket(url, [token])`（`SerialOverLanConsole.vue:113-117`），后端按此校验（`websocket_impl.hpp:91-97`）。

---

### 2.2 IPMI：RMCP+ 会话与命令分派

#### (1) 三层报文头

```
UDP/623
 └─ RMCP 基础头(4B): version=6, reserved, seq=0xFF, class=0x07(IPMI)/0x06(ASF)
     └─ IPMI 2.0 Session 头(6B+): payloadType(0x00 IPMI / 0x01 SOL / 0x10 OpenSession / 0x12..15 RAKP), sessID, sessSeq, payloadLength
         └─ IPMI LAN 消息: rsaddr, netfn/LUN, cs, rqaddr, rqseq, cmd + data + checksum
```

- 结构体：`net-ipmid-src/message_parsers.hpp:51-72`、`:149-165`；`message.hpp:57-95`。
- 校验：version==6、seq==0xFF、class 合法，否则抛错（`message_parsers.cpp:27-44`）；ASF class 走 RMCP Ping/PONG，但本构建默认 `RMCP_PING` 未开（`meson.options:3-8`）。
- checksum 算法是 `0x100 - sum(bytes)`（`message.hpp:106-109`）。**注意**：本快照只在生成应答时调用 `crc8bit`，入站包未做 checksum 校验——这是实现上的缺口，排障时要知道。

#### (2) 会话建立：走 IPMI 2.0 的 Open Session + RAKP，不是 1.5 的 Challenge

| 步骤 | netfn/cmd 或 payload | handler |
|---|---|---|
| Get Channel Auth Capabilities | 0x06/0x38 | `command/channel_auth.cpp:26-88` |
| Get Cipher Suites | 0x06/0x54 | `command/channel_auth.cpp:187-286`（读 `cipher_list.json`） |
| Open Session Request | payload 0x10 | `command/open_session.cpp:12-116` |
| RAKP 1→2 | payload 0x12 | `command/rakp12.cpp:69-366` |
| RAKP 3→4 | payload 0x14 | `command/rakp34.cpp:67-274` |
| Set Privilege / Close Session | 0x06/0x3B、0x3C | `command/session_cmds.cpp:19-88`、`:245-326` |

状态机在 `host-ipmid-src/include/ipmid/sessiondef.hpp:47-53`：`inactive → setupInProgress → active → tearDownInProgress`。

密钥链：用户密码作 userKey → SIK = HMAC(RC_RAND‖BMC_RAND‖priv‖userLen‖user)（`rakp34.cpp:189-221`）→ K1 = HMAC(SIK, const_1) 作完整性密钥、K2 = HMAC(SIK, const_2) 作 AES-CBC 密钥（`integrity_algo.cpp:16-20`、`rakp34.cpp:45-65`）→ 每包 ICV 用 HMAC-SHA1-96 截断 12 字节（`auth_algo.cpp:17-49`、`message_parsers.cpp:319-371`）。

#### (3) UDP 收包与 D-Bus 跨仓桥接

systemd socket `ListenDatagram=623`（`phosphor-ipmi-net@.socket:4-6`）→ `sd_listen_fds` 接管（`sd_event_loop.cpp:162-193`）→ `recvmsg` + `IP_PKTINFO` 保证从原 IP 回包（`socket_channel.hpp:140-227`）。

net-ipmid 自带一张小表（`command_table.hpp:210-274`）；表未命中时**不是加载 host provider**，而是发 D-Bus：

```cpp
// net-ipmid-src/command_table.cpp:101-103
"xyz.openbmc_project.Ipmi.Host", "/xyz/openbmc_project/Ipmi",
"xyz.openbmc_project.Ipmi.Server", "execute", netFn, lun, cmd, commandData, options
```

host 侧在 `ipmid-new.cpp:898-904` 注册该 method，`executionEntry()` 重建 Context 后查 `handlerMap`（`ipmid-new.cpp:492-588`）。表 key 是 `(netfn << 8) | cmd`（`ipmid-new.cpp:103-115`），handler 通过 `ipmi::registerHandler` 注册（`handler.hpp:574-580`），provider `.so` 由 `dlopen` 加载（`:653-687`）。

两条典型命令：

- **Chassis Control**（0x00/0x02，data 0x00 = Power Off）→ `chassishandler.cpp:1446-1505` → `initiateChassisStateTransition()` → 写 `/xyz/openbmc_project/state/chassis0` 的 `RequestedPowerTransition`（`:911-930`）。
- **Get Sensor Reading**（0x04/0x2D）→ `sensorhandler.cpp:568-673` → `sensordatahandler.hpp:219-279` 读 `Sensor.Value`（double），按 scale/exponent/M 系数量化成 IPMI reading。

#### (4) SOL 与 KCS 的仓库边界

SOL 在本仓**实现了 payload 层**：payload type 0x01（`message.hpp:17`），命令 0x48/0x49/0x4A/0x4B（`sol_module.cpp:12-52`），数据面 `sol/sol_cmds.cpp:17-71`；它连接 `\0obmc-console.default` 拿裸串口（`sol/sol_manager.hpp:23`、`sol_manager.cpp:29-86`）。序号/确认/重传由 SOL 层负责，obmc-console 侧只有字节流。

KCS 物理状态机不在已固化源码内：内核 `CONFIG_ASPEED_KCS_IPMI_BMC=y` + `/dev/ipmi-kcsN`（`aspeed-g6/defconfig:150-153`），`kcsbridge` 读 cdev（`phosphor-ipmi-kcs_git.bb:16,18,29`），再通过 `org.openbmc.HostIpmi.ReceivedMessage` 信号把字节交给 host-ipmid（`ipmid-new.cpp:871-875`）。

---

### 2.3 KVM over IP：RFB + V4L2 + USB HID

obmc-ikvm 只负责"把视频设备和 HID gadget 桥到 RFB"，RFB 版本握手、Security Type、ClientInit/ServerInit、FramebufferUpdate 请求都由 **libvncserver 0.9.15** 内部处理（配方 `libvncserver_0.9.15.bb:47-54`，本仓无该源码）。本仓调用 `rfbGetScreen()` 并把命令行交给库（`ikvm_server.cpp:30-32`），监听地址强制 `localhost`（`:23,54`），`rfbInitServer()` 启监听（`:56`）。服务参数只有 `-v/-k/-p`，没有 `-rfbauth`，因此实际只有 **Security Type None**（`obmc-ikvm.service:8`）。

视频链路：

- V4L2：`VIDIOC_QUERYCAP`（`ikvm_video.cpp:452`）、`VIDIOC_G_FMT`/`S_DV_TIMINGS`（`:475,:326`）、`REQBUFS→QUERYBUF→mmap→QBUF→STREAMON`（`:304-411`）、`DQBUF` 取帧（`:139`）。本 fork 不用 `VIDIOC_S_FMT`。
- JPEG：色度抽样与质量经 `VIDIOC_S_CTRL`（`:498-540`），质量可用 `-q` 调；帧推送按像素格式分支——JPEG 直接手工拼 `rfbFramebufferUpdateMsg` + Tight header + `rfbTightJpeg`：`ikvm_server.cpp:231-245`；RGB 走 `rfbMarkRectAsModified()`。

输入链路：RFB `KeyEvent/PointerEvent` 回调注册在 `ikvm_server.cpp:58-59`；键盘 report 8 字节（修饰键 + 6 scancode，`ikvm_input.cpp:146-220`），鼠标 report 6 字节（按键 + X/Y 绝对坐标 + 滚轮，`:222-276`），分别 `write()` 到 `/dev/hidg0`、`/dev/hidg1`（`:316`、`:348`）。这两个节点由 `create_usbhid.sh` 经 configfs 创建（keyboard protocol=1/report_length=8，mouse protocol=2/report_length=6，`:59-64,:101-106`），绑定 UDC 后内核生成设备节点。

浏览器访问路径：`WebUI → wss://bmc/kvm/0/ → bmcweb 透明代理 → 127.0.0.1:5900 → obmc-ikvm`。本 QEMU 镜像中 `/dev/video0` 存在但 ikvm 未自动启动（服务无条件 `ConditionPathIsMountPoint=/sys/kernel/config`，且无 `Wants=`），HID gadget 未绑定 UDC，所以 `/dev/hidg*` 不存在——这与前面的实测完全一致。

---

### 2.4 SSH / SOL / 串口：一条裸字节流上的三种入口

obmc-console 的核心抽象是 **abstract UNIX socket** `\0obmc-console.<id>`：

```c
// obmc-console-src/console-socket.c:29,41-54
#define CONSOLE_SOCKET_PREFIX "obmc-console"
snprintf(sun_path + 1, ..., CONSOLE_SOCKET_PREFIX ".%s", id);
sun_path[0] = '\0';
```

默认 id 是 `default`（`config.c:289-306`），server `bind` + `listen(...,1)`（`socket-handler.c:451-490`）。socket 上是**无协议头的裸字节流**：收包直接 `console_data_out()` 写 tty（`socket-handler.c:270-291`、`console-server.c:624-627`），tty 侧读进 ringbuffer（`:1015-1027`），每个客户端一个 consumer（`:321-348`）。唯一的"转义协议"是客户端本地 `~.` 断开（`console-client.c:70-110`）。

三种入口：

| 入口 | 接入方式 | 代码 |
|---|---|---|
| SSH shell | 普通 22 端口登录 BMC | 常规 dropbear/openssh |
| SSH 串口 | TCP 2200 systemd socket → dropbear forced command `obmc-console-client` | `conf/obmc-console-ssh.socket.in:5-6`、`obmc-console-ssh@.service.in:12-19` |
| IPMI SOL | net-ipmid 连同一个 abstract socket，包 SOL 序号/确认 | `sol/sol_manager.cpp:29-86` |
| WebUI 串口 | bmcweb 经 D-Bus `Console.Access.Connect` 拿 fd | `features/serial/obmc_console.hpp:264-271` |

`ttyS4` 是 BMC 自己的调试串口（`SERIAL_CONSOLES = "115200;ttyS4"`，`evb-ast2600.conf:19`）；`ttyVUART0` 是经 LPC 桥接主机串口的虚拟 UART（内核 `CONFIG_SERIAL_8250_ASPEED_VUART=y`，`aspeed-g6/defconfig:146`；udev 规则 `61-aspeed-vuart.rules:1`），obmc-console 还给它加 `SYSTEMD_WANTS` 拉起 server（`80-obmc-console-uart.rules.in:1-2`）。配置用 iniparser 解析 `obmc-console.conf` / `server.<tty>.conf`（`config.c:39-131`）。

---

## 3. 内部骨架：D-Bus 协议细节

### 3.1 接口即协议定义（IDL）

`phosphor-dbus-interfaces` 用 YAML 描述接口，文件名由接口名按 `.` 拆目录得到：

```python
# sdbusplus-src/tools/sdbusplus/interface.py:16-26
filename = os.path.join(rootdir, name.replace(".", "/") + ".interface.yaml")
```

字段：`properties` / `methods` / `signals` / `enumerations`（注意不是 `enums`）/ `associations` / `paths`（`interface.py:28-36`）。例如 `GetObject` 的 wire 签名是 `s as → a{sas}`，写成 `dict[string,array[string]]`（`dbus-if-src/yaml/xyz/openbmc_project/ObjectMapper.interface.yaml:8-25`）；`GetSubTreePaths` 是 `s i as → as`，`depth=0` 表示**不限制深度**（`:74-95`）。

meson 对每个接口跑 `sdbus++`，产出 5 个文件：`common.hpp / server.hpp / server.cpp / aserver.hpp / client.hpp`（`dbus-if-src/gen/xyz/openbmc_project/ObjectMapper/meson.build:5-29`；`sdbus++-gen-meson:442-450`）。接口名拆成 C++ 命名空间 `sdbusplus::common::xyz::openbmc_project::sensor::Value`（`namedelement.py:18-23`），对象路径约定写在 yaml 的 `paths:` 段（`Sensor/Value.interface.yaml:145-149`），并由 `path.py:20-41` 校验格式。

### 3.2 wire 签名 ↔ C++ 类型

`type_id<T>()` 在 `sdbusplus-src/include/sdbusplus/message/types.hpp:220-260` 做编译期映射：`s→std::string`、`o→object_path`、`g→signature`、`as→vector<string>`、`a{ss}→map`、`(sss)→tuple`、`v→variant`。生成器侧对应表在 `tools/sdbusplus/property.py:251-269`。

典型调用封装 `async_method_call`：new_method_call → append → async_send（`include/sdbusplus/asio/connection.hpp:177-193`）。variant 解包靠 `sd_bus_message_verify_type` 逐个试探（`message/read.hpp:365-398`），服务端按属性名 `std::get<T>`（`templates/interface.server.cpp.mako:29-42`）。

### 3.3 为什么不直接按 bus name 调用：ObjectMapper

接口定义规定全局**只有一个** mapper：`/xyz/openbmc_project/ObjectMapper`（`ObjectMapper.interface.yaml:1-5`）。因为同一接口（如 `Sensor.Value`）由多个服务托管在不同路径上（FanSensor、TempSensor…），客户端必须先查 `(path → service)` 映射：

```
bmcweb-src/redfish-core/lib/sensors.hpp:274-280
GetSubTree("/xyz/openbmc_project/sensors", 2, ["xyz.openbmc_project.Sensor.Value"])
  → a{sa{sas}}  (path → service → interfaces)
然后对每个 path: Properties.GetAll(service, path, interface) → a{sv}
```

`Properties.GetAll/Get/Set` 的封装在 `sdbusplus-src/include/sdbusplus/asio/property.hpp:20-25,:50-71,:113-117`。服务端 vtable 由生成器产出（`property.server.vtable.cpp.mako:1-12`）。

关联对象用 `xyz.openbmc_project.Association.Definitions`（`a(sss)`：forward/reverse/endpoint），mapper 物化出 `<path>/<forward>` 与 `<endpoint>/<reverse>` 两个 `xyz.openbmc_project.Association` 对象（yaml `:1-11`、`Association.interface.yaml:5-13`）。风扇拓扑查询就是 `GetAssociatedSubTreePaths("<chassis>/cooled_by", ...)`（`bmcweb-src/redfish-core/include/utils/fan_utils.hpp:111-117`）。

### 3.4 信号与 match rule

`match_rules::propertiesChanged(path, interface)` 生成：

```
type='signal',path='/xyz/...',member='PropertiesChanged',
interface='org.freedesktop.DBus.Properties',arg0='xyz.openbmc_project.Sensor.Value',
```

代码在 `sdbusplus-src/include/sdbusplus/bus/match.hpp:157-174`，订阅经 `sd_bus_add_match`（`src/bus/match.cpp:10-20`）。信号签名是 `sa{sv}as`：arg0 接口名、arg1 变化属性字典、arg2 失效属性名。

`phosphor-dbus-monitor` 把 yaml 配置（`example/example.yaml:28-73` 的 group/watch/filter/callback）生成成 `PropertyWatchOfType<T>`（`templates/generated.hpp.mako:273-286`），启动时先订阅 `InterfacesAdded`（`propertywatchimpl.hpp:43-46`）再订阅 `PropertiesChanged`（`:71-79`），解包 `std::get<T>`、过 filter、触发 callback（`:158-191`）。elog callback 最终调 `phosphor::logging::report<T>()`（`elog.hpp:73-80`）——这就是"属性越限 → D-Bus 信号 → error log → SNMP trap"这条链的中间一跳。

---

## 4. 网络基础服务：配置协议而非协议栈本身

### 4.1 SNMP：trap 目标配置 + net-snmp

`phosphor-snmp` 产出两个东西（`snmp-src/meson.build:77-104`）：

1. `phosphor-network-snmpconf`：D-Bus 服务名 `xyz.openbmc_project.Network.SNMP`，对象 `/xyz/openbmc_project/network/snmp/manager`，但实现的接口是 **`xyz.openbmc_project.Network.Client`**（Address/Port/TransportProtocol）与 `Client.Create`（`snmp_conf_manager.cpp:35-70`、`Client.interface.yaml:1-24`）。manager 落盘为 cereal 二进制 `/var/lib/phosphor-snmp/managers/<id>`（`snmp_serialize.cpp:57-76`），**不写 snmpd.conf**。
2. `libsnmp`：trap 发送封装。SNMPv2c、community 硬编码 `public`（`snmp_notification.cpp:60-71`，代码里带 TODO issue 链接），OID `1.3.6.1.4.1.49871.1...`（`snmp_notification.hpp:180-221`），MIB 在 `mibs/NotificationMIB.txt:25,43-80`。

trap 触发源是 dbus-monitor 的 `ErrorTrap` 配置（`meta-ibm/.../snmp-config.yaml:8-18`）→ `snmp_trap.cpp:23-50` → libsnmp 遍历 manager 发 PDU。该集成可被 `phosphor-no-snmp` DISTRO feature 关闭（`phosphor-dbus-monitor_git.bb:7-8`）。

### 4.2 DHCP / DNS / 静态 IP：D-Bus → systemd-networkd

`phosphor-networkd` 把 `/xyz/openbmc_project/network/...` 对象翻译成 `/etc/systemd/network/00-bmc-<intf>.network`（`network_manager_main.cpp:19,60-62`；`config_parser.cpp:47-50`）：

| D-Bus 属性 | `.network` 字段 | 代码 |
|---|---|---|
| DHCP4 / DHCP6 | `DHCP=ipv4/ipv6/true/false` | `ethernet_interface.cpp:947-948` |
| StaticNameServers / DomainName / StaticNTPServers | `DNS=` / `Domains=` / `NTP=` | `:960-979` |
| Static IP（origin=Static） | `Address=` | `:981-989` |
| DefaultGateway(6) | `[Route] Gateway=` + `GatewayOnLink=true` | `:991-1012` |
| DHCPConfiguration 子对象 | `[DHCPv4]/[DHCPv6] UseDNS/UseNTP/...` | `:1026-1043` |

主机名不是写 `.network`，而是转调 `org.freedesktop.hostname1.SetStaticHostname`（`system_configuration.cpp:78-99`）。mDNS/Avahi 由 distro feature 启用（`phosphor-base.inc:115-118`），但 phosphor-networkd 源码里 `avahi|mdns` 零命中——它不管 Avahi 服务名。

### 4.3 时间：timesyncd 而非 chrony

`phosphor-time-manager` 只暴露 `Elapsed`（微秒）属性写 `org.freedesktop.timedate1.SetTime`（`bmc_epoch.cpp:175-195`），读取直接用 `system_clock::now()`（`:197-201`）；epoch 转可读 UTC 字符串用 `gmtime_r`（`:51-61`），**没有 ISO8601 解析器**。NTP 开关写 `timedate1.SetNTP(bool,false)`（`manager.cpp:140-158`）。NTP server 来源有两条：`EthernetInterface.NTPServers` → `.network` 的 `NTP=`（`ethernet_interface.cpp:960-965`），或 DHCP 的 `[DHCPv4] UseNTP`。

本构建默认 `systemd-timesyncd`（`systemd_%.bbappend:3-16` 打开 `timesyncd/timedated/networkd/resolved`）；chrony 仅在 `df-chrony` distro feature 下由 image bbappend 安装（`chrony.inc:1-2`、`obmc-phosphor-image.bbappend:5`）。

### 4.4 Syslog

默认 rsyslog 配置是 `*.* /dev/null`（`rsyslog/server.conf:1`），`imjournal` 输入未进默认 PACKAGECONFIG（`rsyslog_%.bbappend:2-5,17-20`）；应用日志由 lg2 走 D-Bus + journal 双写（`logging-src/meson.options:53-57`）。远端日志由 `phosphor-rsyslog-config` 动态配置：D-Bus `xyz.openbmc_project.Syslog.Config` / `/xyz/openbmc_project/logging/config/remote`，接口同样是 `Network.Client`，写 `/etc/rsyslog.d/server.conf` —— TCP 为 `*.* @@host:port`，UDP 为 `*.* @host:port`，禁用时回写 `*.* /dev/null`（`phosphor-rsyslog-config/server-conf.cpp:222-254`）。

---

## 5. 南向硬件与主机总线

### 5.1 I2C / SMBus：两条用户态路径

**路径 A（主流）：内核 hwmon 驱动 → sysfs。** phosphor-hwmon 用 `ifstream` 读文件（`hwmonio.cpp:28-43`），路径拼接规则 `path/type+id[_entry]`（`sysfs.hpp:8-20`）：`temp1_input`、`fan1_input`、`pwm1`、`pwm1_enable`、`fan1_target`（类型表 `hwmon.hpp:10-45`）。瞬态错误（EIO/ETIMEDOUT/ENXIO/…）自动重试（`hwmonio.cpp:62-114`）。udev 规则 `70-hwmon.rules:1-2` 按 `SUBSYSTEM=="hwmon"` 触发 `start_hwmon.sh`，服务 `xyz.openbmc_project.Hwmon@.service` 读 `/etc/default/obmc/hwmon/%I.conf`（配置是环境变量键值，不是 JSON）。

> 实测中的 `pwmN` 来自 I2C 风扇控制器（如 max31785）的 hwmon 属性，**不是** `/sys/class/pwm` 的内核 PWM 子系统；本构建 `CONFIG_PWM` 未开。

**路径 B：直接 `/dev/i2c-N` ioctl。** `dbus-sensors-src/src/mcu/MCUTempSensor.cpp:115-150`：`open("/dev/i2c-N")` → `I2C_SLAVE_FORCE` → `I2C_FUNCS` → `i2c_smbus_read_word_data()`。内核开关 `CONFIG_I2C_CHARDEV=y`（`aspeed-g6/defconfig:157`）。设备也可由用户态动态实例化：向 `/sys/bus/i2c/devices/i2c-N/new_device` 写 `"driver addr"`（`DeviceMgmt.cpp:121-130`），这正是实测里 `7-0050..53` 这类地址的来源之一。

FRU EEPROM（0x50）走 sysfs：`of-name-to-eeprom.sh:3-5` 用 `grep -xl $OF_NAME /sys/bus/i2c/devices/*/of_node/name` 找到 `.../eeprom`，交给 `phosphor-read-eeprom` / `fru-device`（`entity-manager_git.bb:22,35,55`）。

### 5.2 SPI-NOR / MTD：镜像就是分区内容

64MB 布局由 `image_types_phosphor.bbclass:54-72` 定义（KB 单位）：u-boot@0、env@896、kernel@1024、rofs@10240、rwfs@43008；`:288-335` 用 `dd seek=` 依次拼接。initrd 脚本 `obmc-init.sh:27-32` 按 `/sys/class/mtd/*/name` 把分区名映射到 mtdN，`:183-187` 挂 rofs/rwfs。升级时 `flashcp -v <image> /dev/mtdN`（`obmc-update.sh:232-234`）。独立 64MB `pnor` flash 来自另一个 MT25 器件，供 host firmware 使用（`check_pnor_format.sh:11-15`）。

### 5.3 KCS / BT / eSPI

BMC 侧 KCS/BT 控制器在内核：`CONFIG_ASPEED_KCS_IPMI_BMC` / `CONFIG_IPMI_KCS_BMC_CDEV_IPMI` / `CONFIG_ASPEED_BT_IPMI_BMC=y`（`aspeed-g6/defconfig:150-153`），产生 `/dev/ipmi-kcsN`。`kcsbridge`（配方名 `phosphor-ipmi-kcs`，SRC URI 是 `kcsbridge.git`，`KCS_DEVICE ?= "ipmi-kcs3"`）读该 cdev 并通过 D-Bus 信号交给 host-ipmid。通道配置在 `phosphor-ipmi-config/channel_config.json:1-12`（通道 0=Ipmb，1=eth0/lan）。

eSPI 在其他平台有配置片段（`system1.cfg:1`、`transformers.cfg:305`），但本 evb-ast2600 的 defconfig 无 `CONFIG_ASPEED_ESPI`，**本构建未启用**。

### 5.4 PLDM / MCTP：两个不同的头，别混

**PLDM PDU 头只有 3 字节：**

```c
// libpldm-src/include/libpldm/base.h:190-211
struct pldm_msg_hdr {
    uint8_t instance_id:5; uint8_t reserved:1; uint8_t datagram:1; uint8_t request:1;
    uint8_t type:6;        uint8_t header_ver:2;
    uint8_t command;
} __attribute__((packed));
```

Base 命令码 `SetTID=0x01 / GetTID=0x02 / GetPLDMVersion=0x03 / GetPLDMTypes=0x04`（`base.h:37-44`）；GetDateTime 属 BIOS 类型 0x0c（`bios.h:44`）。编码示例 `encode_get_tid_req()`（`src/dsp/base.c:416-428`），应答解码 `decode_get_date_time_resp()`（`src/dsp/bios.c:63-94`）。

**MCTP 的头/尾（EID、SOM/EOM、seq、tag、CRC）属于 `openbmc/libmctp`**，本目录的 `libmctp-src` 实际是 CodeConstruct 的用户态工具仓（`mctpd`/`mctp`，提供 `AF_MCTP=45`、`sockaddr_mctp`，`src/mctp.h:25-58`）。MCTP 线格式源码未固化；配方证据在 `libmctp_git.bb:3,17,20-22`，内核 `df-mctp` 开关在 `mctp.cfg:1-5`，`evb-ast2600.conf:24` 引入了 `mctp.inc`。

PLDM over MCTP 的对接点：PLDM demux 连 abstract UNIX socket `\0mctp-mux`，只写 1 字节 msg type=1 注册（`mctp-demux.c:51-65`）；收包前缀 `[eid][msg_type]`，校验 type 后按 `tid_eid_map` 映射 TID（`:129-196`）。I2C 总线通过 `/sys/bus/i2c/devices/i2c-N/net/<ifname>` 暴露为 MCTP 接口（`dbus-sensors-src/src/mctp/MCTPEndpoint.cpp:530-543`）。本 QEMU 构建**未启用 PLDM**（无 `pldm.inc`、无 `xyz.openbmc_project.PLDM.service`），MCTP 内核配置开但无用户态 mctpd 运行。

---

## 6. 协议速查：一次调用在 wire 上长什么样

| 协议 | destination | path | interface/member | signature | 实参示例 |
|---|---|---|---|---|---|
| D-Bus ObjectMapper | `xyz.openbmc_project.ObjectMapper` | `/xyz/openbmc_project/object_mapper` | `GetSubTreePaths` | `sias → as` | `("/xyz/openbmc_project/inventory", 0, chassisIfaces)`（`bmcweb-src/src/dbus_utility.cpp:116-118`） |
| D-Bus Properties | 由 mapper 返回 | 传感器对象路径 | `GetAll` | `s → a{sv}` | `("xyz.openbmc_project.Sensor.Value")`（`sdbusplus-src/include/sdbusplus/asio/property.hpp:20-25`） |
| D-Bus 信号 match | — | `path_namespace=/xyz/...` | `PropertiesChanged` | `sa{sv}as` 过滤 `arg0=接口名`（`match.hpp:157-164`） |
| Redfish GET | HTTPS :443 | `/redfish/v1/Systems/0` | `GET` | `OData-Version: 4.0` | 头里带 `If-None-Match` 可触发 304 |
| IPMI session | UDP :623 | — | payload 0x00/0x10/0x12.. | RMCP 4B + session 头 | netfn 0x00/cmd 0x02/data 0x00 = Power Off |
| IPMI→host 桥 | D-Bus | `/xyz/openbmc_project/Ipmi` | `Ipmi.Server.execute` | `nnay` | `netFn, lun, cmd, data, options`（`command_table.cpp:101-103`） |
| SOL | abstract UNIX | `\0obmc-console.default` | — | 裸字节流 | 序号/确认由 SOL payload 层包（`sol_cmds.cpp:17-71`） |
| KVM | TCP 127.0.0.1:5900 | — | RFB | WS 二进制帧透传 | bmcweb 不解析 RFB 消息 |

---

## 7. 本构建启用矩阵

| 协议 | 代码支持 | evb-ast2600 + QEMU 实测 |
|---|---|---|
| HTTPS / Redfish / WebUI | 完整 | ✅ 80/443，bmcweb active |
| IPMI LAN (RMCP+) | 完整 | ✅ 代码与 socket 就位 |
| IPMI KCS / BT | 内核 + kcsbridge | ⚠️ 内核启用，KCS 会话未实测 |
| SOL / obmc-console | 完整 | ✅ 抽象 socket 可用（SOL 依赖 console server） |
| RFB / KVM | 完整（libvncserver） | ⚠️ `/dev/video0` 在，但 ikvm 未自动启动、无 `/dev/hidg*` |
| D-Bus / ObjectMapper | 完整 | ✅ 已在 QEMU 上用 `busctl` 验证 |
| SNMP trap | 完整（需 distro feature） | ⚠️ 未在本镜像验证 |
| DHCP/DNS/NTP | 完整（systemd-networkd/timesyncd） | ✅ eth0 10.0.2.15/24 |
| I2C / hwmon | 完整 | ✅ i2c-0..15、7-0050..53、hwmon0 |
| SPI-NOR / MTD | 完整 | ✅ 5 个分区 + 独立 pnor |
| eSPI | 其他平台片段 | ❌ 本构建未启用 |
| MCTP | df-mctp 内核开 | ⚠️ 无用户态 mctpd |
| PLDM | libpldm 编解码完整 | ❌ 未启用 |

---

## 8. 阅读建议

1. 想理解"Web 点一下按钮怎么变成硬件动作"：先读 §2.1（Redfish GET/Reset）→ §3.3（ObjectMapper）→ 已有笔记 `openbmc-power-sourcecode.md`（`RequestedHostTransition`）。
2. 想理解"传统运维工具为什么还能用"：读 §2.2（RMCP+/RAKP/handlerMap）→ §2.4（SOL/console）。
3. 想排查"为什么传感器值不更新"：读 §5.1（hwmon sysfs / i2c ioctl）→ §3.4（PropertiesChanged match）→ 已有笔记 `openbmc-fan-sensor-dbus.md`。
4. 想做新平台 bring-up：读 §5.2/5.3（MTD 布局、KCS/eSPI 内核开关）→ 已有笔记 `openbmc-embedded-stack.md`。

> 下一步如果要继续深入，建议按 `openbmc-module-priority.md` 进入 P1（网络/时间/用户/设置），或把 `openbmc/libmctp` 线格式源码也复制进 `openbmc-sources/` 补齐 MCTP 包结构分析。
