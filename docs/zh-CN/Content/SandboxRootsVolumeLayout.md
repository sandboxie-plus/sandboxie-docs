# 沙盒根目录与卷布局

Sandboxie 分别用不同的根来存放沙盒的文件容器、挂载的注册表配置单元和命名对象命名空间。下面这些设置只选定位置与布局，本身并不授予对宿主文件、注册表项或 IPC 对象的访问权。文中给出的路径都是默认值，并不代表每个已配置沙盒一成不变的情况。

## 三个沙盒根

| 根 | 默认值 | 用途 |
| --- | --- | --- |
| [`FileRootPath`](FileRootPath.md) | `\??\%SystemDrive%\Sandbox\%USER%\%SANDBOX%` | 存放重定向文件和 `RegHive` 的文件容器。 |
| [`KeyRootPath`](KeyRootPath.md) | `\REGISTRY\USER\Sandbox_%USER%_%SANDBOX%` | 该配置单元挂载到的注册表位置。 |
| [`IpcRootPath`](IpcRootPath.md) | `\Sandbox\%USER%\%SANDBOX%\Session_%SESSION%` | 沙盒化命名对象的 NT 命名空间根；默认值中包含会话。 |

根路径字符串会针对该沙盒展开并规范化，包括把合适的 DOS 文件路径转换为 NT 路径，以及去掉重复或末尾的反斜杠。常用的替换项有 `%SANDBOX%`、`%USER%`（或 `%USERNAME%`）、`%SID%` 和 `%SESSION%`；文件位置还可以使用 `%SystemDrive%`、`%SBIEHOME%` 以及相应的 shell 文件夹变量。在这条根路径展开路径中，`%BOXNAME%` **不是** `%SANDBOX%` 受支持的别名。展开本身也不会让一个随意的注册表、IPC 或文件根值变得有效。

## 文件根的确定与旧设置回退

Sandboxie 先查找有效的 `FileRootPath`。只有找不到时，它才去查找有效的、已弃用的 [`BoxRootFolder`](BoxRootFolder.md)，在其后追加 `\Sandbox\<沙盒名>`，并以此为文件根。如果两者都不存在，则使用上面的内置默认值。“有效”包括沙盒自身的设置、适用的已启用模板，以及 `[GlobalSettings]` 回退：例如全局的 `FileRootPath` 会胜过沙盒本地的 `BoxRootFolder`。新配置请使用 `FileRootPath`。

## 文件布局

在默认布局下，沙盒的文件根中可能包含：

```text
FileRootPath\
  drive\C\...                 C: 盘上的本地文件
  user\current\...           当前用户的配置文件文件
  user\all\...               共享/所有用户的配置文件文件
  user\public\...            公共配置文件文件（若有）
  share\server\share\...     网络共享文件
  RegHive                    沙盒化的注册表配置单元
```

其它驱动器按各自的盘符出现在下面。Windows 还可能维护与 `RegHive` 相关联的文件。[沙盒层级](SandboxHierarchy.md)页面介绍了常见的重定向示例；下面这些设置可以改变文件一侧的文件夹名称，但不改变应用所使用的宿主路径。

## 用户配置文件布局

[`SeparateUserFolders`](SeparateUserFolders.md)默认值为 `y`。启用后，Sandboxie 把识别出的配置文件路径映射到可移植的 `user\current`、`user\all`，以及可用时的 `user\public` 位置。设为 `n` 时，它不初始化这些特殊的配置文件映射，于是普通的本地配置文件路径就按驱动器布局走，例如 `drive\C\Users\...`。这不会改变 Windows 的配置文件或帐户权限。

<div id="drive-identity-in-the-sandbox"></div>

## 沙盒内的驱动器标识

`UseVolumeSerialNumbers` 默认值为 `n`。设为 `y` 时，已知的盘符后面会跟上能读取到的 Windows 文件系统卷序列号：例如 `drive\C` 变成 `drive\C~1234-ABCD`。盘符仍保留在名称中；如果序列号无法读取或为零，就不加后缀。这有助于区分重复使用同一盘符的可移动卷，但并不保证杜绝一切冲突，也不是安全边界。它不使用物理磁盘的固件序列号，也不隐藏磁盘标识或改变 `share` 布局。

<div id="volumes-without-drive-letters"></div>

## 没有驱动器号的卷

