# OpenBMC evb-ast2600 镜像构建与 QEMU 验证报告

> 生成日期：2026-11-26
> 目标：编译一个带完整 WebUI、且在 QEMU 下网络/WebUI 可用的 OpenBMC 镜像

---

## 1. 背景与目标

上一版基于 `x570d4u` machine 的镜像虽然带完整 WebUI 且编译成功，但在 QEMU 下 guest 内始终无法拿到 `eth0`（NCSI / RGMII / dts 深层兼容问题，打 patch 后仍无法 probe），导致 WebUI 无法访问。

本次改用 OpenBMC 上游对 QEMU 支持最完善的 machine **`evb-ast2600`**（对应 QEMU 的 `ast2600-evb` 机型）重新编译。该机型网卡由 SoC 内置的 ftgmac100 提供，QEMU 原生即可正常模拟，无需任何 dts/kernel patch。

目标达成情况：

| 目标 | 结果 |
|---|---|
| 带完整 WebUI（webui-vue + bmcweb + ikvm） | ✅ 达成 |
| QEMU 下 eth0 正常获取 IP | ✅ 达成（10.0.2.15/24） |
| WebUI / Redfish 可访问 | ✅ 达成（HTTP 200） |
| 编译无错误 | ✅ 达成（ERROR=0） |

---

## 2. 环境与前置条件

| 项目 | 值 |
|---|---|
| 宿主机 | Mac（Apple Silicon），macOS |
| 虚拟机 | UTM Ubuntu ARM64（Apple Virtualization / HVF） |
| VM SSH | `shenxing@192.168.64.3`（免密） |
| 编译器 | gcc / g++ 12.3.0（nodejs24 的 C++20 constexpr 依赖） |
| 磁盘可用 | 约 22 GB |
| OpenBMC 源码 | `~/openbmc`，commit `eefccf7c` |
| 复用缓存 | `~/yocto-cache/downloads`（1608 项）、`~/yocto-cache/sstate`（258 项） |
| QEMU | Mac 本机 `/opt/homebrew/bin/qemu-system-arm` 11.1.3 |
| Git 加速 | `url.https://ghfast.top/https://github.com/.insteadOf https://github.com/` |

> 关键决策：复用全局 DL_DIR / SSTATE_DIR 缓存，Common recipes 直接从 sstate 恢复，只需重编 machine 相关的 kernel / u-boot / dts，显著缩短编译时间。

---

## 3. 构建步骤

### 3.1 初始化构建目录

```bash
cd ~/openbmc
. ./setup evb-ast2600 build/evb-ast2600
```

生成的 `build/evb-ast2600/conf/local.conf` 中 `MACHINE ??= "evb-ast2600"`、`DISTRO ?= "openbmc-phosphor"`。

### 3.2 配置 local.conf

在 `local.conf` 末尾追加：

```conf
BB_NUMBER_THREADS = "4"
PARALLEL_MAKE = "-j 4"
DL_DIR = "/home/shenxing/yocto-cache/downloads"
SSTATE_DIR = "/home/shenxing/yocto-cache/sstate"
BB_HASHSERVE_DB_DIR = "${SSTATE_DIR}"
BB_GENERATE_MIRROR_TARBALLS = "1"
INHERIT += "rm_work"
EXTRA_IMAGE_FEATURES += " ssh-server-openssh allow-empty-password obmc-webui obmc-ikvm obmc-telemetry"
IMAGE_INSTALL:append = " bmcweb webui-vue obmc-ikvm"
```

> 注意：**不沿用** x570d4u 的内核 cfg 和 NCSI dts patch —— evb-ast2600 是 QEMU 原生 machine，上游 dts 即可。

### 3.3 执行编译

```bash
cd ~/openbmc
. ./setup evb-ast2600 build/evb-ast2600 > /dev/null 2>&1   # source OE 环境（bitbake 不在裸 SSH shell 的 PATH 中）
nohup bitbake obmc-phosphor-image > build-evb-ast2600.log 2>&1 < /dev/null &
```

编译日志：`~/openbmc/build/evb-ast2600/build-evb-ast2600.log`

---

## 4. 问题与解决

| # | 问题 | 原因 | 解决 |
|---|---|---|---|
| 1 | `ERROR: Nothing PROVIDES 'obmc-phosphor-image'`，提示 `debug-tweaks` 不是有效 image feature | `debug-tweaks` 是标准 Yocto 的 feature，OpenBMC 不使用 | 改用 OpenBMC 有效 feature：`allow-empty-password`、`obmc-webui`、`obmc-ikvm`、`obmc-telemetry`，移除 `debug-tweaks` |
| 2 | `nohup: bitbake: No such file or directory` | SSH 新 shell 未加载 OE 环境，bitbake 不在 PATH | 先 `. ./setup evb-ast2600 build/evb-ast2600` source 环境再启动 |
| 3 | 修改 local.conf 后重启报旧解析错误 | bitbake server 缓存了旧配置 | `bitbake -m shutdown` 停掉 server 后重启 |
| 4 | QEMU `-device ftgmac100` 报 `Parameter 'driver' expects a pluggable device type` | ftgmac100 是 AST2600 SoC 内置网卡，不能作为独立设备手动添加 | 去掉 `-device`，用 `-net nic` 让 machine 自动挂载 SoC 网卡 |
| 5 | QEMU 启动几秒后被 `terminating on signal 1` 杀掉 | `nohup + &` 启动的进程在后台 shell 退出时收到 SIGHUP | 改用受管理的后台任务方式运行，避免进程被回收 |

