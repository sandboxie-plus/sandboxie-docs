<div id="onfilerecovery"></div>

# 文件恢复时

`OnFileRecovery` 会在 SandMan 从沙盒存储中恢复每个文件之前，运行配置好的宿主侧检查器命令。它是 [Sandboxie.ini](SandboxieIni.md) 中的一项设置，自 1.7.0 / 5.62.0 起引入。这是 SandMan 的功能，而不是 Sandboxie Control Classic 的触发器。[^1]

<div id="syntax"></div>

## 语法

`OnFileRecovery=<command line>`

每个条目指定一条检查器命令，而不是布尔开关。要使用多个检查器，请重复该设置。条目可以来自沙盒节、已启用的模板或 `[GlobalSettings]`。SandMan 会展开每条命令，并把该文件在沙盒存储中的物理路径（带引号）作为最后一个参数追加到末尾。[^2]

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
OnFileRecovery="C:\Tools\scan.exe" --check --box "%BoxName%"
```

该示例需要一个由用户提供的检查器，并且它能接受这些参数；`scan.exe` 并不是 Sandboxie 自带的工具。对每个文件，SandMan 概念上会这样调用它：

```text
"C:\Tools\scan.exe" --check --box "DefaultBox" "<physical sandbox file path>"
```

不要自己再追加文件占位符。SandMan 会自动提供源文件路径，而不是恢复目标位置或恢复方式。当检查器需要沙盒名时，由 `%BoxName%` 提供。[^2]

其它有用的展开是 `%BoxPath%`（沙盒文件根）和 `%SbieHome%`（Sandboxie 安装目录）。参见[可展开变量](ExpandableVariables.md)。[^3]

对可执行文件路径和含空格的参数加引号。命令会被直接启动，不经过隐式的 shell，并继承 SandMan 的环境与工作目录。需要解释器的脚本请显式指定解释器。[^4]

<div id="recovery-behavior"></div>

## 恢复行为

检查器在该文件被移动到宿主恢复目标位置之前运行，而不是在恢复完成之后。这适用于使用 SandMan 恢复引擎的操作，包括[快速恢复](QuickRecovery.md)、恢复提示，以及从 SandMan 文件视图发起的恢复。它不保证覆盖外部的拖放，或其它绕过该引擎的路径。[^2]

对每个文件，检查器依次顺序运行。其结果按以下方式处理：[^2][^4]

| 结果 | 效果 |
| --- | --- |
| 退出码 `0` | 继续下一个检查器，然后尝试恢复。 |
| 退出码非零或无法启动 | 询问是否仍然恢复该文件。 |
| 对该问题选择 **是（Yes）** | 继续执行其余检查器，并在允许时执行恢复。 |
| 对该问题选择 **否（No）** | 跳过其余检查器，并跳过该文件的恢复。 |

该问题提供 **对所有文件执行此操作！（Do this for all files!）**，它会把该决定复用于当前操作中后续的检查器失败。已经恢复的文件不会回滚。通过检查器并不保证随后的文件移动一定成功。[^2]

在已核查的 1.19.1 实现中，检查器启动器并不强制执行它名义上的超时。因此，一个迟迟不结束的检查器会拖住恢复操作。[^4]

没有生效的 `OnFileRecovery` 条目时，本设置不会运行任何自定义检查器。不过，已安装的 **FileChecker** 附加组件会在配置的命令之前提供它自己的检查器；移除这些条目并不会禁用该附加组件的检查。[^2]

<div id="host-side-execution-and-configuration-trust"></div>

## 宿主侧执行与配置信任

> [!WARNING]
> 检查器在宿主上运行，位于发起它的沙盒之外，并且会检查沙盒存储中的文件。请使用可信的检查器程序，并检查导入的配置、模板与全局设置中的命令。

该命令继承 SandMan 的用户与安全上下文，包括 SandMan 已经提升权限时所处的提升状态；它不会自动请求提升权限。沙盒的限制并不能约束该检查器。[^4]

这是一道由用户参与把关的检查，而不是强制性的执行措施，也不保证文件是安全的。即使检查失败，用户仍可以选择恢复该文件。

<div id="sandman-interface"></div>

## SandMan 界面

打开 **沙盒选项（Sandbox Options） > 高级选项（Advanced Options） > 触发器（Triggers）**，并为 **文件恢复时（On File Recovery）** 添加一个检查器。SandMan 接受一条命令行，并支持多个条目。[^5]

<div id="related-pages"></div>

## 相关页面

- [SandMan 触发器](SandManTriggers.md)：共享的配置以及与其他触发器的比较。
- [快速恢复](QuickRecovery.md)：从沙盒中恢复文件。
- [自动恢复](AutoRecover.md)：自动恢复提示。
- [OnBoxDelete](OnBoxDelete.md)：独立的清理前触发器。

[^1]: [1.7.0 / 5.62.0 发布记录与 OnFileRecovery 的引入](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L2163-L2166)。该发布记录优先于设置目录中较旧的 `AddedVersion=1.4.0` 值；成对的版本号并不意味着 Classic 支持。
[^2]: [检查器收集与展开](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandManRecovery.cpp#L109-L122) 以及 [逐文件检查与恢复决策](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandManRecovery.cpp#L167-L259)。同一套检查器收集逻辑也被单独的文件检查操作使用。
[^3]: [沙盒命令展开](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349)。
[^4]: [检查器进程创建、输出捕获、退出状态与未使用的超时参数](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L323-L379)。
[^5]: [触发器加载](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338)、[保存](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L633-L645) 以及 [检查器命令输入](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1242-L1249)。
