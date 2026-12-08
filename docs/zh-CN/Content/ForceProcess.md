# 强制进程

_ForceProcess_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，用于让匹配的程序自动在指定沙盒中启动。例如：

```ini
[DefaultBox]
ForceProcess=iexplore.exe
ForceProcess=firefox.exe

[MailBox]
ForceProcess=outlook.exe
ForceProcess=cl?cke?.exe
```

前两条会把 Internet Explorer 与 Firefox 强制到 `DefaultBox` 中。其余条目则把 Outlook 以及 `clicker.exe`、`clicked.exe` 这类可执行文件名强制到 `MailBox` 中。

不含 `*` 的条目按不区分大小写的方式与可执行文件名匹配，并可用 `?` 匹配单个字符。在当前运行时中，含 `*` 的条目改为按不区分大小写的模式与规范化后的完整可执行文件路径匹配。因此 `App*.exe` 这类仅含文件名的模式，语义与早期的仅按名称匹配并不相同；精确的可执行文件名已经足够时，优先使用精确名称。

_ForceProcess_ 只在程序从沙盒外启动时生效。以沙盒内方式显式启动的程序，或由已在沙盒中的程序启动的程序，不会重新应用该设置。

<div id="immersive-applications"></div>

## 沉浸式应用程序

默认情况下，普通的 _ForceProcess_ 或 [强制文件夹](ForceFolder.md) 规则选定沙盒之后，如果 Sandboxie 判定所得进程属于沉浸式（immersive）/ AppContainer 应用程序，就会放弃该选择。下面的全局设置可以让这些强制规则对这类进程生效：

```ini
[GlobalSettings]
AllowForceImmersive=y
```

`AllowForceImmersive` 默认为 `n`，它不是按沙盒的设置，SandMan 也没有专门的控件。启用它并不保证对所有 AppContainer、UWP 或其它沉浸式应用程序都兼容。关于由此产生的启动行为与限制，参见 [强制文件夹](ForceFolder.md#immersive-applications)。

<div id="rule-order"></div>

## 规则顺序

Sandboxie 会先拿可执行文件所在目录比对 _ForceFolder_，然后再比对 _ForceProcess_。针对工作目录与文档参数的 _ForceFolder_ 检查发生得更晚，位于 _ForceProcess_ 之后，因此 _ForceFolder_ 并非在所有情况下都无条件优先。

<div id="user-interfaces"></div>

## 用户界面

在 SandMan 中，打开 **沙盒选项 > 程序控制 > 强制沙盒化程序**，用 **强制沙盒化程序** 维护列表。同一页面还提供 **强制子进程**、**强制沙盒化目录**、**移除** 与 **显示模板** 控件。

Sandboxie Control（Classic）提供相关的 [沙盒设置 > 程序启动 > 强制程序](ProgramStartSettings.md#强制程序)页面。

<div id="version-history"></div>

## 版本历史

`AllowForceImmersive` 于 Sandboxie Plus 1.16.0 / Classic 5.71.0 引入。_ForceProcess_ 早于当前的版本元数据，其中没有记录它的引入版本。

<div id="related-pages"></div>

## 相关页面

- [强制文件夹](ForceFolder.md)
- [程序设置](ProgramSettings.md#页面-1)
- [Sandboxie Ini](SandboxieIni.md)
