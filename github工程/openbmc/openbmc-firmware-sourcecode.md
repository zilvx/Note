# OpenBMC 固件升级源码精读（phosphor-bmc-code-mgmt）

> 本文逐段整理 `phosphor-bmc-code-mgmt`（配方名 `phosphor-software-manager`）的核心源码，每段代码标注真实文件路径与精确行号。
> 分析版本：commit `c4e10f8af4c668e678a98c95e4296c8120f907ba`（与 evb-ast2600 镜像配方 `SRCREV` 一致）。
> 源码副本：`~/Desktop/Projects/openbmc-sources/bmc-code-mgmt-src`（从 VM git2 缓存导出）。
> 配套文档：`openbmc-firmware-update.md`（功能与仓库介绍）、`openbmc-fan-sourcecode.md` / `openbmc-sensor-sourcecode.md`（同风格源码精读）。

---

## 1. 全局地图：四个守护进程 + 三种布局

![升级代码完整调用链](firmware-update-调用链.svg)

### 1.1 构建产物（bmc/meson.build）

源码由 meson 构建，`bmc/meson.build` L196–245 定义了四个可执行文件：

| 可执行文件 | `main()` 位置 | well-known bus name | 职责 |
|---|---|---|---|
| `phosphor-download-manager` | `download_manager_main.cpp:7` | `xyz.openbmc_project.Software.Download` | 提供 TFTP 下载 |
| `phosphor-version-software-manager` | `image_manager_main.cpp:12` | `xyz.openbmc_project.Software.Version` | 解包 tarball、建 Version 对象 |
| `phosphor-image-updater` | `item_updater_main.cpp:12` | `xyz.openbmc_project.Software.BMC.Updater` | 建 Activation、管理生命周期 |
| `phosphor-software-manager` | `software_manager.cpp:14` | `xyz.openbmc_project.Software.Manager` | 新一代 Update fd 接口（默认启用） |

关键宏（`bmc/meson.build` L4–79、`meson.options`）：

```cpp
// meson.build L8-21
conf.set_quoted('BUSNAME_UPDATER', 'xyz.openbmc_project.Software.BMC.Updater')
conf.set_quoted('DOWNLOAD_BUSNAME', 'xyz.openbmc_project.Software.Download')
conf.set_quoted('FILEPATH_IFACE', 'xyz.openbmc_project.Common.FilePath')
conf.set_quoted('MAPPER_BUSNAME', 'xyz.openbmc_project.ObjectMapper')
conf.set_quoted('MAPPER_PATH', '/xyz/openbmc_project/object_mapper')
conf.set_quoted('SOFTWARE_OBJPATH', '/xyz/openbmc_project/software')       // L15
conf.set_quoted('VERSION_BUSNAME', 'xyz.openbmc_project.Software.Version') // L19
conf.set_quoted('VERSION_IFACE', 'xyz.openbmc_project.Software.Version')   // L20
```

```cpp
// meson.options：文件系统路径常量
IMG_UPLOAD_DIR        = "/tmp/images"                    // L109-114
MANIFEST_FILE_NAME    = "MANIFEST"                       // L116-121
HASH_FILE_NAME        = "hashfunc"                       // L102-107
PUBLICKEY_FILE_NAME   = "publickey"                      // L137-142
SIGNATURE_FILE_EXT    = ".sig"                           // L144-149
SIGNED_IMAGE_CONF_PATH = "/etc/activationdata/"          // L151-156
OS_RELEASE_FILE       = "/etc/os-release"                // meson.build L44
BMC_ROFS_PREFIX       = "/run/media/rofs-"               // meson.build L42
PERSIST_DIR           = "/var/lib/phosphor-bmc-code-mgmt/" // meson.build L46
```

### 1.2 目录结构

