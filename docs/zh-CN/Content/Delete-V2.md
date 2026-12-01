# 虚拟化方案 V1 与 V2

Sandboxie 支持两套虚拟化方案 V1 与 V2，用于跟踪沙盒内被删除或重命名的文件、文件夹和注册表项。两者的区别在于 Sandboxie 如何记录这些变更，以及如何呈现由此得到的沙盒视图。

通常情况下，这些变更不会改动原始宿主数据。`OpenFilePath` 或 `OpenKeyPath` 这类直接访问规则属于例外：无论选用哪套方案，它们都允许改动实际的宿主数据。

<div id="settings"></div>

## 设置

文件系统方案与注册表方案在 [Sandboxie.ini](SandboxieIni.md) 中独立选择：

```ini
UseFileDeleteV2=y
UseRegDeleteV2=y
```

`UseFileDeleteV2` 选择 V2 文件系统方案；`UseRegDeleteV2` 选择 V2 注册表方案。把任一选项设为 `n` 即在该子系统上选择 V1。这两个选项可以按沙盒设置，也可以从 `[GlobalSettings]` 继承；沙盒级别的显式 `n` 可以覆盖全局的 `y`。

<div id="version-1"></div>

## 版本 1

较旧的 V1 方案仍受支持。对于文件和目录，Sandboxie 用一个带特殊**创建时间**标记的沙盒侧占位对象来表示删除。当宿主支撑的目录被删除时，沙盒侧的目录可以保留为带标记的占位对象；宿主目录不受改动。V1 在解析受影响的路径时还会检查沙盒侧的父级标记。

注册表 V1 使用另一种表示方式：被删除的沙盒侧注册表项通过其**最后写入时间**标记。而被删除的注册表值则以一个带特殊类型的沙盒侧值来表示。因此不应把文件、项和值理解为共用同一种占位对象。

<div id="version-2"></div>

## 版本 2

V2 把路径状态与常规的沙盒文件、注册表对象分开保存：

| 子系统 | 设置 | 运行时维护的状态文件 |
| --- | --- | --- |
| 文件系统 | `UseFileDeleteV2=y` | `FilePaths.dat` |
| 注册表 | `UseRegDeleteV2=y` | `RegPaths.dat` |

在文件系统一侧，`FilePaths.dat` 记录已删除路径的状态和重定位映射。删除操作可以在该元数据中标记某个路径，路径查找也能识别已删除的父级。重定位映射帮助 Sandboxie 在沙盒内被重命名的位置继续呈现底层的宿主内容，尤其是宿主支撑的文件夹在沙盒内被重命名时。并非每次重命名都需要这样的映射。

在注册表一侧，`RegPaths.dat` 记录**项和值**的删除状态，以及项的重定位映射。注册表 V2 提供的是 Sandboxie 受支持的沙盒内 `NtRenameKey` 路径所使用的重定位处理。这两个数据文件都不是 INI 设置，也不是供手工编辑的文件。

这两个文件属于沙盒内容。不要为了改变方案或重置个别删除项而手工编辑或删除非空沙盒中的它们。它们在新初始化的 V2 沙盒中缺席，本身并不意味着 V2 被禁用；Sandboxie 会在需要时创建缺失的状态文件。

<div id="rename-compatibility"></div>

## 重命名兼容性

V1 基于标记的层级在沙盒内某些重命名之后，可能会丢失对宿主内容的预期视图。例如有一个被报告的情形：在沙盒内重命名宿主支撑的文件夹后，在新名称下看不到它的宿主侧子项。V2 的文件系统重定位状态处理的就是这一类情形。注册表 V2 同样启用了 Sandboxie 的沙盒内项重命名处理。这并不意味着每一次 V1 重命名都会失败，也不意味着每次重命名都会生成重定位元数据。

<div id="raw-settings-and-sandmans-paired-scheme"></div>

## 原始设置与 SandMan 的成对方案

