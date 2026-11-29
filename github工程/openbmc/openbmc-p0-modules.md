# OpenBMC P0 模块完整解析（结合源码）

> 整理时间：2026-11-30。对应 `openbmc-module-priority.md` 中的 P0 四组模块：日志/dump、Redfish/IPMI、串口/KVM。
>
> 源码来源：从 VM（`shenxing@192.168.64.3`）的 Yocto git2 缓存按配方 `SRCREV` 导出，已固化到 `~/Desktop/Projects/openbmc-sources/`。下文所有 `file:line` 均对应这些具体 commit，不是 master 最新代码。

---

## 0. 源码版本清单

| 本地目录 | 上游仓库 | 配方 commit | 文件数 | 配方来源 |
|---|---|---|---:|---|
| `logging-src` | `phosphor-logging` | `508a09f120857b76896c50df00a38d5d71f30190` | 336 | `meta-phosphor/recipes-phosphor/logging/phosphor-logging_git.bb:23` |
| `debug-collector-src` | `phosphor-debug-collector` | `5b251e05d76f36bdef03cc7539330da22242df8a` | 138 | `recipes-phosphor/dump/phosphor-debug-collector.inc:5` |
| `bmcweb-src` | `bmcweb` | `8bd54f0c2f16ba6f5137a047013e5a785b06ccbc` | 1127 | `recipes-phosphor/interfaces/bmcweb_git.bb:17` |
| `webui-vue-src` | `webui-vue` | `50e92abc421665c1d7aac2d05a7dc38d6c86ade3` | 382 | `recipes-phosphor/webui/webui-vue_git.bb:11` |
| `host-ipmid-src` | `phosphor-host-ipmid` | `2ee4dab8844a4483cd9c8715475a24e85f76051a` | 171 | `recipes-phosphor/ipmi/phosphor-ipmi-host.inc:5` |
| `net-ipmid-src` | `phosphor-net-ipmid` | `1d6c85f05a33ca91e8efabdb53b47fbb27b0eb27` | 68 | `recipes-phosphor/ipmi/phosphor-ipmi-net_git.bb:20` |
| `obmc-console-src` | `obmc-console` | `70e58bb7fb2b7c9bfb5d3657e9eb43495e5577a0` | 64 | `recipes-phosphor/console/obmc-console_git.bb:11` |
| `obmc-ikvm-src` | `obmc-ikvm` | `cbf5e99d4f961fa758e5a927251d661e81738363` | 28 | `recipes-graphics/obmc-ikvm/obmc-ikvm_git.bb:6` |

> 注意仓库名与配方名的差异：配方 `phosphor-ipmi-host` / `phosphor-ipmi-net` 分别对应上游 `phosphor-host-ipmid` / `phosphor-net-ipmid`。

---

## 1. P0-A：日志与故障采集

### 1.1 `phosphor-logging`：职责与 D-Bus 标识

**职责**：结构化日志 API（`lg2`、`elog`）、事件日志 Entry 服务、错误元数据/callout 关联、Entry 持久化、远程 syslog 配置。

构建产物（`logging-src/meson.build:186-233`）：

- `phosphor-log-manager`：主守护进程
- `log-create` / `log-resolve`：命令行工具
- `phosphor-rsyslog-conf`：生成 rsyslog 客户端配置
- `libphosphor_logging.so`：供其它组件调用的结构化日志库

D-Bus 标识（`logging-src/constants.hpp:7-15`）：

- Service：`xyz.openbmc_project.Logging`
- Root object：`/xyz/openbmc_project/logging`
- Entry：`/xyz/openbmc_project/logging/entry/<id>`
- Internal manager：`/xyz/openbmc_project/logging/internal/manager`
- Interface：`xyz.openbmc_project.Logging.Create`、`Logging.Entry`、`Collection.DeleteAll`

启动流程（`logging-src/log_manager_main.cpp:27-66`）：

```cpp
auto bus = sdbusplus::bus::new_default();
auto event = sdeventplus::Event::get_default();
bus.attach_event(event.get(), SD_EVENT_PRIORITY_NORMAL);
sdbusplus::server::manager_t objManager(bus, OBJ_LOGGING);
phosphor::logging::internal::Manager iMgr(bus, OBJ_INTERNAL);
phosphor::logging::Manager mgr(bus, OBJ_LOGGING, iMgr);
std::filesystem::create_directories(phosphor::logging::paths::error());
std::filesystem::create_directories(phosphor::logging::paths::error_json());
// :49 iMgr.restore();  :64 bus.request_name(BUSNAME_LOGGING);  :66 event.loop()
```

### 1.2 Create 方法：从调用到 Entry 落盘

接口入口（`logging-src/log_manager.hpp:536-541`）：

```cpp
auto create(std::string message, Severity severity,
            std::map<std::string, std::string> additionalData)
    -> sdbusplus::object_path override
{
    return manager.create(message, severity, additionalData);
}
```

真正实现在 `logging-src/log_manager.cpp:852-880`，核心落库在 `createEntry()`（`:224-327`）。参数来自 `README.md:243-257`：`Message`、`Severity`、`AdditionalData`；带 FFDC 的变体多一个 `FFDCEntries`。