```
bmc-code-mgmt-src/
├── bmc/                      # BMC 自身固件升级（本文主线）
│   ├── download_manager*     # TFTP 下载
│   ├── image_manager* / version* / watch*   # 解包 + Version 对象
│   ├── item_updater* / activation* / update_manager*  # Activation + 触发
│   ├── image_verify* / msl_verify* / openssl_alloc*   # 签名校验
│   ├── flash.hpp             # 抽象基类
│   ├── static/flash.cpp      # 静态布局：镜像拷到 /run/initramfs
│   ├── ubi/flash.cpp         # UBI 布局：ubiupdatevol
│   ├── mmc/flash.cpp         # eMMC 布局：dd 到分区
│   ├── obmc-flash-bmc        # 768 行 bash，底层 flash 操作后端
│   ├── usb/                  # USB 更新
│   └── side-switch/          # 开机切 A/B 槽位
├── common/                   # 新框架（CPLD/VR/TPM 等器件用，与 bmc/ 并行）
├── cpld/ i2c-vr/ spi-flash/ tpm/ eeprom-device/   # common 框架的使用者
```

---

## 2. 阶段一：下载（download_manager.cpp）

### 2.1 主程序（download_manager_main.cpp:7–24）

```cpp
int main()
{
    auto bus = sdbusplus::bus::new_default();                            // L9
    sdbusplus::server::manager_t objManager(bus, SOFTWARE_OBJPATH);      // L12
    phosphor::software::manager::Download manager(bus, SOFTWARE_OBJPATH);// L14
    bus.request_name(DOWNLOAD_BUSNAME);                                  // L16
    while (true) { bus.process_discard(); bus.wait(); }                  // L18-22
}
```

### 2.2 接口与方法（download_manager.hpp:16–42）

```cpp
using DownloadInherit = sdbusplus::server::object_t<
    sdbusplus::server::xyz::openbmc_project::common::TFTP>;  // xyz.openbmc_project.Common.TFTP

void downloadViaTFTP(std::string fileName,
                     std::string serverAddress) override;    // L41-42
```

**重要**：接口是 `xyz.openbmc_project.Common.TFTP`，方法 `DownloadViaTFTP(s fileName, s serverAddress)`。`xyz.openbmc_project.Software.Download` 只是 **bus name**，不是接口名。全仓库无 `libcurl`/`curl_easy` 引用——下载不走 HTTP。

### 2.3 下载实现（download_manager.cpp:34–130）

```cpp
void Download::downloadViaTFTP(std::string fileName, std::string serverAddress)  // L34
{
    // 文件名消毒：删除所有 '/'，去掉前导 '.'（L38-44）
    ...
    execl("/usr/bin/tftp", "tftp", "-g", "-r", fileName.c_str(),   // L84-87
          serverAddress.c_str(), "-l",
          (std::string{IMG_UPLOAD_DIR} + '/' + fileName).c_str(), (char*)0);
}
```

- 外部命令：`tftp -g -r <file> <server> -l /tmp/images/<file>`；
- 双重 `fork()` 守护化（L76–102），让 tftp 子进程被 init 回收；
- **下载阶段无任何校验**——既不算校验和也不验签。校验分三个阶段、三个可执行文件完成。

---

## 3. 阶段二：发现（watch.cpp / image_manager.cpp / version.cpp）

### 3.1 inotify 监听（watch.cpp:30–68, 82–119）

```cpp
fs::path imgDirPath(IMG_UPLOAD_DIR);                       // L35 /tmp/images
if (!fs::is_directory(imgDirPath, ec))
    fs::create_directories(imgDirPath, ec);                // L38
fd = inotify_init1(IN_NONBLOCK);                           // L41
wd = inotify_add_watch(fd, IMG_UPLOAD_DIR, IN_CLOSE_WRITE); // L51
sd_event_add_io(loop, nullptr, fd, EPOLLIN, callback, this); // L60
```

回调在 `IN_CLOSE_WRITE` 且非目录时（L104）拼出 tarball 路径（L106），调用 `Manager::processImage()`（L107）。