`UseVolumeGuidWhenNoLetter` 默认值为 `n`。对于挂载在目录上、但没有分配盘符的卷，默认布局会把第一个挂载目录作为该卷在沙盒中的位置，并把它其余的挂载点也映射到那里。设为 `y` 时，Sandboxie 可以改用 `drive\{volume-guid}` 形式的文件夹，并把挂载目录映射过去。常规的盘符映射仍然优先；这个 GUID 设置并不是为所有驱动器换用新布局。其结果取决于 Windows 暴露的卷与挂载点信息。

## 更改根或布局

更改根或布局设置，只是改变今后操作查找或放置沙盒数据的位置；它**不会**自动搬移已有的内容。尤其是，在已有内容的沙盒上切换 `SeparateUserFolders` 或 `UseVolumeSerialNumbers`，可能把文件留在原来的文件夹名下。沙盒非空时，SandMan 会禁用这两个复选框。请在空沙盒上使用布局选项。如果已有数据必须保留，请另行处理；改动这些设置不会迁移它。仅在配置中更改 `FileRootPath` 不会搬移旧的文件容器。在旧配置单元仍处于挂载状态时更改 `KeyRootPath`，也可能与正在使用的配置单元冲突。

恢复路径的映射依据沙盒当前识别出的布局；留在旧布局下的内容不会因为改动这些设置而被迁移。清理行为是另一个话题。

<div id="verbose-volume-checks"></div>

## 详细的卷检查

`EnableVerboseChecks` 默认值为 `n`。它的元数据和历史更新日志描述了一个可选的警告（`SBIE2227`），针对在所属卷上创建短文件名（8.3）的情况。在当前实现中，处理挂载配置单元的代码在卷检查之前传给 DOS 路径转换的是**注册表**根，而不是文件根。普通的 `KeyRootPath` 无法通过该转换，因此即使设置 `EnableVerboseChecks=y`，普通沙盒也走不到 8.3 测试和那条警告。不要把这项选项当作对文件容器所属卷的有效检查。如果通过特殊配置真的走到了该测试，它查询的是卷的短文件名创建状态，而不是某些 8.3 名称是否已经存在。

## 应用更改

根路径在 Sandboxie 构造沙盒路径信息时解析。三个 DLL 文件布局选项在沙盒化进程初始化其文件处理时读取。已初始化的进程不会仅仅因为配置改变就重建这些映射；请重启受影响的沙盒化进程，并避免就地改动已挂载或已有内容的沙盒。设备变更通知可以在进程内刷新盘符信息，但不会重新读取这些选项的值。

SandMan 在 **全局设置 > 高级配置 > Sandboxie 配置** 中提供全局根目录默认值，并在 **沙盒选项 > 高级选项 > 杂项 > 添加选项** 中提供逐沙盒的根条目。新建沙盒向导也会提供文件容器的位置选项。两个主要的文件布局复选框位于 **沙盒选项 > 文件选项** 下。`UseVolumeGuidWhenNoLetter` 和 `EnableVerboseChecks` 没有专门的复选框；可以通过高级配置手动录入。

## 版本历史

- `SeparateUserFolders=n` 在 Sandboxie Plus 0.2.2 / Classic 5.41.2 中加入。
- `UseVolumeSerialNumbers=y` 在 Plus 0.8.0 / Classic 5.50.0 中加入，用于避免混用重复使用同一盘符的可移动卷上的数据。
- `EnableVerboseChecks=y` 在 Plus 1.7.2 / Classic 5.62.2 中成为历史 `SBIE2227` 检查的开启方式；上述当前运行时的限制优先于那段历史描述。
- 在新的无盘符布局被回退之后，`UseVolumeGuidWhenNoLetter=y` 在 Plus 1.13.1 / Classic 5.68.1 中成为 GUID 布局的开启方式。

## 相关页面

- [文件根路径](FileRootPath.md)、[沙盒根文件夹](BoxRootFolder.md)、[注册表根路径](KeyRootPath.md)和 [IPC 根路径](IpcRootPath.md)分别介绍各个根设置。
- [分隔用户文件夹](SeparateUserFolders.md)和[沙盒层级](SandboxHierarchy.md)更详细地说明常规文件布局。
- [Sandboxie Ini](SandboxieIni.md)说明沙盒与全局配置。