`lg2::commit` 是组件侧最常见的调用者（`logging-src/lib/lg2_commit.cpp:150-164`）：

```cpp
auto m = b.new_method_call(Create::default_service, Create::instance_path,
                          Create::interface, "Create");
m.append(t.name(), details::severity_from_syslog(severity),
         details::data_from_json(t));
auto reply = b.call(m);
return reply.unpack<sdbusplus::object_path>();
```

Entry 的双写持久化（`logging-src/log_manager.cpp:298-311`）：

```cpp
auto e = std::make_unique<Entry>(
    busLog, objPath, entryId, ms, errLvl, std::move(errMsg),
    std::move(additionalData), std::move(objects), fwVersion,
    getEntrySerializePath(entryId), *this, std::move(eventExtensions));
if constexpr (PERSIST_CEREAL) { serialize(*e); }
serializeJSON(*e);
e->emit_object_added();
```

落点（`logging-src/paths.cpp:7-15`、`elog_serialize.hpp:17-27`）：

- 二进制 cereal：`/var/lib/phosphor-logging/errors/<id>`
- JSON：`/var/lib/phosphor-logging/errors-json/<id>.json`

JSON 字段包含 `id / severity / timestamp / message / additionalData / associations / resolved / eventId / resolution`（`elog_serialize.cpp:152-188`）。启动时 `iMgr.restore()` 优先读 JSON、回退 cereal（`log_manager.cpp:708-802`）。

### 1.3 journald、rsyslog、metadata 与 callout

- **journald**：既是结构化日志后端（`lib/sdjournal.cpp:16-24` 调 `sd_journal_send`），也是传统 `elog()` 的 metadata 传递通道——组件把 metadata 写 journal，daemon 按 `TRANSACTION_ID` 倒序读取（`log_manager.cpp:130-220`）。`lg2::commit` 会把整个事件 JSON 写成 `OPENBMC_MESSAGE_ID=` 字段（`lib/lg2_commit.cpp:140-141`）。
- **SEL**：本仓库**不含** `phosphor-sel-logger` 源码。SEL 由独立仓依据 journal 结构化字段 / Logging.Entry 生成；本仓库提供的是接入钩子——`docs/structured-logging.md:14-18` 说明 SEL 可用 journal 结构化事件实现，`README.md:52-56` 说明 Entry 会被转换为 Redfish 和 IPMI event log。
- **callout**：metadata YAML 中 `process: true` 的字段经 `processMetadata()`（`log_manager.cpp:527-546`）分发；`elog_meta.cpp:11-52` 把 `CALLOUT_DEVICE_PATH` 转成指向 `/xyz/openbmc_project/inventory/...` 的 `callout/fault` association。带 callout 且开启 QuiesceOnError 时会阻止上电（`log_manager.cpp:313-317,371-378`）。
- **Resolution 的纠正**：它不是 metadata YAML 自动生成的，只是 Entry 的可写属性，由下游（bmcweb/Redfish 或人工）通过 D-Bus 写回并触发 `persist()`（`elog_entry.cpp:114-125`）。
- **rsyslog**：`phosphor-rsyslog-conf` 暴露 `xyz.openbmc_project.Syslog.Config`，产出 `/etc/rsyslog.d/server.conf`，形如 `*.* @@<host>:<port>`，随后重启 rsyslog（`phosphor-rsyslog-config/server-conf.cpp:222-250`）。

### 1.4 `phosphor-debug-collector`：进程拆解

配方期望的二进制见 `recipes-phosphor/dump/phosphor-debug-collector_git.bb:85-94`，但本 commit 的实际产物（`debug-collector-src/meson.build:284-329,358-391`）是：

| 进程 | 职责 | 关键源文件 |
|---|---|---|
| `phosphor-dump-manager` | 实现 `Dump.Create.CreateDump`，管理 Entry、quota/rotation、offload、inotify | `dump_manager_main.cpp:18-111`、`dump_manager_bmc.cpp` |
| `phosphor-dump-monitor` | inotify 监视 `/var/lib/systemd/coredump/core.*`，发现后 `CreateDump(DumpType=ApplicationCored, FilePath=...)` | `core_manager_main.cpp:11-42`、`core_manager.cpp:20-102` |
| `phosphor-ramoops-monitor` | oneshot，检查 pstore `dmesg-ramoops-*`，先报 error log 再建 `Ramoops` dump | `ramoops_manager_main.cpp:7-19`、`ramoops_manager.cpp:24-130` |
| `dreport` | shell 脚本，按 dump type 跑 `pl_<type>.d` 插件采集并 tar 压缩 | `tools/dreport.d/dreport:88-133,223-272` |

**重要纠正**：本 commit **没有**独立的 `phosphor-offload-handler` 可执行文件；配方 `FILES` 里虽列了它，但 offload 逻辑已编入 dump-manager（`dump_offload.cpp:24,138-233`），由 Entry 的 `InitiateOffload(uri)` 触发。

D-Bus 标识（`debug-collector-src/meson.options:11-44`）：