### 3.2 processImage：解包 + 建对象（image_manager.cpp:82–241）

```cpp
// L93-105：建临时目录
mkdtemp(... IMG_UPLOAD_DIR "/imageXXXXXX");
// L111 / L261-310：解包
unTar(): fork() + execl("/bin/tar", "tar", "-xf", tarFilePath, "-C", extractDirPath, ...); // L285-286
// L128/151/174/197/201：从 MANIFEST 读属性
version      ← getValue(manifest, "version");
MachineName  ← getValue(manifest, "MachineName");   // 与 os-release 比对，L138
purpose      ← getValue(manifest, "purpose");
ExtendedVersion ← getValue(manifest, "ExtendedVersion");
CompatibleName ← getRepeatedValues(manifest, "CompatibleName");
// L204-205：算 id
salt = std::to_string(randomGen());
id = Version::getId(version + salt);
// L221：重命名临时目录为 /tmp/images/<id>
fs::rename(tmpDirPath, imageDirPath);
// L226-233：建 Version 对象 + Delete 子对象
```

`Version::getId()`（`version.cpp:104–127`）用 OpenSSL `EVP_DigestInit(ctx, EVP_sha512())` 算摘要，取**前 4 字节**格式化为 8 位十六进制字符串作 id（L113–126）。

### 3.3 Version 对象的 D-Bus 契约（version.hpp:24–30）

```cpp
using VersionInherit = sdbusplus::server::object_t<
    sdbusplus::server::xyz::openbmc_project::software::ExtendedVersion,
    sdbusplus::server::xyz::openbmc_project::software::Version,
    sdbusplus::server::xyz::openbmc_project::common::FilePath,
    sdbusplus::server::xyz::openbmc_project::inventory::decorator::Compatible>;
using DeleteInherit = sdbusplus::server::object_t<
    sdbusplus::server::xyz::openbmc_project::object::Delete>;
```

- 对象路径：`/xyz/openbmc_project/software/<id>`（L210）；
- 属性：`Version`、`Purpose`、`ExtendedVersion`、`Path`、`Names`、`Functional`（`version.hpp:94–98, 168–179`）；
- `Version` 构造函数（`version.hpp:83–101`）用 `defer_emit` 设完属性后 `emit_object_added()`（L100），在 ObjectManager 上发 **`InterfacesAdded`** 信号——这是交给 updater 的"交接棒"；
- `Delete` 子对象的 `delete_()` 方法（`version.cpp:226–232`），路径与父对象相同（`image_manager.cpp:230–232`）。

### 3.4 Version 属性的两个来源

| 场景 | 来源 | 代码位置 |
|---|---|---|
| 上传的镜像 tarball | 包内 `MANIFEST` 文件 | `image_manager.cpp:128/151/174/197/201` |
| 已安装/运行版本 | 各只读分区 `/etc/os-release` 的 `VERSION_ID=` / `EXTENDED_VERSION=` / `OPENBMC_TARGET_MACHINE=` | `version.cpp:156–224`、`item_updater.cpp:305/346` |

`images.hpp:14–17` 定义镜像文件清单，供校验决定要验哪些文件：

```cpp
const std::vector<std::string> bmcImages = {"image-kernel", "image-rofs",
                                            "image-rwfs", "image-u-boot"};
const std::string bmcFullImages = {"image-bmc"};
```

---

## 4. 阶段二（另一条路）：Update fd 接口（update_manager.cpp）

当 meson option `software-update-dbus-interface` 启用时（默认），走 D-Bus 直接传文件描述符，不再依赖 TFTP。

### 4.1 触发方示例（usb/usb_manager.cpp:82–108）

```cpp
sdbusplus::client::xyz::openbmc_project::software::Update<> updater(bus, service, objPath);
updater.start_update(fd, ApplyTime::OnReset);   // L101-103
```

