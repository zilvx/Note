# OpenBMC 工程架构总结

> 基于仓库 `/Users/shenxing/Desktop/Projects/openbmc` 的实际文件分析整理。
> 本文档聚焦"大图景"架构：分层模型、构建机制、配方组织与质量保障体系。

---

- [ ] ## 1. 工程定位

OpenBMC 是一个面向**基板管理控制器（BMC）**的 Linux 发行版，用于服务器、机架交换机、RAID 设备等的管理控制器。它基于 [Yocto Project / OpenEmbedded](https://www.yoctoproject.org/) 构建，使用 systemd + D-Bus 提供可定制的管理能力。

本仓库是一个**纯元数据（metadata-only）工程**：

- 内容几乎全部由 BitBake **层（layer）**、**机器配置（machine config）**、**配方（recipe）**、**bbappend** 和辅助脚本组成。
- 应用本身的 C++/Python 源码通常位于**独立的上游仓库**，由配方在构建时拉取。
- 构建产物是完整的**固件镜像**（`obmc-phosphor-image`），而不是主机可执行程序。

理解这一点很关键：修改本仓库多数时候不是"写代码"，而是"配置配方、打补丁策略、选功能特性、适配硬件"。

---

## 2. 整体分层架构

```mermaid
graph TD
    subgraph 构建入口
        setup["setup<br/>机器发现 + 环境初始化"]
        openbmcenv["openbmc-env<br/>customrc 包装器"]
    end

    subgraph 根符号链接["根级符号链接 → upstream-layers/"]
        bitbake["bitbake"]
        meta["meta (OE Core)"]
        metaoe["meta-openembedded"]
        oebuild["oe-init-build-env"]
        scripts["scripts"]
    end

    subgraph 上游导入区["upstream-layers/（原样导入，禁止直接修改）"]
        oecore["openembedded-core"]
        bb["bitbake"]
        moe["meta-openembedded"]
        marm["meta-arm"]
        mrpi["meta-raspberrypi"]
        msec["meta-security"]
        ydoc["yocto-docs"]
    end

    subgraph 共享层["meta-phosphor/（所有 OpenBMC 系统共用）"]
        recipes["recipes-*<br/>配方与配置"]
        dyn["dynamic-layers/<br/>aspeed / nuvoton / tpm"]
        tmpl["conf/templates/default/<br/>bblayers.conf.sample / local.conf.sample"]
    end

    subgraph 厂商平台层["厂商 / 平台层（30+ 个 meta-*）"]
        fb["meta-facebook"]
        ibm["meta-ibm<br/>meta-romulus / meta-witherspoon ..."]
        amd["meta-amd"]
        google["meta-google"]
        others["meta-aspeed / meta-nuvoton / meta-quanta ..."]
    end

    setup --> oebuild
    setup --> tmpl
    openbmcenv --> oebuild
    oebuild -.符号链接.-> oecore
    meta -.符号链接.-> oecore
    bitbake -.符号链接.-> bb
    metaoe -.符号链接.-> moe
    scripts -.符号链接.-> oecore
    tmpl --> meta
    tmpl --> metaoe
    tmpl --> recipes
    fb & ibm & amd & google & others -->|bbappend / machine conf| 共享层
```

### 2.1 上游导入区 `upstream-layers/`

- 存放**其他组织拥有的仓库的原样导入**：`openembedded-core`、`bitbake`、`meta-openembedded`、`meta-arm`、`meta-raspberrypi`、`meta-security`、`yocto-docs`。
- 由 `openbmc/openbmc-config` 的工具管理，仓库中**没有 `.gitmodules`**（不是标准 git submodule）。
- 其 `README` 明确规定：改动必须先提交到对应上游仓库，再回填（backport）。**不要直接修改此目录**。

### 2.2 根级符号链接

仓库根目录的以下条目都是指向 `upstream-layers/` 的符号链接：

| 符号链接 | 目标 |
|---|---|
| `bitbake` | `upstream-layers/bitbake` |
| `meta` | `upstream-layers/openembedded-core/meta` |
| `meta-openembedded` | `upstream-layers/meta-openembedded` |
| `meta-arm` / `meta-raspberrypi` / `meta-security` | `upstream-layers/` 同名目录 |
| `oe-init-build-env` | `upstream-layers/openembedded-core/oe-init-build-env` |
| `scripts` | `upstream-layers/openembedded-core/scripts` |
| `.templateconf` / `LICENSE` | `upstream-layers/openembedded-core/` 对应文件 |

作用：让模板中的 `##OEROOT##/meta`、`##OEROOT##/meta-phosphor` 等路径都能从仓库根目录直接解析。

而 `setup`、`openbmc-env`、`eslint.config.js`、`OWNERS` 以及各 `meta-*` OpenBMC 层是**真实文件**。

### 2.3 共享层 `meta-phosphor/`

`meta-phosphor/README.md` 明确："该层应被所有 OpenBMC 系统包含，存放所有系统共享的内容"。

- `conf/layer.conf`：声明 `BBFILES` 匹配 `recipes-*/*/*.bb` 与 `.bbappend`；声明依赖 `core`、`openembedded-layer`、`meta-python`、`networking-layer`；兼容系列 `blacksail wrynose`。
- `recipes-*`：基础系统、工具、 Phosphor 应用与配置（详见第 4 节）。
- `dynamic-layers/`：通过 `BBFILES_DYNAMIC` 按条件加载——只有当 `aspeed-layer`、`nuvoton-layer`、`tpm-layer` 出现在构建中时，才纳入对应的配方与 bbappend。
- `conf/templates/default/`：默认机器模板（`bblayers.conf.sample`、`local.conf.sample`）。
- `scripts/`：`setup` 之外的两个辅助脚本 `generate-machine-list` 与 `run-repotest`。
- `docs/supported-machines.md`：自动生成的支持机器清单。

### 2.4 厂商 / 平台层

约 30 个 `meta-*` 目录提供板级支持，例如 `meta-facebook`（约 290 个 bbappend）、`meta-ibm`、`meta-amd`、`meta-google`、`meta-quanta`、`meta-aspeed`、`meta-nuvoton` 等。

- 有的在层根直接放 `conf/machine/*.conf`，有的使用嵌套子层（如 `meta-ibm/meta-romulus/`）。
- 每个支持 meta-phosphor 的层都在 `conf/templates/default/bblayers.conf.sample` 中声明自己要加入的层集合。

---

## 3. 构建机制

### 3.1 `setup` 脚本的机器发现流程

`. setup <machine> [build_dir]` 是构建入口，采用**约定式发现**而非硬编码列表：

1. 扫描 `find meta-* -path "*/conf/machine/*.conf"` 收集所有机器配置（并加入 QEMU 机器）。
2. 过滤：只保留模板 `bblayers.conf.sample` 中包含 `##OEROOT##/meta-phosphor` 的层——这保证只有真正支持 OpenBMC 的平台可选。
3. 匹配目标机器后，以 `TEMPLATECONF=<tmpl>/templates/default` 调用 `oe-init-build-env <build_dir>`。
4. 通过 `sed` 把 `MACHINE` 写入 `conf/local.conf`。
5. 默认构建目录为 `build/<machine>`；不传参数则列出所有机器（`. setup machines` 按 vendor 分组）。

> 注意：`setup` 必须被 **source**（`. setup romulus`），不能直接执行。

### 3.2 模板机制

`oe-init-build-env` 内部调用 OE 的 `scripts/oe-setup-builddir`，把样本模板复制到构建目录：

- `conf/bblayers.conf.sample` → `conf/bblayers.conf`
- `conf/local.conf.sample` → `conf/local.conf`

共享层默认模板（`meta-phosphor/conf/templates/default/bblayers.conf.sample`）的层列表：

```
##OEROOT##/meta
##OEROOT##/meta-openembedded/meta-oe
##OEROOT##/meta-openembedded/meta-networking
##OEROOT##/meta-openembedded/meta-python
##OEROOT##/meta-phosphor
```

厂商模板在此基础上追加自己的层。例如 romulus：

```
##OEROOT##/meta-phosphor
##OEROOT##/meta-aspeed
##OEROOT##/meta-openpower
##OEROOT##/meta-ibm/meta-romulus
```

`local.conf.sample` 关键变量：

- `MACHINE ??= "qemuarm"`（由 `setup` 覆盖）
- `DISTRO ?= "openbmc-phosphor"`
- `PACKAGE_CLASSES ?= "package_ipk"`
- `EXTRA_IMAGE_FEATURES ?= "allow-root-login"`
- `BB_DISKMON_DIRS`：磁盘空间阈值保护

### 3.3 典型构建链路

```mermaid
flowchart LR
    A[". setup romulus"] --> B["build/romulus/conf/<br/>bblayers.conf + local.conf"]
    B --> C["bitbake obmc-phosphor-image"]
    C --> D["解析配方与 bbappend"]
    D --> E["拉取上游源码 → 打补丁 → 编译"]
    E --> F["组装 rootfs<br/>IMAGE_FEATURES=obmc-*"]
    F --> G["固件镜像"]
```

---

## 4. 配方组织

### 4.1 配方分类

`meta-phosphor/recipes.txt` 定义了各类配方的职责：

| 目录 | 职责 |
|---|---|
| `recipes-core` | 构建基本可用 Linux 镜像所需的依赖 |
| `recipes-connectivity` | 与其他设备通信相关的库与应用 |
| `recipes-devtools` | 主要供构建系统使用的工具 |
| `recipes-extended` | 非必需但增强功能的应用 |
| `recipes-kernel` | 内核及与内核强相关的应用/库 |
| `recipes-phosphor` | **Phosphor OpenBMC 应用与配置（核心）** |
| `recipes-protocols` | 来自 meta-networking 的配方 bbappend |

### 4.2 `recipes-phosphor/` 功能域

按 BMC 业务域组织约 50 个子目录，包括：

`dbus`、`ipmi`、`host`、`chassis`、`power`、`fans`、`sensors`、`state`、`storage`、`network`、`webui`、`telemetry`、`logging`、`inventory`、`leds`、`flash`、`boot`、`pldm`、`modbus`、`user management` 等。

### 4.3 镜像配方

核心镜像配方是 `meta-phosphor/recipes-phosphor/images/obmc-phosphor-image.bb`：

- 继承 `obmc-phosphor-image` class。
- 通过 `IMAGE_FEATURES += "obmc-..."` 声明功能集合，例如 `obmc-bmcweb`（Web UI）、`obmc-host-ipmi`、`obmc-fan-control`、`obmc-sensors`、`obmc-user-mgmt`、`obmc-telemetry` 等。
- 使用 `bb.utils.contains_any(...)` 结合 `DISTRO_FEATURES`（`obmc-ubi-fs`、`phosphor-mmc`、`obmc-static-norootfs`）决定文件系统与包布局。
- `ROOTFS_POSTPROCESS_COMMAND` 在 rootfs 生成后做后处理。

### 4.4 bbappend 定制机制

厂商层通过 **bbappend** 覆盖/扩展共享配方，而非复制 `.bb`：

- 常见手法：`FILESEXTRAPATHS:prepend`（添加文件搜索路径）、`SRC_URI:append`（追加源码/配置）、`PACKAGECONFIG`（开关特性）。
- 例外约定：`meta-facebook/recipes-phosphor/images/obmc-phosphor-image.bbappend` 明确要求内容写入对应的 `.inc` 文件，以便 `facebook/openbmc` 下游构建也能复用。

### 4.5 平台适配实例：romulus

`meta-ibm/meta-romulus/conf/machine/romulus.conf` 展示了典型的板级适配：

- 引入共享 BSP 片段：`require conf/machine/include/ast2500.inc`、`obmc-bsp-common.inc`、`openpower.inc`、`p9.inc`。
- 指定内核与 U-Boot：`KMACHINE = "aspeed"`、`KERNEL_DEVICETREE`、`UBOOT_MACHINE`、`UBOOT_DEVICETREE`。
- 通过 `PREFERRED_PROVIDER_virtual/*` 选择平台专用实现（如 LED 管理、日志 callouts、OCC 控制配置）。
- 设置 QEMU 参数 `QB_MACHINE:romulus = "-machine romulus-bmc"`、`QB_MEM:romulus = "-m 512"`。
- 因 Flash 容量限制裁剪功能：`IMAGE_FEATURES:remove = "obmc-ikvm obmc-remote-logging-mgmt obmc-telemetry obmc-health-monitor"`，并 `require conf/distro/include/phosphor-no-webui.inc` 移除 webui-vue。

---

## 5. 质量保障与策略

### 5.1 仓库级检查：`run-repotest`

`meta-phosphor/scripts/run-repotest` 是本仓库实际的检查入口（`README.md` 中提到的 `make check` 对应 CI 的仓库级检查，但本 checkout **没有顶层 Makefile**）。它执行四类检查：

1. **补丁策略**：用 `git ls-files '*.patch' '*.dts'` 检查 `upstream-layers/**` 与 `meta-phosphor/**` 之外的新补丁，除历史白名单外一律拒绝，提示"请先上游化"。
2. **DTS 策略**：DTS 文件同样受限，应进入 `openbmc/linux` 树；当前仅一个历史豁免。
3. **代码风格**：对非 `.patch`/`.bb`/`.bbappend` 的受管文件，按文件类型运行 `shellcheck -x`（shell 脚本）与 `eslint`（JSON）。JSON 规则来自根目录 `eslint.config.js`，因 OpenBMC 允许 JSON 中含注释，故按 **JSON5** 解析，并忽略 `meson-*` 与 `subprojects/` 下的 JSON。缺工具时只告警跳过，因此本地需安装 eslint/shellcheck 才有实际意义。
4. **机器清单一致性**：运行 `generate-machine-list` 重新生成 `meta-phosphor/docs/supported-machines.md`，用 `git diff --exit-code` 检查是否需要更新。

全部通过时输出 `Repo test passed`。

### 5.2 系统级测试

`README.md` 描述两级 CI（Jenkins）：

- **仓库级**：运行上述检查。
- **系统级**：把提交构建成固件镜像，在 `arm-softmmu` QEMU 模型中启动，运行 [Robot Framework](http://robotframework.org/) 测试套件；测试仓库位于外部的 `openbmc/openbmc-test-automation`。

本仓库内**没有单元测试框架**，也不含 Robot 测试；`eslint`/`shellcheck` 单文件检查和 `bitbake <recipe>` 单配方构建是最接近"单个测试"的本地手段。

---

## 6. 贡献流程

- 使用 **Gerrit** 提交与评审，而不是 GitHub PR：见 `.gitreview`（`host=gerrit.openbmc-project.xyz`、`port=29418`、`project=openbmc/openbmc.git`、`defaultbranch=master`）与 `.github/pull_request_template.md` 的明确说明。
- 贡献应包含测试用例；遵循外链的贡献指南（`openbmc/docs/CONTRIBUTING.md`）与元层指南（`meta-layer-guidelines.md`）。
- GitHub Issues 仅用于 bug 报告；技术问题走邮件列表 `openbmc@lists.ozlabs.org` 或 Discord。

---

## 7. 关键文件速查

| 路径 | 作用 |
|---|---|
| `README.md` | 官方入门：前置依赖、target 选择、构建、CI 概览 |
| `setup` | 机器发现与环境初始化入口（必须 source） |
| `openbmc-env` | 可选包装器，先加载 `customrc` 再初始化 OE 环境 |
| `upstream-layers/README` | 上游导入区修改规则 |
| `meta-phosphor/README.md` | 共享层定位声明 |
| `meta-phosphor/conf/layer.conf` | 层声明、依赖、动态层 |
| `meta-phosphor/conf/templates/default/*` | 默认构建模板 |
| `meta-phosphor/recipes.txt` | 配方分类说明 |
| `meta-phosphor/recipes-phosphor/images/obmc-phosphor-image.bb` | 主镜像配方与设计功能集合 |
| `meta-phosphor/scripts/run-repotest` | 仓库级检查脚本 |
| `meta-phosphor/scripts/generate-machine-list` | 生成支持机器清单 |
| `eslint.config.js` | JSON（JSON5）lint 配置 |
| `.gitreview` / `.github/pull_request_template.md` | Gerrit 提交约定 |

---

## 8. 一句话总结

OpenBMC 是一个以 **Yocto/OpenEmbedded 为核心的分层元数据工程**：`upstream-layers/` 提供上游基线，`meta-phosphor` 提供所有系统共享的 BMC 配方与功能集合，各厂商 `meta-*` 层通过机器配置和 bbappend 做板级适配；`setup` + 模板机制组装构建环境，`bitbake obmc-phosphor-image` 产出固件；质量由补丁/风格检查与 QEMU + Robot Framework 系统测试保障，贡献走 Gerrit 流程。