- Service：`xyz.openbmc_project.Dump.Manager`
- Root：`/xyz/openbmc_project/dump`
- BMC manager：`/xyz/openbmc_project/dump/bmc`
- Entry：`/xyz/openbmc_project/dump/bmc/entry/<id>`
- Interface：`xyz.openbmc_project.Dump.Create`（方法 `CreateDump`）、Entry 的 `Delete` / `InitiateOffload(uri)` / `GetFileHandle()`

### 1.5 dump 触发条件（纠正 watchdog 说法）

本仓库内**没有** watchdog 超时触发代码（全仓无 watchdog 关键字）。实际可见的触发源只有四类：

1. **手动 / 外部调用** `CreateDump`（`dump_manager_bmc.cpp:36-109`），参数支持 `FilePath`、`DumpType`、`ErrorType`、originator。
2. **error log 匹配 YAML**：`elog::Watch` 订阅 `/xyz/openbmc_project/logging` 的 `InterfacesAdded`（`elog_watch.cpp:34-55`），取 Entry 的 `Message` 与 `errors_watch.yaml` 生成的 `errorMap` 匹配（`:92-118`），命中后以 `DumpType=ErrorLog` + `FilePath=<elog path>` 调用 `createDump`（`:120-141`）。用 `/var/lib/phosphor-debug-collector/elogid` 去重，避免 restore 时重复触发。
3. **core 文件**：`phosphor-dump-monitor` inotify 到 coredump 文件。
4. **ramoops / pstore**：`phosphor-ramoops-monitor` 检查到内核崩溃日志。

> 因此 watchdog 若触发 dump，必然是外部组件（如 `phosphor-watchdog` / state manager）经 ObjectMapper 调 `Dump.Create.CreateDump`，不是本仓库内部逻辑。

### 1.6 压缩、quota、下载

- **采集**：`captureDump()` fork 后 `execl("/usr/bin/dreport", ...)`（`dump_manager_bmc.cpp:111-127`）。
- **落点**：`/var/lib/phosphor-debug-collector/dumps/<id>/obmcdump_<id>_<epoch>.tar.<ext>`（路径定义 `meson.options:46-51`，命名 `tools/dreport.d/dreport:183-185`）。
- **压缩**：`xz|gzip|zstd`，默认 xz（`meson.options:180-186`），分派在 `tools/dreport.d/include.d/functions:17-33`。
- **quota**：`getAllowedSize()` 用 `BMC_DUMP_TOTAL_SIZE=1024KB`、`MAX=200KB`、`MIN_SPACE=20KB`（`dump_manager_bmc.cpp:323-373`、`meson.options:60-79`）。仅当 `dump-rotate-config` 打开（默认 disabled）才删除最老 dump，否则抛 `QuotaExceeded`。
- **下载**：bmcweb 通过 Entry 的 `GetFileHandle()` 拿 O_RDONLY fd 流式读取（`dump_entry.cpp:29-57`）；另一路 `InitiateOffload(uri)` 建 AF_UNIX socket 写文件（`dump_offload.cpp:138-233`）。

### 1.7 完整链路（带 file:line）

1. 组件调 `lg2::commit` / `report<Error>()` → `lib/lg2_commit.cpp:128-165`，同时写 journal `OPENBMC_MESSAGE_ID=`（`:140-141`）。
2. D-Bus `xyz.openbmc_project.Logging.Create.Create` → `log_manager.hpp:536-541` → `log_manager.cpp:852-880`。
3. `createEntry()` 分配 id、构造 `/xyz/openbmc_project/logging/entry/<id>`、处理 callout、cereal+JSON 双写 → `log_manager.cpp:273-311`。
4. Logging 发出 `InterfacesAdded` → `debug-collector-src/elog_watch.cpp:34-45,57-66` 收到。
5. 按 `errors_watch.yaml` 匹配 `Message` → `elog_watch.cpp:92-141`，调用 `mgr.Mgr::createDump(params)`。
6. `captureDump()` → fork/exec `dreport` → `dump_manager_bmc.cpp:111-127`。
7. dreport 插件采集 + tar 压缩 → `tools/dreport.d/dreport:223-272`、`include.d/functions:17-55`。
8. inotify `IN_CLOSE_WRITE` → 更新 Entry 状态/大小 → `dump_manager_bmc.cpp:174-236`。
9. bmcweb 经 `GetFileHandle()` 下载 → `dump_entry.cpp:29-57`。

配套图：`p0-event-dump-chain.svg`。

---

## 2. P0-B：Redfish / WebUI 管理入口

### 2.1 bmcweb 架构与启动

启动链：`main()` → `runCLI()` → `runWebserver()` → `App::run()` → `Server::run()` → `io.run()`。

- `bmcweb-src/src/webserver_main.cpp:6`
- `src/webserver_cli.cpp:93,117-121`
- `src/webserver_run.cpp:51-145`：核心装配

```cpp
boost::asio::io_context& io = getIoContext();
App app;
auto systemBus = std::make_shared<sdbusplus::asio::connection>(io);
crow::connections::systemBus = systemBus.get();
persistent_data::getConfig();
if constexpr (BMCWEB_STATIC_HOSTING) crow::webassets::requestRoutes(app);
if constexpr (BMCWEB_KVM)            crow::obmc_kvm::requestRoutes(app);
if constexpr (BMCWEB_REDFISH)        redfish::RedfishService::getInstance(app);
crow::login_routes::requestRoutes(app);
app.run();
io.run();
```