service 为 `xyz.openbmc_project.Software.Manager`，objPath 从 `/xyz/openbmc_project/software/bmc/updateable` 的 association endpoints 取得。

### 4.2 服务端方法（update_manager.cpp:227–251）

```cpp
sdbusplus::object_path Manager::startUpdate(
    sdbusplus::message::unix_fd image,
    ApplyTimeIntf::RequestedApplyTimes applyTime) override;   // L227
{
    id = Version::getId(std::to_string(randomGen()));
    objPath = "/xyz/openbmc_project/software/" + id;
    itemUpdater.createActivationWithApplyTime(id, objPath, applyTime); // 先建 NotReady 的 Activation
    dup(image);
    ctx.spawn(processImage(newFd, applyTime, id, objPath));
    return objPath;
}
```

对应 D-Bus 方法 `xyz.openbmc_project.Software.Update.StartUpdate`，签名 `(unix_fd image, RequestedApplyTimes applyTime) -> object_path`。`applyTime` 取 `Immediate` / `OnReset`。

### 4.3 fd 版 processImage（update_manager.cpp:59–225）

与 §3.2 类似，但解包用 `softwareUtils::unTar()`（`software_utils.cpp:13–42`，`execlp("tar", "tar", "-xf", "-", "-C", dir, "--no-same-owner", nullptr)`）；最后调 `itemUpdater.verifyAndCreateObjects()`（L200–202）并按需 `requestActivation()`（L216–220）。

---

## 5. 阶段三：Activation 与签名校验（item_updater.cpp / activation.cpp）

### 5.1 监听 InterfacesAdded（item_updater.hpp:97–105）

```cpp
versionMatch = std::make_unique<sdbusplus::match>(bus,
    MatchRules::interfacesAdded() +
        MatchRules::path("/xyz/openbmc_project/software"),
    std::bind(std::mem_fn(&ItemUpdater::createActivation), this, _1));
```

`ItemUpdater::createActivation()`（`item_updater.cpp:42–139`）解析信号里的 `Purpose`/`Version`/`Path`/`ExtendedVersion`/`Names`，从路径尾段取 versionId，调 `verifyAndCreateObjects()`（L135）。

### 5.2 建 Activation（item_updater.cpp:158–206）

`validateSquashFSImage()`（L583–605）检查 tarball 里有 `image-bmc` 或四个分区镜像 → `ready` → 设 `ActivationState::Ready`，并创建 `xyz.openbmc_project.Software.Activation` 对象（L197–200）。

### 5.3 激活是写属性，不是调方法（activation.cpp:269–290）

```cpp
auto Activation::requestedActivation(RequestedActivations value)    // L269
{
    if (value == Active && requestedActivation() != Active &&
        (activation() == Ready || activation() == Failed)) {
        Activation::activation(Activations::Activating);           // L285-286
    }
    return softwareServer::Activation::requestedActivation(value);
}
```

`xyz.openbmc_project.Software.Activation` 接口**没有** `activate()` 方法——客户端写 `RequestedActivation = Active` 属性触发。

### 5.4 activation(Activating) 主流程（activation.cpp:81–174）

```cpp
if (value == Activating) {                                          // L89
#ifdef WANT_SIGNATURE_VERIFY
    if (!verifySignature(uploadDir / versionId, SIGNED_IMAGE_CONF_PATH)) {  // L93
        report<InvalidSignatureErr>();
        if (parent.control::FieldMode::fieldModeEnabled()) return Failed;   // L103
    }
#endif
    minimum_ship_level::verify(versionStr);                          // L109
    // 建 ActivationProgress(10) / ActivationBlocksTransition
    parent.freeSpace(*this);                                         // L146 清理旧版本
    subscribeToSystemdSignals();                                     // L149 监听 JobRemoved
    flashWrite();                                                    // L151 ★ 写硬件
    ...
}
```

`verifySignature()`（L331–340）构造 `phosphor::software::image::Signature(imageDir, confDir)` 并调 `verify()`。`SIGNED_IMAGE_CONF_PATH = /etc/activationdata/`。

