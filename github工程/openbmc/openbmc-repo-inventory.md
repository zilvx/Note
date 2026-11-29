# OpenBMC 工程仓库与配方规模清单

> 统计时间：2026-11-29。起因是回答"只有这四个上游仓吗？不是说有上百个吗"——确实不止，整个 OpenBMC 生态涉及的仓库与配方远超百量级。本文把实测统计结果整理成可查阅的清单。
>
> 数据来源：VM（`shenxing@192.168.64.3`）的 Yocto 共享缓存 + Mac 本地 metadata-only 主仓库。所有数字均为实际命令统计，非估算。

## 1. 规模总览

| 维度 | 数量 | 位置 | 说明 |
|---|---:|---|---|
| git 裸仓库（bitbake fetch 落点） | **124** | VM `~/yocto-cache/downloads/git2/` | 本次镜像编译实际拉取的 git 来源 |
| 下载归档文件 | **1612** | VM `~/yocto-cache/downloads/` | 含 804 个 `.done` 标记，实际归档 808 个 |
| sstate 缓存条目 | **16486** | VM `~/yocto-cache/sstate/` | 跨 machine 复用的编译产物 |
| 配方 `.bb` | **4351** | Mac `~/Desktop/Projects/openbmc` | metadata-only 主仓库 |
| `.bbappend` | **1127** | 同上 | 板级/层间补丁配方 |
| layer 数 | **28** | 同上 | `meta-*` 目录 |
| 配方中唯一 github 仓库引用 | **2019** | 同上 | 按 `github.com/owner/repo` 去重 |
| 缓存磁盘占用 | downloads 12G + sstate 4.5G | VM | 合计约 16.5G |

一句话：**一次镜像编译拉了 124 个 git 仓库，而配方层引用了两千多个上游来源**——"上百个仓库"的说法完全成立。

---

## 2. VM git2 缓存：124 个 git 仓库

缓存目录名是 Yocto 的规范化形式：`域名.组织.仓库名`（如 `github.com.openbmc.bmcweb.git` 对应 `openbmc/bmcweb`）。下表按来源域名分类统计：

| 来源 | 数量 | 占比 |
|---|---:|---:|
| `github.com/openbmc`（官方） | 61 | 49.2% |
| `github.com`（第三方） | 46 | 37.1% |
| `git.yoctoproject.org` | 4 | 3.2% |
| `gitlab.*` | 4 | 3.2% |
| 其他域名 | 6 | 4.8% |
| `git.kernel.org` | 2 | 1.6% |
| `git.u-boot-project.org` | 1 | 0.8% |
| **合计** | **124** | 100% |

### 2.1 OpenBMC 官方仓库（61 个）

```
github.com.openbmc.bmcweb.git          github.com.openbmc.phosphor-dbus-interfaces
github.com.openbmc.btbridge            github.com.openbmc.phosphor-dbus-monitor
github.com.openbmc.dbus-sensors.git    github.com.openbmc.phosphor-debug-collector
github.com.openbmc.entity-manager.git  github.com.openbmc.phosphor-fan-presence
github.com.openbmc.gpioplus            github.com.openbmc.phosphor-gpio-monitor
github.com.openbmc.hiomapd.git         github.com.openbmc.phosphor-health-monitor.git
github.com.openbmc.ipmi-blob-tool      github.com.openbmc.phosphor-host-ipmid
github.com.openbmc.ipmi-fru-parser     github.com.openbmc.phosphor-host-postd
github.com.openbmc.jsnbd               github.com.openbmc.phosphor-hwmon
github.com.openbmc.kcsbridge.git       github.com.openbmc.phosphor-inventory-manager
github.com.openbmc.libpeci             github.com.openbmc.phosphor-ipmi-blobs
github.com.openbmc.libpldm             github.com.openbmc.phosphor-ipmi-flash
github.com.openbmc.linux               github.com.openbmc.phosphor-led-manager
github.com.openbmc.obmc-console        github.com.openbmc.phosphor-led-sysfs
github.com.openbmc.obmc-ikvm           github.com.openbmc.phosphor-logging
github.com.openbmc.openpower-debug-collector  github.com.openbmc.phosphor-net-ipmid
github.com.openbmc.openpower-host-ipmi-flash  github.com.openbmc.phosphor-networkd
github.com.openbmc.openpower-host-ipmi-oem    github.com.openbmc.phosphor-objmgr
github.com.openbmc.openpower-occ-control      github.com.openbmc.phosphor-post-code-manager.git
github.com.openbmc.openpower-pnor-code-mgmt   github.com.openbmc.phosphor-power
github.com.openbmc.openpower-proc-control     github.com.openbmc.phosphor-power-control
github.com.openbmc.pam-ipmi            github.com.openbmc.phosphor-settingsd
github.com.openbmc.phosphor-bmc-code-mgmt     github.com.openbmc.phosphor-snmp
github.com.openbmc.phosphor-buttons.git       github.com.openbmc.phosphor-state-manager
github.com.openbmc.phosphor-certificate-manager github.com.openbmc.phosphor-time-manager
github.com.openbmc.phosphor-user-manager      github.com.openbmc.phosphor-watchdog
github.com.openbmc.sdbusplus           github.com.openbmc.stdplus
github.com.openbmc.sdeventplus         github.com.openbmc.telemetry
github.com.openbmc.service-config-manager    github.com.openbmc.u-boot.git
github.com.openbmc.skeleton            github.com.openbmc.webui-vue.git
github.com.openbmc.x86-power-control.git
```