- 传输层：`http/http_server.hpp:38-175`，Boost.Beast + OpenSSL，TLS context 来自 `src/ssl_key_handler.cpp`，支持 SIGHUP 热重载（`:100-105`）。
- socket activation：`http/app.hpp:114-184` 用 `sd_listen_fds_with_names()` 解析 `bmcweb_443_https_auth` 这类名字。
- 异步模型：单 `io_context`，所有后端访问用 `sdbusplus::asio::async_method_call`；`bmcweb::AsyncResp`（`include/async_resp.hpp`）等所有并行回调完成后统一回 JSON。

### 2.2 路由、权限与认证

- 路由宏 `BMCWEB_ROUTE(app, url)`：`http/app.hpp:30-32`；Trie 匹配与 `validatePrivilege()` 在 `http/routing.hpp:52-106,161-180,298-359`。
- 总注册点：`redfish-core/src/redfish.cpp:74-248`，集中调用所有 `requestRoutesXxx(app)`。
- 认证优先级（`include/authentication.hpp:255-310`）：mutual TLS → `X-Auth-Token` → Cookie → `Token ` → Basic。
- PAM 本体（`include/pam_authenticate.hpp:127-173`）：

```cpp
int retval = pam_start("webserver", userStr.c_str(), &localConversation, &localAuthHandle);
retval = pam_authenticate(localAuthHandle, PAM_SILENT | PAM_DISALLOW_NULL_AUTHTOK);
retval = pam_acct_mgmt(localAuthHandle, PAM_DISALLOW_NULL_AUTHTOK);
```

- Session POST：`redfish-core/lib/redfish_sessions.hpp:230-288`，`pamAuthenticateUser()` 成功后 `generateUserSession()`。
- Cookie 下发（`include/cookies.hpp:13-22`）：`XSRF-TOKEN` + `BMCWEB-SESSION`（HttpOnly, Secure, SameSite=Strict）。非 GET 请求校验 `X-XSRF-TOKEN`（`authentication.hpp:172-194`）。
- 权限来自 `phosphor-user-manager`：`include/dbus_privileges.hpp:175-205` 每次请求调 `User.Manager.GetUserInfo` 拿 `Privilege` 字段。

### 2.3 GET 链路：`/redfish/v1/Systems/0`

| 步骤 | file:line | 动作 |
|---|---|---|
| 1 | `redfish-core/lib/systems.hpp:3619-3622` | `BMCWEB_ROUTE(...).methods(GET)(handleComputerSystemGet)` |
| 2 | `systems.hpp:3212-3245` | `setUpRedfishRoute()` → `getComputerSystemIndex()` |
| 3 | `systems.hpp:3073-3210` | 写 `@odata.type`/`Name`/`Actions`，并发起多个异步查询 |
| 4 | `systems.hpp:430-444` | `GetSubTree("/xyz/openbmc_project/inventory", 0, {Asset,Cpu,Dimm,...})` |
| 5 | `src/dbus_utility.cpp:78-91` | `async_method_call(..., ObjectMapper, "GetSubTree", ...)` |
| 6 | `systems.hpp:341-421` | 按 interface 遍历 subtree |
| 7 | `systems.hpp:390-409` | `getAllProperties(..., "xyz.openbmc_project.Inventory.Decorator.Asset", cb)` |
| 8 | `src/dbus_utility.cpp:45-53` | `sdbusplus::asio::getAllProperties(...)` → `org.freedesktop.DBus.Properties.GetAll` |

Thermal 路径类似：`redfish-core/lib/thermal.hpp:30-48` → `sensors.hpp:1875-1897` → `sensors.hpp:268-330` 在 `/xyz/openbmc_project/sensors` 上 `getSubTree(path, 2, {"xyz.openbmc_project.Sensor.Value"})`。这正是前面 fan/sensor 笔记里 D-Bus 链路的 Web 侧入口。

### 2.4 POST 链路：Reset → D-Bus 属性

`systems.hpp:2890-2958` 把 Redfish `ResetType` 映射到 D-Bus 枚举：

```text
On/ForceOn        → State.Host.Transition.On                 (host)
ForceOff          → State.Chassis.Transition.Off             (chassis)
ForceRestart      → State.Host.Transition.ForceWarmReboot    (host)
GracefulShutdown  → State.Host.Transition.Off
GracefulRestart   → State.Host.Transition.GracefulWarmReboot
PowerCycle        → State.Host.Transition.Reboot
Nmi               → doNMI() D-Bus method
```

`systems.hpp:2940-2957` 真正写属性：

```cpp
if (hostCommand)
    setDbusProperty(asyncResp, "Reset", hostStateService, hostStateObj,
        "xyz.openbmc_project.State.Host", "RequestedHostTransition", command);
else
    setDbusProperty(asyncResp, "Reset", chassisStateService, chassisStateObj,
        "xyz.openbmc_project.State.Chassis", "RequestedPowerTransition", command);
```

底层 `redfish-core/include/utils/dbus_utils.hpp:64-72` 调 `sdbusplus::asio::setProperty(...)`。这与 `openbmc-power-sourcecode.md` 里 state-manager 消费 `RequestedHostTransition` / `RequestedPowerTransition` 的代码完全对接。