### 5.5 签名校验实现（image_verify.cpp）

**类**：`phosphor::software::image::Signature`（`image_verify.hpp:122–273`）。

构造函数（L40–55）从 MANIFEST 读 `KeyType`（L46）、`HashType`（L47）、`purpose`（L50–53）、PQ 算法（L54）。

两级信任：
- 系统级 key：`getAvailableKeyTypesFromSystem()`（L57–91）遍历 `/etc/activationdata/`，文件名 `hashfunc` / `publickey` 的父目录为 keyType（如 `OpenBMC`、`GA`）；
- 镜像级 key：`<imageDir>/publickey`。

`Signature::verify()`（L217–359）：
1. `systemLevelVerify()`（L224，实现 L361–467）：用系统公钥验 `MANIFEST.sig` 与 `publickey.sig`（L397–403）；
2. 镜像分区校验（L230–266）：先试整包 `image-bmc`（L237），失败退回 `bmcImages` 四分区（L250–254）；
3. 可选镜像逐个校验（L268–324）；
4. `verifyFullImage()`（L326，实现 L146–215）：仅 `purpose == BMC` 时把 8 个 `.sig` 用 `utils::mergeFiles` 合并成 `/tmp/image-full`（L167）再验；
5. 汇总判定必须至少找到 BMC 或 optional 文件且验证通过（L332–348）。

**底层 OpenSSL 原语** `verifyFile()`（L469–563）：

```cpp
createPublicKey(publicKey)              // L485, L565-588: BIO_new_mem_buf + PEM_read_bio_PUBKEY
EVP_MD_CTX_new()                        // L493
OpenSSL_add_all_digests();              // L496
EVP_get_digestbyname(hashFunc.c_str()); // L499
EVP_DigestVerifyInit(ctx, nullptr, hashStruct, nullptr, pkey); // L507-508
EVP_DigestVerifyUpdate(ctx, dataPtr(), size);  // L527，数据文件用 mmap（L590-607）
EVP_DigestVerifyFinal(ctx, signaturePtr, size); // L545-546，1=通过 0=不匹配 <0=错误
```

> commit `c4e10f8a` 的改动特征：验签失败路径全部改为 `return false`，不再 `assert`（L227/244/263/293/318/329/335/344/352–357）。

---

## 6. 阶段四：写硬件（flash.hpp + static/ubi/mmc/flash.cpp）

### 6.1 抽象基类（flash.hpp:18–39）

```cpp
class Flash {
    virtual void flashWrite() = 0;                              // L33
    virtual void onStateChanges(sdbusplus::message_t& msg) = 0;  // L38
};
```

`class Activation : public ActivationInherit, public Flash`（`activation.hpp:185`）。三种布局各实现一个 `flashWrite()`。

### 6.2 STATIC 布局（static/flash.cpp:16–67）

```cpp
constexpr auto PATH_INITRAMFS = "/run/initramfs";             // L16
void Activation::flashWrite()                                  // L32
{
    fs::path toPath(PATH_INITRAMFS);                            // L52
    for (const auto& bmcImage : parent.imageUpdateList)        // L54
        fs::copy_file(fromPath / bmcImage, toPath / bmcImage);
}
```

**关键**：C++ 侧并不直接写 `/dev/mtd`——只是把 `image-bmc` 等文件拷到 `/run/initramfs`，真正烧录在重启时由 initramfs 的 updater 脚本完成（不在本仓库）。唯一直接写 mtd 的 static 路径是双镜像服务的 `flashcp ... /dev/mtd/alt-bmc`（`static/obmc-flash-bmc-alt@.service.in`）。

### 6.3 UBI 布局（ubi/flash.cpp:15–95）

`flashWrite()`（L15–29）启动两个 systemd service：`obmc-flash-bmc-ubirw.service`、`obmc-flash-bmc-ubiro@<versionId>.service`，后者依次执行：

