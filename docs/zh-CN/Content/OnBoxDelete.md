<div id="onboxdelete"></div>

# 沙盒删除时

`OnBoxDelete` 在 SandMan 清理沙盒内容之前运行配置好的宿主侧命令。它是 [Sandboxie.ini](SandboxieIni.md) 中的一项设置，自 1.0.10 / 5.55.10 起提供，由 Sandboxie Plus 的 SandMan 使用，而不是 Sandboxie Control Classic。[^1]

<div id="syntax"></div>

## 语法

`OnBoxDelete=<command line>`

每个条目指定一条命令行。要运行多条命令，请重复该设置。条目可以逐沙盒配置，也可以继承自已启用的模板，或通过 `[GlobalSettings]` 提供。没有任何有效条目时，也就没有可运行的删除触发命令。[^2]

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
OnBoxDelete="C:\Tools\box-audit.exe" --box "%BoxName%" --path "%BoxPath%"
```

该示例在 SandMan 清理 `DefaultBox` 之前运行一个由用户提供的审计工具。此可执行文件必须已经存在；`box-audit.exe` 只是一个示例，并不是 Sandboxie 自带的工具。

常用的配置展开变量包括：[^3]

- `%SbieHome%`：Sandboxie 的安装目录。
- `%BoxPath%`：沙盒的文件根目录。
- `%BoxName%`：沙盒名称。

其它受支持的变量沿用 Sandboxie 的配置展开规则。参见[可展开变量](ExpandableVariables.md)。

可执行文件路径以及含空格的路径参数要加引号。SandMan 直接启动该命令，不经过隐式 shell。要运行批处理脚本，请显式指定命令解释器：[^4]

```ini
[DefaultBox]
OnBoxDelete=cmd.exe /c C:\Scripts\before-delete.cmd
```

命令继承 SandMan 的环境与当前工作目录。请使用显式路径，不要假定它会在 Sandboxie 安装目录中启动。[^4]

<div id="when-it-runs"></div>

## 运行时机

该触发器适用于 SandMan 的内容清理路径，包括手动的 **删除内容（Delete Contents）**、[自动删除](AutoDelete.md)，以及静默清理或队列清理。移除沙盒定义本身走的是另一条路径，通常不会调用它。未挂载的映像支持型沙盒也可能在触发器执行之前就直接返回。[^5]

当自动删除发生在最后一个活动进程退出之后时，顺序如下：[^6]

1. SandMan 运行 `OnBoxTerminate`。
2. 可能会提供恢复处理。
3. 如果清理继续进行，SandMan 运行 `OnBoxDelete`。
4. SandMan 执行其能识别快照的内容清理。

如果在清理开始之前取消了恢复，`OnBoxDelete` 不会运行，即使 `OnBoxTerminate` 可能已经运行过。

该触发器在随后的、能识别快照的清理动作之前运行。清理可能恢复某个快照状态，而不是移除全部已存储的内容；命令不会自动收到快照信息。参见[沙盒快照（适用于 Sandboxie Plus）](../PlusContent/BoxSnapshots.md)。[^5]

<div id="completion-and-failure-behavior"></div>

## 完成与失败行为

在常规清理和队列清理中，SandMan 都会等待受跟踪的命令进程结束后再继续。多条命令按有效配置的顺序依次处理。不要把继承自不同模板和全局设置的条目之间的先后次序当作固定约定。[^2][^5]

等待所跟踪的是原始进程，而不是它可能启动的所有后代进程。因此，一个启动分离子进程后立即退出的脚本，可能在那个子进程结束之前就已完成。一个始终不退出的命令会延迟清理。[^4]

命令退出码非零不会否决清理：启动器只报告进程完成，并不检查该退出码。命令未能启动时，常规清理与队列清理的处理方式不同，因此不应把它当作阻止删除的可靠手段。如果此后清理失败，已经运行过的命令不会回滚。[^4][^5]

<div id="host-side-execution-and-configuration-trust"></div>

## 宿主侧执行与配置信任

> [!WARNING]
> 触发命令在宿主上运行，位于内容正被清理的那个沙盒之外。在使用来自导入配置、已启用模板和全局设置的命令之前，请先检查这些命令。

SandMan 在自身的用户与安全上下文中启动这些命令，不会自动请求提权。如果 SandMan 本身已经提权，命令也会继承该提权上下文。发起该操作的沙盒自身的限制（例如它的 `StartRunAccess` 规则）约束不了这些宿主侧命令。[^4]

`OnBoxDelete` 属于管理自动化，它不是安全边界，不是安全擦除的保证，也不取代 SandMan 的删除引擎。旧有的 [删除命令](DeleteCommand.md) 设置则用于选择 Sandboxie Control Classic 与 `Start.exe` 所使用的删除命令。

<div id="sandman-interface"></div>

## SandMan 界面

打开 **沙盒选项（Sandbox Options） > 高级选项（Advanced Options） > 触发器（Triggers）**，使用 **内容删除阶段（On Delete Content） > 执行命令（Run Command）**。SandMan 支持多条命令条目，并把它们保存为 `OnBoxDelete` 设置。[^7]

<div id="related-pages"></div>

## 相关页面

- [SandMan 触发器](SandManTriggers.md)：共享的触发器配置与其它受支持的事件。
- [沙盒删除与移除生命周期](SandboxRemoval.md)：内容清理与移除沙盒定义的区别。
- [自动删除](AutoDelete.md)：沙盒关闭后的自动清理。
- [删除命令](DeleteCommand.md)：另一套独立的旧式删除机制。

[^1]: [设置元数据](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/Sandboxie/install/SbieSettings.ini#L3819-L3829) 以及 [1.0.10 / 5.55.10 发布标题](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L3038)。这一对版本号并不表示 Classic 支持该 SandMan 触发器。
[^2]: [配置列表读取](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L134-L152) 以及 [触发器的使用](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2595-L2656)。
[^3]: [沙盒命令展开](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349)。
[^4]: [宿主命令启动器与进程完成跟踪](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L246-L293)。
[^5]: [常规清理路径](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2566-L2656) 以及 [队列触发器与清理作业](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SbiePlusAPI.cpp#L913-L1003)。
[^6]: [沙盒关闭与 AutoDelete 处理](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2852-L2896)。
[^7]: [触发器的加载](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338)、[保存](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L620-L645) 以及 [动作标签](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1165-L1182)。