### 2.5 静态资源与 KVM

- `include/webassets.hpp:68` 根路径是 `/usr/share/www/`（不是字面 `/www` 前缀）；`:168-233` 递归扫描并注册为根 URL 动态路由，支持 `.gz`/`.zstd` 预压缩和 etag。
- Yocto 的 `webui-vue_git.bb:48-54` 把 `dist/` 安装到 `/usr/share/www/`。
- KVM：`features/kvm/kvm_websocket.hpp:183-211` 注册 `/kvm/0/`（权限 `ConfigureComponents/ConfigureManager`，`maxSessions=4`）；`:32-54` 连本机 `127.0.0.1:5900`，做 WebSocket ↔ TCP 的 RFB 裸字节透传。
- `vm-websocket` 是另一条通路：`features/virtual_media/vm_websocket.hpp:57-61` 启 `/usr/bin/nbd-proxy` 提供虚拟光驱，与 ikvm 的 RFB 无关。

### 2.6 webui-vue

- 入口 `src/main.js:82-159`；路由 `src/router/routes.js`、`router/index.js`（hash history + 鉴权守卫）。
- 构建：`package.json:10` `"build": "vite build"`，`vite.config.js:325-347` 只改产物文件名（`js/app.[hash].js`），不改 outDir。
- 唯一 axios 封装 `src/store/api.js:12-34`：

```js
Axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest';
const axiosInstance = Axios.create({ withCredentials: true });
const api = setupCache(axiosInstance, {
  methods: ['get'], etag: true, ttl: 0,
  storage: buildWebStorage(localStorage, 'webui-vue-cache:'),
});
```

`X-Requested-With` 触发 bmcweb 下发 cookie；401 自动登出、403 跳改密码。`src/views/Login/Login.vue` 通过 `AuthenticanStore.js:71-90` POST `/redfish/v1/SessionService/Sessions`。

---

## 3. P0-C：IPMI 命令面（host-ipmid + net-ipmid）

### 3.1 分工与共享

| 层面 | host-ipmid（`phosphor-host-ipmid`） | net-ipmid（`phosphor-net-ipmid`） |
|---|---|---|
|  transports | 内部按 KCS 处理；serial bridge 按编译选项启用（`transport/meson.build:1-3`） | UDP 623 / RMCP+，socket activation |
| systemd | `phosphor-ipmi-host.service` | `phosphor-ipmi-net@.service` + `phosphor-ipmi-net@.socket`（`ListenDatagram=623`） |
| D-Bus 名 | `xyz.openbmc_project.Ipmi.Host` | `xyz.openbmc_project.Ipmi.Channel.<channel>` |
| 共享库 | 产出 `libipmid.so`、`libipmi20.so`、`libusercmds.so`、`libsysintfcmds.so`、`libuserlayer.so`、`libchannellayer.so` | 链接期依赖 `libipmid`/`libuserlayer`/`libchannellayer`（`net-ipmid-src/meson.build:25-27`） |

**关键点**：net-ipmid 不直接 `dlopen` host 的 provider，而是把非本地命令通过 D-Bus 转给 host-ipmid 的同一套 handler（`net-ipmid-src/command_table.cpp:101-103`）：

```cpp
"xyz.openbmc_project.Ipmi.Host", "/xyz/openbmc_project/Ipmi",
"xyz.openbmc_project.Ipmi.Server", "execute", netFn, lun, cmd,
commandData, options);
```

host 侧注册端点是 `host-ipmid-src/ipmid-new.cpp:898-904`：

```cpp
sdbusp->request_name("xyz.openbmc_project.Ipmi.Host");
auto server = sdbusplus::asio::object_server(sdbusp);
auto iface = server.add_interface("/xyz/openbmc_project/Ipmi",
                                  "xyz.openbmc_project.Ipmi.Server");
iface->register_method("execute", ipmi::executionEntry);
iface->initialize();
```

所以 KCS、BT、serial、LAN 四条物理通路最终汇合到同一个 `handlerMap`。

### 3.2 host-ipmid 内部机制

- 主程序 `ipmid-new.cpp:830-917`：系统总线 → `loadProviders()` → `request_name` → 注册 `execute` → `io->run()`。
- Handler 注册：`include/ipmid/handler.hpp:574-580` 的 `ipmi::registerHandler(prio, netFn, cmd, priv, callback)`；写入 `handlerMap`（key=`(netFn<<8)|cmd`），见 `ipmid-new.cpp:103-159`。
- provider 用 `__attribute__((constructor))` 在 `dlopen` 时自动注册；例如 `chassishandler.cpp:2575-2578`：

```cpp
ipmi::registerHandler(ipmi::prioOpenBmcBase, ipmi::netFnChassis,
                      ipmi::chassis::cmdChassisControl,
                      ipmi::Privilege::Operator, ipmiChassisControl);
```