```ini
obmc-flash-bmc createenvbackup
obmc-flash-bmc ubiro {RO_MTD} rofs-%i %i
obmc-flash-bmc ubikernel {KERNEL_MTD} kernel-%i %i
obmc-flash-bmc mtduboot u-boot %i
```

底层 `obmc-flash-bmc` 脚本函数：

| 函数 | 行号 | 关键命令 |
|---|---|---|
| `findmtd` | 26–31 | `grep -xl "$1" /sys/class/mtd/*/name` |
| `ubi_rw` | 129–146 | `ubimkvol /dev/ubi${rw} -N rwfs -s <size>` + `fw_setenv rwfs_size` |
| `ubi_ro` | 148–188 | `ubimkvol ... --type=static` + `set_flashid` |
| `ubiupdatevol` 封装 | 200–205 | `ubiupdatevol /dev/ubi${id} <img>` |
| `ubi_block` | 191–198 | `ubiblock --create /dev/ubi${id}` → `/dev/ubiblockX_Y` |
| `mtd_write` | 400–404 | `flashcp -v <img> /dev/<mtd>`（写 u-boot） |

`onStateChanges()`（ubi/flash.cpp:31–95）按 `rwVolumeCreated`/`roVolumeCreated`/`ubootEnvVarsUpdated` 三个标志推进进度（+20/+50/…），齐全后 `onFlashWriteSuccess()`。

### 6.4 MMC 布局（mmc/flash.cpp:17–81）

`flashWrite()` 启动 `obmc-flash-mmc@<versionId>.service`。脚本 `mmc_update()`（obmc-flash-bmc:577–627）：

```bash
echo 0 > /sys/block/mmcblk0boot0/force_ro                          # L583
dd if=/tmp/images/<ver>/image-u-boot of=/dev/mmcblk0boot0          # L584
zstd -d -c .../image-kernel | dd of=/dev/disk/by-partlabel/boot-${label}  # L593
zstd -d -c .../image-rofs   | dd of=/dev/disk/by-partlabel/rofs-${label}  # L598
sfdisk --part-label /dev/mmcblk0 <n> rofs-${label}; partprobe      # L600-604
set_flashid "${label}"                                             # L626
```

A/B 由 `/dev/disk/by-partlabel/rofs-a` / `rofs-b` 的 readlink 与 root 挂载点比较决定（`mmc_get_secondary_label`, L526–554）。

### 6.5 obmc-flash-bmc 脚本（768 行 bash）

入口 `case "$1" in`（L675–768）支持：`mtduboot`、`ubirw`、`ubiro`、`ubikernel`、`ubiremove`、`ubicleanup`、`ubisetenv`、`ubiremount`、`createenvbackup`、`updateubootvars`、`rebootguardenable/disable`、`mirroruboot`、`mmc*` 等子命令。由 C++ 通过 systemd D-Bus `StartUnit` 调用（如 `activation.cpp:346–359`）。

---

## 7. 阶段五：收尾、重启与 A/B 切换

### 7.1 成功回调（activation.cpp:176–224）

```cpp
void Activation::onFlashWriteSuccess()
{
    // 进度 100、释放 ActivationBlocksTransition、取消 systemd 订阅
    storePurpose();
    create RedundancyPriority(..., 0);
    if (!useUpdateDBusInterface) deleteImageManagerObject();  // L226-267
    create active/updateable association;
    if (checkApplyTimeImmediate()) rebootBmc();               // L210-214
    activation(Active);                                       // L223
}
```

### 7.2 reboot 与 reboot-guard

`Activation::rebootBmc()`（activation.cpp:468–484）：

```cpp
auto method = bus.new_method_call(SYSTEMD_BUSNAME, SYSTEMD_PATH,
                                  SYSTEMD_INTERFACE, "StartUnit");
method.append("force-reboot.service", "replace");
bus.call(method);
```

