# 强制文件夹

_ForceFolder_ 是 [Sandboxie.ini](SandboxieIni.md) 中的一项沙盒设置，用于让匹配的程序自动在指定沙盒中启动。普通的文件夹条目作用于该文件夹及其子文件夹中的程序。例如：

```ini
[DefaultBox]
ForceFolder=C:\Download
ForceFolder=E:\
```

第一条会把从 `C:\Download` 或其任一子文件夹启动的程序强制到 `DefaultBox` 中。第二条作用于从 `E:` 盘启动的程序。文件夹匹配不区分大小写。

<div id="what-is-matched"></div>

## 匹配的内容

在常规的强制规则求值过程中，Sandboxie 先拿可执行文件所在目录比对 _ForceFolder_。如果这一步没有选定沙盒，再比对 [强制进程](ForceProcess.md)。如果两次比对都没有选定沙盒，还会拿有效工作目录与文档参数去比对 _ForceFolder_。当被求值的进程本身就是 Sandboxie 的 `Start.exe` 时，后两项检查会被跳过。

普通的文件夹条目按递归路径前缀匹配。含 `*` 的条目改为按通配符模式与规范化后的目录路径匹配。`?` 字符本身不会把 _ForceFolder_ 条目切换成通配符匹配；只有当同一条目里同时含 `*` 时，它才作为通配符参与匹配。需要按可执行文件名选择时，请使用 [强制进程](ForceProcess.md)。

<div id="shortcuts"></div>

## 快捷方式

仅把一个快捷方式放在强制文件夹中，并不会强制位于该文件夹之外的目标程序。只要目标程序的可执行文件目录、有效工作目录或文档参数匹配某条 _ForceFolder_ 规则，它仍然可以被强制。

<div id="immersive-applications"></div>

## 沉浸式应用程序

默认情况下，普通的 _ForceFolder_ 或 _ForceProcess_ 规则选定沙盒之后，如果 Sandboxie 判定所得进程属于沉浸式（immersive）/ AppContainer 应用程序，就会放弃该选择。在普通的非沙盒化父进程情形中，这项检查不会终止该进程；该进程会继续运行，只是不会经由这条路径被强制进所选沙盒。其它独立的启动策略仍可能影响最终结果。

高级全局设置 `AllowForceImmersive` 可以让这些强制规则对这类进程生效：

```ini
[GlobalSettings]
AllowForceImmersive=y
```

默认值为 `n`。该设置属于全局设置，而不是按沙盒设置，SandMan 目前也没有为它提供专门的控件。启用该设置并不保证对所有 AppContainer、UWP 或其它沉浸式应用程序都兼容。

<div id="rule-order"></div>

## 规则顺序

对于可执行文件路径，匹配的 _ForceFolder_ 规则会先于 _ForceProcess_ 被检查。针对工作目录与文档参数的 _ForceFolder_ 检查发生得更晚，位于 _ForceProcess_ 之后，因此 _ForceFolder_ 并非在所有情况下都无条件优先。

<div id="user-interfaces"></div>

## 用户界面

在 SandMan 中，打开 **沙盒选项 > 程序控制 > 强制沙盒化程序**，用 **强制沙盒化目录** 维护列表。同一页面还提供 **强制沙盒化程序**、**强制子进程**、**移除** 与 **显示模板** 控件。

Sandboxie Control（Classic）提供相关的 [沙盒设置 > 程序启动 > 强制文件夹](ProgramStartSettings.md#强制文件夹)页面。

<div id="version-history"></div>

## 版本历史

`AllowForceImmersive` 于 Sandboxie Plus 1.16.0 / Classic 5.71.0 引入。_ForceFolder_ 早于当前的版本元数据，其中没有记录它的引入版本。

<div id="related-pages"></div>

## 相关页面

- [强制进程](ForceProcess.md)
- [Sandboxie Ini](SandboxieIni.md)