- provider 加载：`ipmid-new.cpp:611-687` 遍历 `/usr/lib/ipmid-providers/`，`dlopen(RTLD_NOW)`；OEM 库用 `prioOemBase` 可覆盖 base handler。
- allowlist：`host-ipmid-whitelist.conf:1-11` 经 `generate_whitelist.sh` 生成 `libwhitelist.so`；`whitelist-filter.cpp:224-247` 对 system interface 且 RestrictionMode=Allowlist 的请求做 `std::binary_search`，未命中返回 `ccInsufficientPrivilege`。

### 3.3 net-ipmid 内部机制

- 端口 623：`sd_event_loop.hpp:19`；`-p` 覆盖（`main.cpp:78-79`）。
- socket activation：`sd_event_loop.cpp:162-181` 用 `sd_listen_fds(0)`，无 systemd fd 时自建并 bind（`:186-192`），`SO_BINDTODEVICE`（`:203-215`）。
- 收包：`sd_event_loop.cpp:20-48` → `message_handler.cpp:20-39` `unflatten` → `:86-141` `executeCommand`。
- channel：`main.cpp:54-71` `setInterfaceIndex()` + `:97 ipmiChannelInit()` + `:103 session::Manager::managerInit()`。
- RMCP ping / ASF：开关 `meson.build:16-18`，识别与 PONG 在 `message_parsers.cpp:36-43,417-464`。
- 认证：RAKP2 取口令在 `command/rakp12.cpp:229-257`，口令来自 host 的 `libuserlayer`（`user_layer.cpp:36-39`），PAM 在 `user_mgmt.cpp:503-590`（`pam_start("passwd")`）。
- 本地只保留会话建立/RAKP/SOL/少量 App 命令（`comm_module.cpp:18-69`、`sol_module.cpp`），其余转发 host。

### 3.4 命令链一：Chassis Power Off

**编号纠正**：代码中 `netFnChassis = 0x00`（`include/ipmid/api-types.hpp:347`），`cmdChassisControl = 0x02`（`:169`），数据字节 `cmdPowerOff = 0x02`（`chassishandler.cpp:1455`）。所以原始报文是 `netfn 0x00 / cmd 0x02 / data 0x02`；`0x02` 作为 netfn 是 Bridge，不是 Chassis。

| # | file:line | 动作 |
|---|---|---|
| 1 | `net-ipmid-src/sd_event_loop.cpp:20-29` | UDP 623 收包 |
| 2 | `net-ipmid-src/message_handler.cpp:36,86-104,106-141` | unflatten → executeCommand |
| 3 | `net-ipmid-src/command_table.cpp:38-78,101-103` | 本地无此命令 → 校验 active session → D-Bus `execute(0,lun,2,{2},options)` |
| 4 | `host-ipmid-src/ipmid-new.cpp:898-904` | `xyz.openbmc_project.Ipmi.Server.execute` 端点 |
| 5 | `host-ipmid-src/ipmid-new.cpp:492-589` | `executionEntry` 重建 Context/Request |
| 6 | `host-ipmid-src/ipmid-new.cpp:241-291,332-344` | filter → 权限 → `handlerMap[(0<<8)|2]` |
| 7 | `host-ipmid-src/chassishandler.cpp:2575-2578` | 注册 `ipmiChassisControl` |
| 8 | `host-ipmid-src/chassishandler.cpp:1446-1458` | `case cmdPowerOff` → `State::Chassis::Transition::Off` |
| 9 | `host-ipmid-src/chassishandler.cpp:911-941` | `setDbusProperty(... "RequestedPowerTransition", "Off")` |

### 3.5 命令链二：Get Sensor Reading

`netFnSensor = 0x04`（`api-types.hpp:349`）、`cmdGetSensorReading = 0x2D`（`:210`）。前 6 步与上面相同，之后：

- 静态 SDR：`sensorhandler.cpp:1617-1620` 注册 `ipmiSensorGetSensorReading`，查 `sensors` 表（`:558-642`）。
- 动态 SDR：`dbus-sdr/sensorcommands.cpp:2831-2834` 注册，`:906-921,970-985` 从 D-Bus 读值：

```cpp
auto sensorObject = sensorMap.find(SensorValue::interface);
if (sensorObject == sensorMap.end() ||
    sensorObject->second.find(SensorValue::property_names::value) ==
        sensorObject->second.end())
{
    return ipmi::responseResponseError();
}
auto& valueVariant = sensorObject->second[SensorValue::property_names::value];
double reading = std::visit(VariantToDoubleVisitor(), valueVariant);
```

- 换算：`sensordatahandler.hpp:219-266` 读 `Sensor.Value` 并按 scale/exponent 转换。
- `Sensor.Value` 的生产者正是已分析的 `dbus-sensors` / `phosphor-hwmon`。IPMI 与 Redfish 在这里读的是同一份 D-Bus 数据。

### 3.6 与日志/状态的联动

- 结构化日志 `lg2` 贯穿四层：net 收包错（`message_handler.cpp:31`）、转发超时（`command_table.cpp:132-136`）、host channel 判定失败（`ipmid-new.cpp:514-518`）、状态切换失败（`chassishandler.cpp:897-900`）。
- 错误事件：`settings.cpp:29` `elog<InternalFailure>()`、`storageaddsel.cpp:67` `report<error>(...)`、`softoff/mainapp.cpp:77`。
- 异常 → IPMI completion code：`include/ipmid/handler.hpp:62-88,268-296`，未捕获异常统一 `ccUnspecifiedError`。
- 上下电写属性：`chassishandler.cpp:873-941`；读状态 `CurrentPowerState`（`:1037-1041`）、`RestartCause`（`:1401-1407`）。