`force-reboot.service.in`：

```ini
[Unit]
Requires=reboot-guard-disable.service
After=reboot-guard-disable.service
[Service]
Type=oneshot
ExecStart=/sbin/reboot
```

`ActivationBlocksTransition`（activation.hpp:126–162）：构造时 `enableRebootGuard()`（activation.cpp:342–350），析构时 `disableRebootGuard()`（L352–360）。脚本实现在 `obmc-flash-bmc:429–450`，用 systemd drop-in 写 `RefuseManualStart=yes` 阻止刷写期间重启/关机。

### 7.3 A/B 双镜像

- 槽位检测：`bmc/detect-slot-aspeed` 读 `/sys/class/watchdog/watchdog1/access_cs0`，结果写入 `/run/media/slot`；`ItemUpdater::getRunningSlot()`（item_updater.cpp:995–1001）读取它。
- 优先级：`processBMCImage()`（L402–416）按 `functional && slot==0` 或 `!functional && slot==1` 设 `priority=0`。
- 备用芯片：`static/flash.cpp:34–47` 若运行在 secondary，启动 `obmc-flash-bmc-alt@<id>.service`（`flashcp /tmp/images/<id>/image-bmc /dev/mtd/alt-bmc` + `reset-cs0-aspeed`）。
- U-Boot 变量：`update_env_vars()`（obmc-flash-bmc:412–425）设 `kernelname=kernel-<id>`、`ubiblock=<X,Y>`、`root=/dev/ubiblock...`；MMC 用 `fw_setenv bootside <label>`（L643–646）。
- 看门狗回退：`set_wdt2bite()`（L83–91）设 `wdt2bite`/`bootalt`，启动失败自动切边。

### 7.4 side-switch 兜底（side-switch/side_switch.cpp:237–271）

```cpp
int main() {
    if (!sideSwitchNeeded(bus)) return 0;    // L243
    if (!powerOffSystem(bus)) return 0;      // L249 关机并等 host off（最多 240s）
    setAutoPowerRestart(bus);                // L255 设一次性 always-on
    rebootTheBmc(bus);                       // L262 重启 BMC
}
```

`sideSwitchNeeded()`（L15–124）读 functional association 的唯一路径 → 其 `RedundancyPriority.Priority`；若非 0 且枚举到更优版本则返回 true。触发时机由 `phosphor-bmc-side-switch.service` 控制在"软件服务起来后、主机启动前"（`After=Software.BMC.Updater.service` / `Before=obmc-host-start-pre@0.target`）。

---

## 8. common/ 新框架与 bmc/ 的关系

**关键结论：两者没有继承或组合关系，是并行实现。** 全仓库 grep 确认 `bmc/` 下无任何文件 include `software_manager.hpp` / `software.hpp` / `software_update.hpp` / `device.hpp`。

| 维度 | bmc/ 老路径 | common/ 新框架 |
|---|---|---|
| D-Bus 绑定 | `sdbusplus::server::object_t<...server::...>` | `sdbusplus::aserver::...`（CRTP + async） |
| 配置来源 | 固定路径 + MANIFEST | EntityManager（`/xyz/openbmc_project/inventory`） |
| 核心类 | `ItemUpdater` / `Activation` / `Manager` | `SoftwareManager` / `Software` / `SoftwareUpdate` / `Device` |
| 使用者 | BMC 自身固件 | `cpld/`、`i2c-vr/`、`spi-flash/`、`tpm/`、`eeprom-device/` |

新框架核心类：