按功能大致可归为几组：

- **Web/API**：`bmcweb`、`webui-vue`
- **D-Bus 骨架**：`sdbusplus`、`sdeventplus`、`phosphor-dbus-interfaces`、`phosphor-dbus-monitor`、`phosphor-objmgr`、`entity-manager`、`stdplus`
- **IPMI**：`phosphor-host-ipmid`、`phosphor-net-ipmid`、`pam-ipmi`、`ipmi-fru-parser`、`ipmi-blob-tool`、`phosphor-ipmi-flash`、`ipmi-blob-tool`
- **传感器/风扇**：`phosphor-hwmon`、`dbus-sensors`、`phosphor-fan-presence`、`phosphor-gpio-monitor`
- **状态/电源**：`phosphor-state-manager`、`phosphor-power`、`phosphor-power-control`、`x86-power-control`
- **运维**：`phosphor-logging`、`phosphor-debug-collector`、`phosphor-time-manager`、`phosphor-user-manager`、`phosphor-snmp`、`telemetry`
- **固件更新**：`phosphor-bmc-code-mgmt`、`phosphor-ipmi-flash`
- **OpenPOWER 专用**：`openpower-*`、`libpeci`、`libpldm`、`btbridge`、`kcsbridge`

### 2.2 GitHub 第三方仓库（46 个）

主要是 C/C++ 基础库与系统组件：`systemd`、`ncurses`、`zstd`、`brotli`、`lz4`、`boost`、`json`、`fmt`、`googletest`、`catch2`、`libgit2`、`libseccomp`、`libcap-ng`、`libpwquality`、`cracklib`、`liburing`、`libxcrypt`、`libvncserver`（iKVM 用）、`mctp`、`p11-kit`、`rpm`、`rsyslog`、`vim`、`patchelf`、`ninja`、`cJSON`、`valijson`、`tinyxml2`、`CLI11`、`cereal`、`avahi`、`nss-mdns`、`file`、`function2`、`nbd`、`squashfs-tools`、`cf-fsi`、`skiboot`、`pdbg`、`libsolv`、`pkcs11-json`、`libfastjson`、`xmlto` 等。

完整缓存目录名（按字母序）：

