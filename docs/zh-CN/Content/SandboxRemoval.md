# 沙盒删除与移除的生命周期 {#sandbox-deletion-and-removal-lifecycle}

删除沙盒内容与移除沙盒定义是两件不同的事。SandMan 都在沙盒化应用之外执行这两种操作；它们也都不受 Delete V1/V2 文件虚拟化或注册表虚拟化设置控制。

| 操作 | 结果 |
| --- | --- |
| **删除内容**（清空沙盒） | 丢弃或重置沙盒中存储的改动，但保留沙盒定义。若保留了快照，最终状态可能是某个已保存的快照，而不是空目录。 |
| **移除沙盒** | 移除沙盒定义。普通的手动移除会先处理它存储的内容；存储非空时移除可能失败。 |

**文件根目录范围：** 对普通沙盒而言，**删除内容** 和 **移除沙盒** 都作用于当前解析出的文件根目录。改动 [FileRootPath](FileRootPath.md) 并不会把数据从旧根目录搬过来，所以留在那里的文件不会被这些操作清理。快速恢复扫描的是当前根目录，不是旧根目录。换根目录之前请另行处理旧根目录中的数据。

## 自动清理内容

[`AutoDelete=y`](AutoDelete.md) 的意思是：当 SandMan 观察到原本有活动进程的沙盒降到零个运行中进程时，就去清理其内容。不写该设置即为关闭。它本身**不会**移除沙盒定义。在正常的沙盒关闭路径上，SandMan 先运行 [`OnBoxTerminate`](SandManTriggers.md#onboxterminate)，然后检查 `NeverDelete` 和 `AutoDelete`。如果符合清理条件，[恢复](QuickRecovery.md)流程可能在删除前提供可恢复文件；取消该流程就会中止这次清理，而如果没有可见的可恢复文件，清理也可能悄悄继续下去。恢复流程并不保证一定能找出所有有价值的文件。

如果清理照常进行，SandMan 会在常规的清理内容操作之前运行 [`OnBoxDelete`](SandManTriggers.md#onboxdelete)。该触发器是宿主侧的自动化，不是执行删除的命令。SandMan 既可以通过会等待的非排队路径执行清理，也可以通过排队任务执行。启动清理选项也可能对一个本来就空的沙盒执行“沙盒已关闭”的处理。

## 快照与清理结果

自动清理可以只丢弃实时改动，让沙盒回到某个保留下来的活动快照或默认快照状态。[`AutoDeleteSnapshotTarget`](AutoDeleteSnapshotTarget.md)为自动清理选择这个目标状态；它并不会打开 `AutoDelete`。手动 **删除内容** 有自己的快照选项，包括是否删除所有快照。参见[沙盒快照](../PlusContent/BoxSnapshots.md)。

清理可能在一部分内容已经改动之后失败；它不是带保证回滚的事务。底层的文件夹删除会等待访问机会并重试失败，但仍可能返回错误。快照还原也可能单独失败。

<div id="automatic-definition-removal"></div>

## 自动移除定义

`AutoRemove=y` 是另一个独立的沙盒设置。SandMan 在内容清理完成后的处理阶段会参考它，随后尝试移除定义。它本身不会在沙盒关闭时启动清理：如果 `AutoDelete=n`，仅关闭最后一个进程并不会移除沙盒。不过之后手动执行的一次 SandMan 清理，也可能走到同一处移除环节。

新建沙盒向导中的 **使用后移除** 选项会**同时**写入 `AutoDelete=y` 和 `AutoRemove=y`。在清理后存储变空的常规情形下，这等于把内容清理与定义移除配成一对。保留快照的清理可能让存储仍然存在，此时底层的移除操作会拒绝移除定义。

不要把清理和移除当成“全有或全无”的事务。排队清理任务失败时不会走到 `BoxCleaned` 完成环节；而非排队的等待路径即使清理进度报告了错误，仍可能尝试 `AutoRemove` 环节。底层的普通移除仍然会拒绝存储非空的沙盒。在断定定义或数据已经消失之前，请先核对实际结果。

<div id="protection-settings"></div>

## 保护设置

`NeverDelete=y` 会阻止自动清理内容，普通的完整清理路径和排队清理路径都会检查它。`NeverRemove=y` 守护的是 SandMan 常规的手动 **移除沙盒** 操作。两者保护的是不同操作，也都不是文件系统访问控制。

在 **沙盒选项 > 文件选项 > 沙盒删除选项** 中，三态的 **保护此沙盒不被删除或清空** 复选框对应关系如下：

| 复选框 | 保存的设置 | 含义 |
| --- | --- | --- |
| 勾选 | `NeverDelete=y`、`NeverRemove=y` | 通过各自的常规路径保护内容与定义。 |
| 半选 | `NeverRemove=y`；`NeverDelete` 关闭 | 通过手动移除保护定义，但允许常规的内容清理。 |
| 不勾选 | 两者都关闭 | 两项保护都未选中。 |

这些保护都有路径上的局限。对普通沙盒来说，`NeverDelete` 可能挡掉手动移除所需的清理。在非排队的手动清理路径中，`OnBoxDelete` 命令可能在常规完整清理的守卫拒绝受保护沙盒之前就先执行。该路径也可能不经过那道 `NeverDelete` 守卫而选中一个保留下来的快照；移除未挂载的映像型沙盒还有另一条特殊路径。所以不要把 `NeverDelete` 当作万能的数据保全承诺。反过来说，清理之后当前的 `AutoRemove` 环节**不会**查询 `NeverRemove`，尽管常规的手动移除会查询它。因此手工把 `AutoRemove=y` 与 `NeverRemove=y` 配在一起，在自动和手动两条路径上的结果并不相同。

## 手动操作

执行 **删除内容** 时，SandMan 会按自己的偏好请求确认或给出恢复窗口，终止正在运行的沙盒化进程，然后启动常规的或能识别快照的内容清理。适用时，`OnBoxDelete` 会在这次清理之前运行。定义通常会保留，但如果 `AutoRemove=y`，清理之后可能接着发起一次移除尝试。

执行 **移除沙盒** 时，SandMan 会请求确认，处理已挂载的映像存储，对普通沙盒检查 `NeverRemove`，然后以移除模式请求清理，最后再移除定义。这种直接移除模式不会运行 `OnBoxDelete`。普通移除要求存储为空；清理失败或仍有映像残留都可能导致定义无法移除。内部的临时／影子对象走另一条路径，不是普通用户能接触的配置选项。

## 配置与应用更改

这些都是沙盒生命周期设置，不是按映像或程序限定的资源规则。目前 `AutoDelete`、`AutoRemove`、`NeverDelete` 和 `NeverRemove` 在 SandMan 中的布尔读取方直接读沙盒的值，缺失时按 `n` 处理；它们的调用不会请求 `GlobalSettings` 或模板回退。`AutoDeleteSnapshotTarget` 则在自动清理开始时从有效配置（包括适用的全局值和模板值）中读取。这些生命周期开关在对应的沙盒关闭、清理或手动移除事件发生时才会评估，因此改动它们通常不需要重启沙盒化进程、服务或 Windows。

## Sandboxie Plus 与 Classic

本页描述的是 SandMan 当前的行为。较早的[删除设置](DeleteSettings.md)页面保留了 Sandboxie Control / Classic 的界面说明。Classic 的 [`DeleteCommand`](DeleteCommand.md)选定的是它旧式的删除命令，与 SandMan 清理前的 `OnBoxDelete` 触发器仍然是两回事。

## 版本历史

较早的 `AutoDelete` 和 `NeverDelete` 在当前设置元数据中并没有确立的引入版本。`AutoRemove` 在 Sandboxie Plus 1.7.1 中加入；`NeverRemove` 在 1.10.1 中加入；`AutoDeleteSnapshotTarget` 在 1.18.2 中加入。这些版本号并不意味着完整的生命周期或 Classic 界面是从那些版本才开始的。

## 相关页面

- [自动删除](AutoDelete.md)
- [从不删除](NeverDelete.md)
- [AutoDeleteSnapshotTarget](AutoDeleteSnapshotTarget.md)
- [删除设置](DeleteSettings.md)
- [删除沙盒](DeleteSandbox.md)
- [快速恢复](QuickRecovery.md)
- [SandMan 触发器](SandManTriggers.md)
- [沙盒快照](../PlusContent/BoxSnapshots.md)