---

## 4. P0-D：串口与 KVM

### 4.1 obmc-console：两级架构

链路（README:31-54）：server 独占 host UART → 暴露 abstract UNIX socket → client 连该 socket。TCP 2200 是 SSH 入口，dropbear forced command 启动 client，client 再连 UNIX socket。

`ttyVUART0` 来自 udev 规则（`conf/80-obmc-console-uart.rules.in:1`）：

```udev
SUBSYSTEM=="tty", ATTRS{iomem_base}=="0x1E787000", ENV{SYSTEMD_WANTS}="obmc-console@ttyVUART0", SYMLINK+="ttyVUART0", TAG+="systemd"
```

systemd 单元（`conf/obmc-console@.service.in:3-9`、`obmc-console@.socket.in:4-7`）：

```ini
ExecStart=/usr/sbin/obmc-console-server --config /etc/obmc-console/server.%i.conf %i
ListenStream=@obmc-console.%i
Accept=no
Service=obmc-console@%i.service
```

SSH 接入（`conf/obmc-console-ssh@.service.in:12-19`）用 dropbear `-c "/usr/bin/obmc-console-client -c ..."` 强制命令，登录后直接进 console，不进 shell；`-j -k` 关闭端口转发。

`concurrent-servers`（`meson.options:2-7`，默认 false）：

- true：dropbear 自己在 2200 并发监听，每连接跑一个 client。
- false：装 `obmc-console-ssh.socket`（`ListenStream=2200, Accept=yes`），systemd socket activation 每连接生成一个实例。

配置解析入口 `config.c:39-77`（iniparser）；关键字段：`lpc-address`、`sirq`、`upstream-tty`、`local-tty`、`console-id`（决定 abstract socket 名与 D-Bus 对象名，`config.c:293-306`）、`ringbuffer-size`、`logfile`。

多客户端主循环（`console-server.c:985-1068`）：

```c
rc = poll(server->pollfds, server->capacity_pollfds, (int)timeout);
if (server->pollfds[server->tty_pollfd_index].revents) {
    rc = read(server->tty.fd, buf, sizeof(buf));
    rc = ringbuffer_queue(server->active->rb, buf, rc);
}
if (dbus_pollfd->revents) sd_bus_process(server->bus, NULL);
for (size_t i = 0; i < server->n_consoles; i++)
    rc = run_console_per_console(console, sizeof(buf), &tv);
```

tty 只读一次入 ringbuffer，所有客户端作为独立 consumer 共享（`socket-handler.c:309-350`）；客户端写串口走 `console_data_out()`（`socket-handler.c:278-291`）。

D-Bus 接口：`xyz.openbmc_project.Console.%s` / `/xyz/openbmc_project/console/%s` / `Console.Access.Connect`（`console-dbus.c:30-34,160-165`），`Connect` 返回一个 socketpair fd（`console-dbus.c:118-148`）。

### 4.2 obmc-ikvm：VNC 服务 + USB HID

- 入口 `obmc-ikvm.cpp:4-12`：`Args → Manager → run()`；参数 `-v video -k keyboard -p pointer -u udc -f fps -s subsampling -q quality`（`ikvm_args.cpp:17-24`）。
- libvncserver 初始化（`ikvm_server.cpp:30-59`）：

```cpp
server = rfbGetScreen(&argc, commandLine.argv, video.getWidth(),
                      video.getHeight(), video.getBitsPerSample(), ...);
server->desktopName = "OpenBMC IKVM";
server->frameBuffer = framebuffer.data();
rfbStringToAddr(&ip[0], &server->listenInterface);   // ip = "localhost"
rfbInitServer(server);
server->kbdAddEvent = Input::keyEvent;
server->ptrAddEvent = Input::pointerEvent;
```

默认端口 5900（libvncserver 默认，可用 `-rfbport` 改）。事件循环 `ikvm_server.cpp:123-136`，采集/发送双线程 `ikvm_manager.cpp:18-89`。

- V4L2：`ikvm_video.cpp:43-93` 探测格式（RGB24/JPEG/RGB565/HEXTILE），`:425-551` 设帧率，`:105-190` `VIDIOC_DQBUF/QBUF` + mmap。
- **JPEG 是硬件编码**：ikvm 不做软件压缩，只设 `V4L2_CID_JPEG_CHROMA_SUBSAMPLING` / `V4L2_CID_JPEG_COMPRESSION_QUALITY`（`ikvm_video.cpp:498-539`），然后把设备输出的 JPEG 用 Tight 编码直接转发（`ikvm_server.cpp:231-245`）。
- 键鼠注入：`ikvm_input.cpp:146-220` keysym → HID scancode（映射 `keymap.cpp:29-60,291`），`:222-276` 指针坐标归一化；`:314-318` 写 `/dev/hidg0`（键盘）/`/dev/hidg1`（鼠标）。
- systemd：`obmc-ikvm.service` 只有 `ConditionPathIsMountPoint=/sys/kernel/config`、`ExecStartPre=create_usbhid.sh disconnect`、`ExecStart=obmc-ikvm -v /dev/video0 -k /dev/hidg0 -p /dev/hidg1`。
- **D-Bus 只用于日志/报错**：全仓无 bus 连接或 `getProperty` 调用；`lg2::*` 与 `elog<Open/ReadFailure/InvalidArgument>()` 把错误交给 phosphor-logging（`ikvm_video.cpp:53-70`、`ikvm_server.cpp:37-39`、`ikvm_input.cpp:101-115`）。