原始配置可以混用两套方案，例如文件系统用 V2 而注册表用 V1。SandMan 的 **虚拟化方案（Virtualization scheme）** 控件则把二者作为一个整体处理：

| SandMan 显示 | 沙盒/全局 `UseFileDeleteV2` | 沙盒/全局 `UseRegDeleteV2` |
| --- | --- | --- |
| 版本 1 | `n` | `n` |
| 版本 2 | `y` | `y` |
| 不确定 | 值不同 | 值不同 |

该表描述的是 SandMan 读取沙盒直接值并显式回退到 `[GlobalSettings]` 的结果，不一定对应沙盒节中真的写了两行。这个界面查询不包含已启用模板的值；因此当模板提供了其中任一设置时，运行时的有效配置可能与之不同。选择版本 2 会把两个设置都写为 `y`。选择版本 1 时，如果其全局回退本就为假，则移除本地设置；若需要覆盖全局的 `y`，则写入显式的本地 `n`。

<div id="two-different-defaults"></div>

### 两个不同层面的默认值

这些默认值作用在不同层面：

* **运行时回退：** 当有效的 `UseFileDeleteV2` 或 `UseRegDeleteV2` 值缺席时，Sandboxie 运行时对该设置使用 `false`，即在该子系统上选择 V1。
* **新建沙盒向导：** 当前 SandMan 在创建沙盒时初始选择**版本 2**，并按该选择写入两个 V2 设置。向导可以为后续沙盒记住用户选定的方案默认值，因此改过该默认值的用户可能得到预选的版本 1。

因此，没有任何有效 V2 设置的沙盒使用 V1，而新建的 SandMan 沙盒通常带有显式的 V2 设置。V2 是向导的初始选择，**不是**底层「设置缺席时」的默认值。

<div id="changing-the-scheme-in-sandman"></div>

## 在 SandMan 中更改方案

打开 **沙盒选项 > 文件选项 > 沙盒结构 > 虚拟化方案（Sandbox Options > File Options > Box Structure > Virtualization scheme）**。SandMan 提供**版本 1** 与**版本 2**，当它对沙盒与全局的文件、注册表选择不一致时显示**不确定**。

> [!WARNING]
> 只有沙盒为空时 SandMan 才会启用该方案控件。请先清空沙盒，再通过 SandMan 更改方案。直接改动已填充沙盒的原始 INI 设置，并不是对其既有删除与重定位状态的就地转换。

这些设置在沙盒化进程初始化其文件与注册表处理时读取。更改方案后请重启受影响的沙盒化进程；通常不需要重启 SandMan、服务或驱动程序。SandMan 仍把 V1 作为兼容选项提供。

<div id="snapshots"></div>

## 快照

V2 状态属于沙盒内容，也包括快照处理。快照创建会包含可用的 `FilePaths.dat` 与 `RegPaths.dat` 数据文件，快照合并在文件系统 V2 路径状态上有专门处理。本页不规定手工操作这些文件；快照操作参见[沙盒快照（适用于 Sandboxie Plus）](../PlusContent/BoxSnapshots.md)。

<div id="version-history"></div>

## 版本历史

| 版本 | 变更 |
| --- | --- |
| Sandboxie Plus 1.1.0 / Classic 5.56.0 | 引入 V2 设置与状态文件、文件系统文件夹重命名改进，以及配合注册表 V2 的沙盒内 `NtRenameKey` 支持。 |
| Sandboxie Plus 1.8.2 / Classic 5.63.2 | 修复了一个已报告的 `UseRegDeleteV2=y` 兼容性问题。 |
| Sandboxie Plus 1.10.1 / Classic 5.65.1 | 使 `FilePaths.dat` 通常持久保存盘符路径，同时保留对旧 NT 路径条目的兼容性。 |

<div id="related-pages"></div>

## 相关页面

* [Sandboxie Ini](SandboxieIni.md)
* [沙盒快照（适用于 Sandboxie Plus）](../PlusContent/BoxSnapshots.md)