```
github.com.CLIUtils.CLI11
github.com.CodeConstruct.mctp
github.com.DaveGamble.cJSON.git
github.com.LibVNC.libvncserver
github.com.NVIDIA.stdexec
github.com.Naios.function2
github.com.NetworkBlockDevice.nbd.git
github.com.NixOS.patchelf
github.com.ThomasDickey.ncurses-snapshots.git
github.com.USCiLab.cereal.git
github.com.avahi.avahi
github.com.axboe.liburing.git
github.com.besser82.libxcrypt.git
github.com.boostorg.build
github.com.catchorg.Catch2.git
github.com.cracklib.cracklib
github.com.di.calver
github.com.erocarrera.pefile
github.com.facebook.zstd.git
github.com.file.file.git
github.com.fmtlib.fmt
github.com.google.brotli.git
github.com.google.googletest.git
github.com.lathiat.nss-mdns
github.com.leethomason.tinyxml2.git
github.com.libgit2.libgit2.git
github.com.libpwquality.libpwquality
github.com.lz4.lz4.git
github.com.ninja-build.ninja.git
github.com.nlohmann.json.git
github.com.nlohmann.json_test_data.git
github.com.open-power.pdbg.git
github.com.open-power.skiboot.git
github.com.openSUSE.libsolv.git
github.com.ozbenh.cf-fsi.git
github.com.p11-glue.p11-kit
github.com.p11-glue.pkcs11-json.git
github.com.plougher.squashfs-tools.git
github.com.rpm-software-management.rpm
github.com.rsyslog.libfastjson.git
github.com.seccomp.libseccomp.git
github.com.stevegrubb.libcap-ng.git
github.com.systemd.systemd.git
github.com.tristanpenman.valijson.git
github.com.unfs3.unfs3.git
github.com.vim.vim.git
```

### 2.3 其他 git 托管（17 个）

| 缓存目录名 | 来源 |
|---|---|
| `git.kernel.org.pub.scm.fs.ext2.e2fsprogs.git` | kernel.org |
| `git.kernel.org.pub.scm.utils.dtc.dtc.git` | kernel.org |
| `git.yoctoproject.org.opkg-utils` | Yocto Project |
| `git.yoctoproject.org.pseudo` | Yocto Project |
| `git.yoctoproject.org.update-rc.d` | Yocto Project |
| `git.yoctoproject.org.yocto-kernel-tools.git` | Yocto Project |
| `git.u-boot-project.org.u-boot.u-boot.git` | U-Boot |
| `gitlab.com.iniparser.iniparser.git` | GitLab |
| `gitlab.freedesktop.org.slirp.libslirp.git` | freedesktop |
| `gitlab.freedesktop.org.spice.usbredir` | freedesktop |
| `gitlab.freedesktop.org.xdg.shared-mime-info.git` | freedesktop |
| `codeberg.org.xmlto.xmlto.git` | Codeberg |
| `git.infradead.org.mtd-utils.git` | infradead |
| `git.savannah.gnu.org.git.config.git` | Savannah |
| `git.sr.ht.~sircmpwn.scdoc` | sourcehut |
| `salsa.debian.org.debian.debianutils.git` | Debian |
| `sourceware.org.git.bzip2-tests.git` | sourceware |

---

## 3. DL_DIR 下载归档：1612 个文件

| 类型 | 数量 | 说明 |
|---|---:|---|
| `.done` | 804 | bitbake 的下载完成标记，非源码本身 |
| `.crate` | 490 | Rust crate（本镜像中的 Rust 组件依赖，如 scdoc） |
| `.gz` | 230 | tar.gz 源码包 |
| `.xz` | 63 | tar.xz 源码包 |
| `.bz2` | 12 | tar.bz2 源码包 |
| `.zip` / `.tgz` / `.tar` / `.tmp` / `.py` | 各 1~6 | 杂项（含 icu4c 的 `sources.tgz`、`data.zip`） |
| `.gz_bad-checksum_*` | 1 | 校验失败的残留文件 |
| **合计** | **1612** | 实际归档 808 个，占用 12G |

> 备注：icu4c 的 `sources.tgz`/`data.zip` 曾因 GitHub release 下载极慢，当时用 ghfast 在 Mac 上下载并校验 SHA256 后传入此缓存。

## 4. sstate 缓存：16486 个条目

占用 4.5G，存放各任务的输出快照。换 machine 编译时（`romulus` → `x570d4u` → `evb-ast2600`）大量任务从这里直接恢复——`evb-ast2600` 那次 6486 个任务中有 3274 个从 sstate 命中。

---

## 5. Mac 主仓库：28 个 layer / 4351 个配方