> 亮点：本次 **未遇到 mTLS 问题**（上一版 romulus 曾需手动把 `MTLSCommonNameParseMode` 改为 0），evb-ast2600 的 bmcweb 开箱即用。

---

## 5. 编译结果

```
NOTE: Tasks Summary: Attempted 6486 tasks of which 3274 didn't need to be rerun and all succeeded.
Summary: There were 20 WARNING messages.
ERROR = 0
```

- 总任务 6486，其中 3274 项从 sstate 缓存复用
- ERROR 0，WARNING 20（均为解析 / license 类无害告警）
- 编译耗时：约 51 分钟（VM 时间 13:24 → 14:15）

---

## 6. 镜像产物与校验

| 项目 | 值 |
|---|---|
| 文件名 | `obmc-phosphor-image-evb-ast2600-20261126132434.static.mtd` |
| VM 路径 | `~/openbmc/build/evb-ast2600/tmp/deploy/images/evb-ast2600/` |
| Mac 路径 | `/Users/shenxing/Desktop/Projects/product/obmc-phosphor-image-evb-ast2600-20261126132434.static.mtd` |
| 大小 | 67,108,864 字节（64 MB） |
| SHA256 | `46066713d4be7cec6784f6d1fcacbaf78700d77cffcdb78b102ccd322592c2e2` |
| 头部字节 | `1f 00 00 ea`（有效 ARM 复位向量 branch 指令，小端） |

manifest 关键包确认：

```
bmcweb                      armv7ahf-vfpv4d16
obmc-ikvm                   armv7ahf-vfpv4d16
telemetry                   armv7ahf-vfpv4d16
phosphor-network            armv7ahf-vfpv4d16
webui-vue                   all
packagegroup-obmc-apps-webui all
```

---

## 7. QEMU 验证

### 7.1 启动命令

```bash
qemu-system-arm -m 1024 -M ast2600-evb -nographic \
  -drive file=obmc-phosphor-image-evb-ast2600-20261126132434.static.mtd,format=raw,if=mtd \
  -net nic -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::2443-:443,hostfwd=tcp::8080-:80,hostname=bmc
```

串口日志：`~/Desktop/Projects/product/qemu-evb-ast2600.log`

### 7.2 端口映射

| 宿主机端口 | BMC 端口 | 用途 |
|---|---|---|
| 2222 | 22 | SSH |
| 2443 | 443 | HTTPS WebUI / Redfish |
| 8080 | 80 | HTTP |

### 7.3 验证结果

系统启动正常，日志出现 `Welcome to Phosphor OpenBMC`、`Hostname set to <evb-ast2600>`。

| 检查项 | 结果 |
|---|---|
| SSH 端口 2222 | ✅ OPEN |
| HTTPS 端口 2443 | ✅ OPEN |
| SSH 登录（`root` / `0penBmc`） | ✅ 成功，hostname `evb-ast2600` |
| **eth0 IP** | ✅ `10.0.2.15/24`（上次 x570d4u 缺失的关键项） |
| bmcweb 服务 | ✅ `active` |
| `https://127.0.0.1:2443/` | ✅ HTTP 200 |
| `https://127.0.0.1:2443/redfish/v1/` | ✅ HTTP 200，返回 ServiceRoot JSON |
| mTLS 问题 | ✅ 无，开箱即用 |

Redfish 根响应示例：

```json
{
  "@odata.id": "/redfish/v1",
  "@odata.type": "#ServiceRoot.v1_15_0.ServiceRoot",
  "AccountService": { "@odata.id": "/redfish/v1/AccountService" },
  ...
}
```

---

## 8. 使用说明

1. 启动 QEMU（见 7.1 命令），保持后台运行
2. 浏览器打开 `https://127.0.0.1:2443/`；自签名证书会提示安全警告，选择"继续访问"
3. 登录账号：`root`，密码：`0penBmc`
4. SSH：`ssh -p 2222 root@127.0.0.1`（密码同上）
5. Redfish API：`https://127.0.0.1:2443/redfish/v1/`
6. 停止 QEMU：终止对应的 qemu-system-arm 进程即可

---

## 9. 结论

`evb-ast2600` 镜像编译与 QEMU 验证全部通过。相比 x570d4u，该 machine 在 QEMU 下网络开箱即用，WebUI 与 Redfish 均正常访问，且未出现 mTLS 兼容问题。生成的 64MB 镜像已拉回 Mac 并校验无误，可作为后续开发 / 验证的基线镜像。
