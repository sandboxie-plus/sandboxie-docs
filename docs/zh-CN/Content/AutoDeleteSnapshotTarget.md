# AutoDeleteSnapshotTarget

*AutoDeleteSnapshotTarget* 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.18.2 起提供。它选定 SandMan 自动删除沙盒内容之后要回到哪个保留的快照状态。

这项设置不会开启自动删除，也不会删除所选快照。只有在启用了[自动删除](AutoDelete.md)且沙盒保留了快照时，它才有意义。

## 用法

```ini
[DefaultBox]
AutoDelete=y
AutoDeleteSnapshotTarget=Current
```

有效值为 `Current` 和 `Default`。`y`、`n` 这类布尔值无效。

## 恢复目标

### Current

`AutoDeleteSnapshotTarget=Current` 会在自动删除后把沙盒恢复到它当前活动的快照状态。活动状态也可以是空沙盒状态。该状态之上的实时改动会被丢弃，已保存的快照树则保留。

### Default

`AutoDeleteSnapshotTarget=Default` 会把沙盒恢复到标记为默认的那一个快照。如果没有配置默认快照，就回到空沙盒状态。默认快照不会被删除，所有已保存的快照仍然可用。

例如：

```text
空状态
└── 快照 A（默认）
    └── 快照 B（活动）
        └── 尚未保存的实时改动
```

选 `Current` 时，实时改动被丢弃，快照 B 仍为活动状态；快照 A 和 B 都保留。选 `Default` 时，实时改动被丢弃，快照 A 成为活动的默认状态；快照 B 同样保留。

> [!WARNING]
> 自动删除会永久丢弃所选目标状态之上的实时文件与注册表改动。已保存的快照历史会保留，除非你另外选择删除全部快照。快速恢复可以在删除前提供找回符合条件文件的机会，但它并不是万能的数据丢失保护。

## 默认值与无效值

这项设置缺失或无效时，并没有一个固定的统一回退。常规的同步自动清理会回到活动状态，而异步或静默清理会回到默认状态。无效值（包括 `y` 和 `n`）沿用同样这套取决于上下文的历史行为。需要行为可预期时，请显式配置 `Current` 或 `Default`。

## 自动删除与手动删除

这项设置只影响 SandMan 的自动删除路径。最后一个沙盒化进程终止时，自动清理仍会照常触发，这由[自动删除](AutoDelete.md)控制。

手动的 **删除内容** 操作采用它自己的快照行为，不会用这项设置来在活动状态与默认状态之间做选择。显式要求删除全部快照同样会绕过这项设置，并可能清除已保存的快照历史。

*AutoDeleteSnapshotTarget* 不负责创建或切换快照、选择默认快照、删除单个快照或合并快照。快照管理参见[沙盒快照](../PlusContent/BoxSnapshots.md)。

## 恢复行为

在自动删除之前，Sandboxie 的常规恢复处理可能提供找回符合条件文件的机会。这项设置不改变恢复文件夹、文件是否符合条件、[自动恢复](AutoRecover.md)或[快速恢复](QuickRecovery.md)的筛选；它只决定删除后使用哪个保留状态。

## 沙盒选项

在 Sandboxie Plus 中，打开 **沙盒选项 > 文件选项 > 沙盒删除选项**。启用 **最后一个沙盒化进程终止时自动删除内容改动**，然后在 **自动删除后从以下快照恢复：** 下选择目标：

- **活动快照** 会写入 `AutoDeleteSnapshotTarget=Current`。
- **默认快照** 会写入 `AutoDeleteSnapshotTarget=Default`。

目标控件在启用自动删除后可用，且不要求已经存在快照。在这里，**活动快照** 也可能代表空的活动状态。

## 应用更改

SandMan 在自动删除开始时读取这项设置。因此已保存的改动会应用于下一次符合条件自动删除；不需要重启 SandMan、重启沙盒化应用或重建快照。

## Sandboxie Plus 与 Classic

这个快照目标选项属于 SandMan／Sandboxie Plus 的快照工作流。Sandboxie Classic 使用另一条删除路径，不提供这一沙盒选项行为。

## 失败行为

如果所选目标已不存在、恢复其数据失败，或内容无法删除，自动删除可能报错。该操作不承诺事务式回滚，自动或静默清理过程中的失败也不一定都会弹出交互对话框。

## 版本历史

Sandboxie Plus 1.18.2 引入显式的 `Current` 和 `Default` 选项，让各种自动清理实现的目标选择保持一致。

## 相关配置

- [自动删除](AutoDelete.md)
- [沙盒快照](../PlusContent/BoxSnapshots.md)
- [快速恢复](QuickRecovery.md)
- [自动恢复](AutoRecover.md)
- [Sandboxie Ini](SandboxieIni.md)
