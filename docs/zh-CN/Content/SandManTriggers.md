# SandMan 触发器

针对特定的沙盒事件，SandMan 可以自动执行由你配置的命令。下面三个设置用的就是这套机制：

* `OnBoxDelete`
* `OnBoxTerminate`
* `OnFileRecovery`

> **安全提示：** SandMan 触发器是你自行配置的可信管理自动化。`SandMan.exe` 在宿主上启动这些命令，运行位置在触发事件的那个沙盒之外。

这些触发命令并不是回调到沙盒化应用里执行。它们以 SandMan 当前的用户和安全上下文运行，不会自动提升权限；如果 SandMan 本身已经提权，命令也会继承这个提权上下文。原沙盒上的限制（例如它的 `StartRunAccess` 规则）管不到这些宿主侧命令。

## 配置

```ini
OnBoxDelete=<command line>
OnBoxTerminate=<command line>
OnFileRecovery=<command line>
```

每个设置都可以重复出现多次。命令按配置给出的实际有效顺序依次执行。不要把继承自多个模板和 `GlobalSettings` 的条目之间的先后次序当成固定约定。

例如：

```ini
OnBoxTerminate="C:\Tools\box-audit.exe" --box "%BoxName%"
OnBoxTerminate="C:\Tools\cleanup-log.exe" "%BoxPath%"
```

常用的 Sandboxie 可展开变量包括：

* `%SbieHome%` —— Sandboxie 的安装目录；
* `%BoxPath%` —— 沙盒的文件根目录；
* `%BoxName%` —— 沙盒名称。

其它受支持的 `%...%` 变量同样适用 Sandboxie 的常规配置展开规则。相关的配置概念参见 [可展开变量](ExpandableVariables.md)。

SandMan 直接启动所配置的命令行，不经过隐式的 `cmd.exe`。所以批处理文件和 shell 运算符在需要时得显式带上命令解释器：

```ini
OnBoxDelete=cmd.exe /c "C:\Scripts\cleanup.cmd"
```

包含空格的可执行文件路径要加引号。命令继承 SandMan 的环境变量和当前工作目录，因此不要假定它在某个特定目录下运行（比如 Sandboxie 安装目录）。

## OnBoxDelete

语法、示例、执行时机与限制请参阅独立的 [OnBoxDelete](OnBoxDelete.md) 参考页。

`OnBoxDelete` 会在 SandMan 清理沙盒内容之前，执行配置好的宿主侧命令。它适用于：

* 手动执行的 **删除内容** 操作；
* [自动删除](AutoDelete.md)的清理；
* SandMan 中与之等效的内容清理操作；
* 静默或异步的清理路径。

删除沙盒定义本身通常不会触发它。`OnBoxDelete` 描述的是内容清理之前的自动化，不是移除沙盒配置。

当自动删除随沙盒关闭一并执行时，顺序是：

1. 先运行 `OnBoxTerminate`。
2. SandMan 可能提供恢复处理。
3. 如果清理照常进行，运行 `OnBoxDelete`。
4. SandMan 执行相应的、能识别快照的清理动作。

如果自动删除的恢复流程在清理开始前被取消，`OnBoxTerminate` 可能已经执行过，但 `OnBoxDelete` 不会运行。

`OnBoxDelete` 在 SandMan 执行能识别快照的清理之前运行。根据清理选项和配置，SandMan 可能回到当前活动的快照状态、回到默认快照状态，或在移除快照时执行完整清理。触发器不会自动收到快照信息。快照的一般行为参见[沙盒快照（适用于 Sandboxie Plus）](../PlusContent/BoxSnapshots.md)。

`OnBoxDelete` 自 Sandboxie Plus 1.0.10 起提供。

## OnBoxTerminate

语法、示例、事件时机与限制请参阅独立的 [OnBoxTerminate](OnBoxTerminate.md) 参考页。

`OnBoxTerminate` 通常在 SandMan 观察到某个原本有活动进程的沙盒已经没有任何活动进程时运行。它不会因为单个进程退出而每次都触发。

```text
活动进程数 > 0
        ↓
活动进程数 = 0
        ↓
OnBoxTerminate
```

以下情况都会让它触发：

* 最后一个进程自然退出；
* **终止所有程序（Terminate All）**，待所有进程确实消失之后；
* 强制终止后沙盒变为空。

如果沙盒随后又启动了进程、再次变空，触发器可以再次运行。`LingerProcess` 和 `LeaderProcess` 不会直接触发它，但会影响沙盒最终何时归零。

`OnBoxTerminate` 在 SandMan 处理自动删除之前运行。触发命令的退出状态不应被视为自动删除的前提条件。