### 4.3 与 WebUI 的连接

两条独立通路：

1. **KVM（RFB 裸字节透传）**：前端 `webui-vue-src/src/views/Operations/Kvm/KvmConsole.vue:143-147` 用 noVNC 连 `wss://<host>/kvm/0`，把 XSRF token 作为 WebSocket subprotocol；bmcweb `features/kvm/kvm_websocket.hpp:187-200` 路由，`:32-37` 连 `127.0.0.1:5900`；ikvm 在 5900 监听。
2. **串口（D-Bus fd 传递）**：前端 `SerialOverLanConsole.vue:115-117` 连 `wss://<host>/console/default`；bmcweb `features/serial/obmc_console.hpp:295-320` 用 mapper 找 `/xyz/openbmc_project/console/<leaf>`，`:264-271` 调 `Console.Access.Connect` 拿 `unix_fd`，`dup()` 后二进制转发；console-server 在 `console-dbus.c:134-165` 返回 socketpair fd。

> 部署注意：前端固定用 `default`，而 `server.ttyVUART0.conf.in` 示例是 `console-id=host`，需要 recipe 统一，否则 WebUI 串口连不上。

配套图：`p0-access-chains.svg`。

---

## 5. 四组模块如何串起来

| 场景 | 路径 |
|---|---|
| Web 页面读温度 | Vue `useRedfishRoot.ts` → bmcweb `/redfish/v1/Chassis/0/Thermal` → ObjectMapper `GetSubTree` → `Sensor.Value` → JSON（生产者是 dbus-sensors/phosphor-hwmon） |
| Web 页面点“关机” | `systems.hpp:2890-2958` 映射 ResetType → `setProperty(RequestedPowerTransition)` → state-manager → systemd unit（见 `openbmc-power-sourcecode.md`） |
| `ipmitool chassis power off` | net-ipmid UDP 623 → D-Bus `execute` → host-ipmid `handlerMap` → `RequestedPowerTransition`，与 Web 殊途同归 |
| `ipmitool sensor get` | 同上 → `Get Sensor Reading` → `Sensor.Value`，与 Redfish 读同一份 D-Bus 数据 |
| 风扇异常被记录 | dbus-sensors 发 `PropertiesChanged` → 业务组件 `lg2::commit` → Logging Entry → `InterfacesAdded` → dump-manager `elog_watch` → dreport 打包 |
| SSH 进主机串口 | `ssh -p 2200 root@bmc` → dropbear forced command → console client → abstract UNIX socket → console-server → ttyVUART0 |
| 浏览器看 KVM | noVNC → `/kvm/0/` WebSocket → bmcweb → `127.0.0.1:5900` → obmc-ikvm → V4L2 JPEG + USB HID gadget |

---

## 6. 常见误区与纠正（本轮核实）

1. `phosphor-settings-manager` 是配方目录名，实际 upstream 仓名常写作 `phosphor-settingsd`；本文只按配方实证记录，不再混用。
2. `phosphor-offload-handler` 在本 commit 不是独立进程，offload 已并入 `dump-manager`。
3. dump 触发源里**没有** watchdog 内部逻辑；watchdog 只能作为外部调用方。
4. `Resolution` 不是 metadata YAML 生成，而是下游写回的属性。
5. SEL 不在 `phosphor-logging` 仓库内，由独立 `phosphor-sel-logger` 依据 journal/Entry 生成。
6. IPMI `netFnChassis = 0x00`，不是 0x02；0x02 作为 netfn 是 Bridge。
7. bmcweb 静态资源根是 `/usr/share/www/`，前端 URL 没有 `/www` 前缀。
8. `vm-websocket`（nbd-proxy 虚拟光驱）与 ikvm 的 RFB/KVM 无关，受不同开关控制。
9. obmc-ikvm 不提供 D-Bus 状态查询接口，只用 D-Bus/日志库上报错误。
10. net-ipmid 不是直接加载 host 的 provider `.so`，而是经 `xyz.openbmc_project.Ipmi.Server.execute` 复用同一 `handlerMap`。

---

## 7. 建议下一步

- 按本清单把 `logging-src`、`bmcweb-src`、`host-ipmid-src` 的关键路径整理成逐函数注释版（可继续固化到 `openbmc-sources`）。
- 在 QEMU BMC 上实测：`busctl tree xyz.openbmc_project.Logging`、`busctl introspect xyz.openbmc_project.Dump.Manager /xyz/openbmc_project/dump/bmc`、`curl -k https://localhost:2443/redfish/v1/Systems/0`。
- 然后再进入 P1：网络/时间、用户/证书、`phosphor-settingsd` 与 `phosphor-dbus-interfaces`。
