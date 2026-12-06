<div id="onboxterminate"></div>

# 沙盒终止时

`OnBoxTerminate` 通常会在 SandMan 观察到某个原本有活动进程的沙盒不再有任何活动进程时，运行配置好的宿主侧命令。它是 [Sandboxie.ini](SandboxieIni.md) 中的一项设置，自 1.13.1 / 5.68.1 起提供。这是 SandMan 的功能，不是 Sandboxie Control Classic 的触发器。[^1][^2]

<div id="syntax"></div>

## 语法

`OnBoxTerminate=<command line>`

每个条目指定一条命令行。要配置多条命令，请重复该设置。条目可以来自沙盒配置节、已启用的模板或 `[GlobalSettings]`。没有任何有效条目时，不会运行终止触发的命令。[^3]

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
OnBoxTerminate="C:\Tools\box-audit.exe" --closed "%BoxName%"
```

该示例在 `DefaultBox` 变为非活动状态之后运行一个由用户提供的审计工具。此可执行文件必须已经存在；它不是 Sandboxie 自带的工具。

受支持的展开变量包括 `%BoxName%`（沙盒名称）、`%BoxPath%`（沙盒文件根目录）与 `%SbieHome%`（Sandboxie 安装目录）。其它受支持的变量沿用 Sandboxie 的配置展开规则；参见[可展开变量](ExpandableVariables.md)。[^4]

可执行文件路径以及含空格的参数要加引号。命令直接启动，不经过隐式 shell。要运行批处理脚本，请显式调用命令解释器，例如 `OnBoxTerminate=cmd.exe /c C:\Scripts\box-closed.cmd`。命令继承 SandMan 的环境与工作目录；请使用显式路径，不要假定某个特定的工作目录。[^5]

<div id="when-it-runs"></div>

## 运行时机

正常的触发条件是从有一个或多个活动进程转变为活动进程数为零。它不会因为单个进程退出就触发，本身也不会终止任何东西。[^2]

该转变可能来自最后一个进程自然退出，也可能来自 **终止所有程序（Terminate All）** 且所有进程确实消失之后。如果此后沙盒中又启动了进程并再次变为非活动状态，触发器可以再次运行。[驻留进程](LingerProcess.md) 与 [引导进程](LeaderProcess.md) 会影响进程退出的时机，但它们本身不是独立的触发条件。

SandMan 在检查 [从不删除](NeverDelete.md) 与 [自动删除](AutoDelete.md) 之前运行这些命令。因此该触发不要求启用自动删除，从不删除也不会抑制它。如果满足自动删除条件，随后会进行恢复处理；如果清理继续进行，则接着在内容清理之前运行 [`OnBoxDelete`](OnBoxDelete.md)。[^3]

作为正常转变规则的一种例外，SandMan 的启动清理选项可以对一个活动进程数已经为零的沙盒调用同一个「沙盒已关闭」处理程序。这样即使刚刚并未观察到最后一个进程退出，也可能运行该触发器。活动进程数为零并不意味着沙盒中没有任何文件。[^6]

<div id="completion-and-failure-behavior"></div>

## 完成与失败行为

SandMan 依次展开并运行命令，每运行一个受跟踪的进程都会等待其结束后再继续。等待所跟踪的是原始进程，而不是它可能启动的所有后代进程。运行时间很长的命令会延迟后续的沙盒关闭处理。[^3][^5]

退出码非零不会否决自动删除：启动器只报告进程完成，并不检查该退出码。如果命令无法启动，「沙盒已关闭」处理仍会继续。不要把本触发器当作清理的强制执行条件。如果后续操作失败，已经执行过的命令不会回滚。[^3][^5]

<div id="host-side-execution-and-configuration-trust"></div>

## 宿主侧执行与配置信任

> [!WARNING]
> 命令在宿主上运行，位于触发该事件的那个沙盒之外。在启用或使用来自导入配置、模板和全局设置的触发器条目之前，请先检查它们。

命令继承 SandMan 的用户与安全上下文。它们不会自动提权，但如果 SandMan 本身已经提权，命令会继承该提权上下文。发起事件的沙盒自身的限制约束不了这些宿主侧命令。[^5]

<div id="sandman-interface"></div>

## SandMan 界面

打开 **沙盒选项（Sandbox Options） > 高级选项（Advanced Options） > 触发器（Triggers）**，为 **沙盒终止时（On Box Terminate）** 添加一个 **执行命令（Run Command）** 条目。支持多个条目。[^7]

<div id="related-pages"></div>

## 相关页面

- [SandMan 触发器](SandManTriggers.md)：共享的触发器配置与其它事件。
- [OnBoxDelete](OnBoxDelete.md)：内容清理之前的自动化。
- [自动删除](AutoDelete.md)：沙盒关闭后的自动清理。
- [沙盒删除与移除生命周期](SandboxRemoval.md)：内容清理与移除沙盒定义的区别。

[^1]: [1.13.1 / 5.68.1 发布记录与触发器引入](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L1378-L1382)。这一对版本号并不表示 Classic 支持该 SandMan 触发器。
[^2]: [活动进程转变与 BoxClosed 通知](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieAPI.cpp#L1611-L1627)。
[^3]: [沙盒关闭触发器执行与 AutoDelete 顺序](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2852-L2896) 以及 [配置列表读取](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L134-L152)。
[^4]: [沙盒命令展开](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349)。
[^5]: [宿主命令启动器与进程跟踪](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L246-L293) 以及 [等待进度处理](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L5138-L5159)。
[^6]: [启动清理处理](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L3052-L3063)。
[^7]: [触发器的加载](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338)、[保存](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L633-L645) 以及 [命令输入](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1232-L1239)。