还有一种边界情况：SandMan 的启动清理模式可能对一个活动进程数已经为零、但其中仍留有文件的沙盒调用同一个「沙盒已关闭」处理程序；此时即使刚刚并未观察到最后一个进程退出，也会触发 `OnBoxTerminate`。

`OnBoxTerminate` 自 Sandboxie Plus 1.13.1 起提供。

## OnFileRecovery

语法、示例、检查器结果与限制请参阅独立的 [OnFileRecovery](OnFileRecovery.md) 参考页。

对每一个文件，`OnFileRecovery` 都会在 SandMan 尝试把它移到宿主的恢复目标位置之前，执行配置好的检查命令。它是逐文件的检查，而不是整次恢复完成后的回调。

SandMan 会展开配置的命令，再把该文件在沙盒存储中的物理路径（带引号）追加到末尾。例如：

```ini
OnFileRecovery="C:\Tools\scan.exe" --check
```

实际执行时相当于：

```text
"C:\Tools\scan.exe" --check "<physical sandbox file path>"
```

当配置的命令本身已有参数时，沙盒文件路径是最后自动追加的参数。SandMan 不会自动追加恢复目标位置、恢复方式或沙盒名。检查程序需要沙盒名时，可以用 `%BoxName%`。

该检查适用于使用 SandMan 常规恢复引擎的恢复操作，包括：

* 常规恢复和[快速恢复](QuickRecovery.md)流程；
* 从自动恢复／即时恢复提示中发起的恢复；
* 从 SandMan 文件视图发起的恢复。

这并不保证覆盖外部的拖放，或不经过 SandMan 恢复引擎的其它机制。

退出码为零时，恢复照常继续。退出码非零或检查程序无法启动时，SandMan 会询问是仍然恢复该文件还是跳过。这个决定可以一并应用到本次操作中其余的文件。已经恢复的文件不会回滚。

所以检查程序只是一道由用户参与把关的兼容性与安全性措施，不是强制的安全边界。运行时间很长的检查程序会拖慢恢复操作。

`OnFileRecovery` 在 Sandboxie Plus 1.7.0 中引入。虽然当前的设置元数据写的是 1.4.0，但源码历史和更新日志都表明它是在 1.7.0 引入的。

## 失败行为

触发器失败时的处理并不统一，不要把它当成事务性的策略机制。

对 `OnBoxDelete` 和 `OnBoxTerminate`，不要假定命令返回非零就会取消清理、终止或随后的自动删除动作。这两个触发器用于自动化，而不是强制执行。如果之后清理失败，已经执行过的命令也不会回滚。

`OnFileRecovery` 不同，因为恢复流程会明确考虑它的结果，据此让用户决定继续还是跳过受影响的文件。

## 继承、导入与配置信任

触发条目可以来自沙盒节、已启用的模板或 `GlobalSettings`。SandMan 可以禁用直接配置在当前沙盒中的触发条目，但这不会屏蔽从模板或 `GlobalSettings` 继承的条目。已保存的改动一般从下一次对应事件起生效；沙盒化应用不需要仅仅因为触发器定义变了就重启。如果某次操作已经取好了命令清单，之后再改配置也不会影响那次正在进行的操作。

> **从不受信任的来源导入或启用配置时，请检查触发设置，因为这些条目能通过 SandMan 启动宿主侧命令。**

导入的沙盒配置可能带有触发设置，从别处收到的模板也一样。这并不是说导入配置本身就一定不安全，但这些条目在启用或使用之前值得先检查一遍。导入相关信息参见[导入沙盒](ImportBox.md)。

常规的[配置保护](ConfigurationProtection.md)可以限定谁能改动 Sandboxie 配置，但它不会让一条任意导入的命令变得可信。

## SandMan 界面

相关控件位于：

**沙盒选项 > 高级选项 > 触发器**

当前面向用户的操作有：

* **删除内容时** —— **运行命令**；
* **沙盒终止时** —— **运行命令**；
* **文件恢复时** —— **运行文件检查器**。

SandMan 接受自由格式的命令行，并支持添加多条条目。

## Sandboxie Plus 与 Classic

`OnBoxDelete`、`OnBoxTerminate` 和 `OnFileRecovery` 目前由 SandMan 使用。共用同一份 Sandboxie 配置文件，并不会让 Sandboxie Control Classic 去执行它们，Classic 也没有为这些 SandMan 触发器提供对应的支持。

`OnBoxDelete` 是 SandMan 现代的清理前触发器。旧有的 [DeleteCommand](DeleteCommand.md) 设置仍由 Sandboxie Control Classic 和 `Start.exe` 使用，在那里它指定执行目录删除的命令。

两者并不等同：

* `OnBoxDelete` 在 SandMan 清理之前运行用户配置的自动化操作。
* `DeleteCommand` 选定 Classic 和 `Start.exe` 用来删除已准备好的沙盒目录的旧式删除命令。