- `phosphor::software::manager::SoftwareManager`（`common/include/software_manager.hpp:24–89`）：纯虚 `initDevice()`（L51–53），`initDevices()`（`common/src/software_manager.cpp:24`）从 EntityManager 发现配置；
- `phosphor::software::Software`（`common/include/software.hpp:35–131`）：私有继承 `SoftwareActivation`；
- `phosphor::software::update::SoftwareUpdate`（`common/include/software_update.hpp:17–41`）：`method_call(start_update_t, image, applyTime)`（`common/src/software_update.cpp:36–113`），`ctx.spawn(device.startUpdateAsync(...))`（L98–106）；
- 实际继承示例：`cpld/cpld_software_manager.hpp:8` → `class CPLDSoftwareManager : public phosphor::software::manager::SoftwareManager`。

命名空间同为 `phosphor::software::update`，但一个是 `Manager`（bmc/update_manager.hpp），一个是 `SoftwareUpdate`（common/include/software_update.hpp），互不相关。

---

## 9. 关键文件速查索引

| 功能点 | 文件 | 函数 / 行号 |
|---|---|---|
| TFTP 下载 | `bmc/download_manager.cpp` | `downloadViaTFTP` L34；`execl tftp` L84 |
| inotify 监听 | `bmc/watch.cpp` | 构造 L30；`callback` L82–119 |
| 解包 + 建对象 | `bmc/image_manager.cpp` | `processImage` L82；`unTar` L261 |
| id 计算（SHA512） | `bmc/version.cpp` | `getId` L104–127 |
| Version 对象接口 | `bmc/version.hpp` | `VersionInherit` L24–30 |
| fd 更新入口 | `bmc/update_manager.cpp` | `startUpdate` L227；`processImage` L59 |
| 监听 InterfacesAdded | `bmc/item_updater.hpp` | L97–105 |
| 建 Activation | `bmc/item_updater.cpp` | `createActivation` L42；`verifyAndCreateObjects` L158 |
| 激活触发（属性） | `bmc/activation.cpp` | `requestedActivation` L269；`activation` L81 |
| 验签入口 | `bmc/activation.cpp` | `verifySignature` L331 |
| 签名验证实现 | `bmc/image_verify.cpp` | `verify` L217；`verifyFile` L469 |
| 写硬件抽象 | `bmc/flash.hpp` | `flashWrite` L33 |
| static 布局 | `bmc/static/flash.cpp` | `flashWrite` L32 |
| UBI 布局 | `bmc/ubi/flash.cpp` | `flashWrite` L15；`onStateChanges` L31 |
| MMC 布局 | `bmc/mmc/flash.cpp` | `flashWrite` L17；`onStateChanges` L26 |
| 底层脚本 | `bmc/obmc-flash-bmc` | 入口 `case` L675；`mmc_update` L577 |
| 成功收尾 | `bmc/activation.cpp` | `onFlashWriteSuccess` L176 |
| 强制重启 | `bmc/activation.cpp` | `rebootBmc` L468 |
| 切 A/B 槽位 | `bmc/side-switch/side_switch.cpp` | `main` L237；`sideSwitchNeeded` L15 |
| 新框架 Update | `common/src/software_update.cpp` | `method_call` L36–113 |

---

## 10. 一句话贯通

`tftp 下载到 /tmp/images`（或 USB/Redfish 用 `StartUpdate` 传 fd）→ `inotify IN_CLOSE_WRITE` 触发 `processImage()` 解包、读 MANIFEST、SHA512 算 id → 发 `InterfacesAdded` 建 `Version` 对象 → `ItemUpdater` 监听后建 `Activation(Ready)` → 客户端写 `RequestedActivation=Active` → `activation(Activating)` 用 `/etc/activationdata` 公钥验签 → `Flash::flashWrite()` 按 static/ubi/mmc 布局分发（拷 `/run/initramfs` 或启 `obmc-flash-*` service 调 `flashcp`/`ubiupdatevol`/`dd`）→ systemd `JobRemoved` 回调推进进度 → `onFlashWriteSuccess()` 置 `Activation=Active`、写 U-Boot 变量 → `force-reboot.service` 先解 guard 再 `/sbin/reboot` → 由 U-Boot 变量 / CS0 复位 / 看门狗完成 A/B 切边。
