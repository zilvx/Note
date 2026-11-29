# OpenBMC 的固件升级功能与上游仓库

> 本文整理自"openbmc 有升级功能吗？由哪个上游仓库实现的？"一问的回复。
> 结论：有升级功能，且在 `evb-ast2600` 镜像中实际安装。核心上游仓库是 **`phosphor-bmc-code-mgmt`**（配方名/包名 `phosphor-software-manager`）。
> 所有信息均从本机主仓库配方与 VM 编译缓存、镜像 manifest 实测核对，非推测。

---

## 1. 一句话结论

OpenBMC 提供完整的固件升级能力，核心由 **`github.com/openbmc/phosphor-bmc-code-mgmt`** 实现，配套 **`phosphor-ipmi-flash`**（带内 IPMI 更新）。三条入口（Redfish / WebUI / IPMI）最终都汇入同一套 D-Bus 软件管理对象 `xyz.openbmc_project.Software.*`。

## 2. 一个容易混淆的改名

| 视角 | 名称 | 证据 |
|---|---|---|
| **上游仓库名** | `phosphor-bmc-code-mgmt` | 配方 `.inc` 中 `HOMEPAGE = "https://github.com/openbmc/phosphor-bmc-code-mgmt"`、`SRC_URI += "git://github.com/openbmc/phosphor-bmc-code-mgmt;branch=master;protocol=https"` |
| **配方文件名** | `phosphor-software-manager_git.bb` | `meta-phosphor/recipes-phosphor/flash/phosphor-software-manager_git.bb` |
| **镜像包名** | `phosphor-software-manager-{version,download-mgr,updater}` | `evb-ast2600` 镜像 manifest |
| **实际二进制路径** | `${libexecdir}/phosphor-code-mgmt/*` | 配方 `FILES:${PN}-*` 定义 |

**结论**：按仓库名找是 `phosphor-bmc-code-mgmt`，按配方/包名找是 `phosphor-software-manager`——同一个东西。该仓库在 VM 的 124 个 git2 缓存仓库中（见 `openbmc-repo-inventory.md`）。

本次镜像锁定版本：`SRCREV = "c4e10f8af4c668e678a98c95e4296c8120f907ba"`（manifest 中对应 `1.0+git0+c4e10f8af4-r1`）。

## 3. 组件分工

![升级功能组件分工](firmware-update-组件分工.svg)

三条入口经 D-Bus 到达三个守护进程，最终写入 flash：

| 子包 | 可执行文件 | 作用 |
|---|---|---|
| `phosphor-software-manager-version` | `phosphor-version-software-manager` | 发布软件版本 D-Bus 对象；`RPROVIDES: virtual-obmc-image-manager` |
| `phosphor-software-manager-download-mgr` | `phosphor-download-manager` | 通过 TFTP（`DownloadViaTFTP`）下载镜像到 `/tmp/images`（源码精读后修正：非 HTTP，且下载阶段不校验，验签在激活阶段） |
| `phosphor-software-manager-updater` | `phosphor-image-updater` + `obmc-flash-bmc` | 写 flash，带强制重启、reboot-guard 等服务 |

对应的 D-Bus 契约：

- 接口命名空间：`xyz.openbmc_project.Software.*`
- 对象路径：`/xyz/openbmc_project/software/*`
- systemd 服务：`xyz.openbmc_project.Software.Manager.service`、`xyz.openbmc_project.Software.Download.service`、`xyz.openbmc_project.Software.BMC.Updater.service`（后者仅在未启用 `software-update-dbus-interface` 时）

## 4. 配套上游仓库

| 仓库 | 作用 | 本次 commit |
|---|---|---|
| `phosphor-bmc-code-mgmt` | BMC 固件升级核心 | `c4e10f8` |
| `phosphor-ipmi-flash` | 主机侧**带内** IPMI 固件更新，走 OEM 命令 + BLOB 协议 | `ab5c6af` |
| `phosphor-ipmi-blobs` / `ipmi-blob-tool` | BLOB 协议传输支撑（ipmi-flash 的依赖） | — |
| `openpower-pnor-code-mgmt` | OpenPOWER 平台 PNOR 固件管理（配方名 `openpower-software-manager`），ast2600 未用到 | — |
| `phosphor-image-signing` | 可选签名验证（`verify_signature` PACKAGECONFIG） | — |

## 5. 能力范围（从 PACKAGECONFIG 看）

配方中定义的开关反映了这个组件的实际覆盖面：

| 能力 | PACKAGECONFIG | 依赖 |
|---|---|---|
| 签名验证 | `verify_signature` | `phosphor-image-signing` |
| 双镜像 / 开机侧切换 | `static-dual-image`、`side_switch_on_boot` | `cli11` |
| USB 更新 | `usb_code_update` | `cli11` |
| UBI / MMC 布局 | `ubifs_layout`、`mmc_layout` | — |
| 主机 BIOS 升级 | `flash_bios` | — |
| 周边器件更新 | `spi-flash-software-update`、`i2cvr-software-update`、`eepromdevice-software-update`、`cpld-software-update`、`tpm-software-update` | `libpldm`、`libgpiod`、`i2c-tools` |

即除了 BMC 自身固件，还能通过 PLDM 更新 **CPLD / VR / TPM / EEPROM / SPI flash** 等周边器件。

## 6. 三条入口的汇合点

- **Redfish UpdateService**：`bmcweb` 实现，通过 HTTPS 上传镜像并操作 Software 对象（WebUI 的升级页面也是走这条 API）。
- **WebUI 上传**：`webui-vue` 前端调用 Redfish。
- **IPMI 带内**：`phosphor-ipmi-flash` 接收主机发来的 OEM 命令，经 BLOB 协议传输镜像。

三者最终都落到同一套 D-Bus 软件管理对象上——与 fan↔sensor 是同一种"D-Bus 解耦"架构（见 `openbmc-fan-sensor-dbus.md`）。

## 7. 验证来源

- 配方：`~/Desktop/Projects/openbmc/meta-phosphor/recipes-phosphor/flash/phosphor-software-manager_git.bb` 及同名 `.inc`
- 镜像 manifest：`~/openbmc/build/evb-ast2600/tmp/deploy/images/evb-ast2600/*.manifest`（VM 上）
- 缓存：`~/yocto-cache/downloads/git2/github.com.openbmc.phosphor-bmc-code-mgmt`（VM 上）

## 8. 配套源码精读

已完成源码精读：**`openbmc-firmware-sourcecode.md`**（commit `c4e10f8`，500 行）——逐段标注真实文件路径与行号，覆盖 TFTP 下载、inotify 发现、Version/Activation 对象、OpenSSL 验签、三种 flash 布局、reboot 与 A/B 切换、common 新框架对照。配套的调用链图见 `firmware-update-调用链.svg`。

## 9. 后续可做

- 在运行的 QEMU BMC 上用 `busctl` 实测 `/xyz/openbmc_project/software` 对象树（该镜像中可见）。