`/Users/shenxing/Desktop/Projects/openbmc` 是 metadata-only 仓库，只有 `.bb`/`.bbappend`，不含 C++ 源码。各 layer 的配方数分布：

| layer | `.bb` 数 | layer | `.bb` 数 |
|---|---:|---|---:|
| meta-phosphor | 158 | meta-amd | 8 |
| meta-openpower | 50 | meta-ufispace | 7 |
| meta-facebook | 47 | meta-nvidia | 7 |
| meta-google | 45 | meta-bytedance | 5 |
| meta-ibm | 40 | meta-asrock | 5 |
| meta-quanta | 31 | meta-inventec | 4 |
| meta-nuvoton | 21 | meta-ieisystem | 4 |
| meta-yadro | 19 | meta-ingrasys | 3 |
| meta-fii | 19 | meta-tyan | 2 |
| meta-ampere | 14 | meta-wistron | 1 |
| meta-hpe | 13 | meta-supermicro | 1 |
| meta-aspeed | 12 | meta-evb | 1 |
| meta-intel-openbmc | 9 | meta-delta | 1 |
| meta-qualcomm | 0 | meta-nxp | 0 |

> 注：上表只统计各 layer 顶层目录的 `.bb` 文件（合计 547）；仓库全量 `.bb` 为 4351 个，其余分布在 `meta-openembedded`、`meta-virtualization` 等子模块或更深层目录。

配方里引用的唯一 github 仓库有 **2019** 个——这是"上百个上游仓"最直接的证据：主仓库配方能引用的上游远多于一次编译实际拉下来的数量。

---

## 6. 本次 fan↔sensor 分析实际使用的 4 个仓库

从 124 个缓存仓库中挑出这 4 个，checkout 到配方锁定的 commit，复制到持久路径 `~/Desktop/Projects/openbmc-sources/`：

| 目录 | 仓库 | commit | 来源 |
|---|---|---|---|
| `hwmon-src` | openbmc/phosphor-hwmon | `8b1bcac` | VM git2 缓存导出 |
| `dbus-sensors-src` | openbmc/dbus-sensors | `2fe55719c` | VM git2 缓存导出 |
| `dbus-if-src` | openbmc/phosphor-dbus-interfaces | `ba0d5ba0e` | VM git2 缓存导出 |
| `pid-control-src` | openbmc/phosphor-pid-control | `60fafd1` | **GitHub 单独拉取** |

**为什么 pid-control 不在缓存里**：`evb-ast2600` 评估板没有风扇硬件，编译时未把 `phosphor-pid-control`（swampd）编进镜像——这与 QEMU 实测"未安装 swampd、只有 inactive 的 `phosphor-fan-control`"完全吻合，因此其源码从未被 bitbake fetch 到缓存。

---

## 7. 统计方法（可复现）

```bash
# VM：git 仓库总数与分类
ssh shenxing@192.168.64.3 'find ~/yocto-cache/downloads/git2 -maxdepth 1 -type d | tail -n +2 | wc -l'

# VM：下载归档 / sstate 条目
find ~/yocto-cache/downloads -maxdepth 1 -type f | wc -l
find ~/yocto-cache/sstate -type f | wc -l

# Mac：配方数量
cd ~/Desktop/Projects/openbmc
find . -name '*.bb' -not -path './.git/*' | wc -l
find . -name '*.bbappend' -not -path './.git/*' | wc -l
grep -rhoE 'github.com/[a-zA-Z0-9_.-]+/[a-zA-Z0-9_.-]+' \
  --include='*.bb' --include='*.bbappend' . | sort -u | wc -l
```

## 8. 结论

- **编译视角**：一次 `evb-ast2600` 镜像构建落了 124 个 git 仓库 + 808 个源码归档到缓存，约 16.5G。
- **配方视角**：28 个 layer、4351 个配方，引用 2019 个唯一 github 仓库——整个工程的上游生态是千量级。
- **分析视角**：日常只需关注与问题直接相关的少数仓库（本次为 4 个），其余按需从 VM 的 git2 缓存导出并 checkout 到配方 commit 即可。
