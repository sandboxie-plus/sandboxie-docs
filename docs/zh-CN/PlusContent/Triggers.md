# 触发器

在 Sandboxie Plus 中，打开 **沙盒选项 > 高级选项 > 触发器**，即可在特定沙盒事件发生时自动执行操作。请根据触发时机以及操作应当在沙盒内还是沙盒外运行来选择合适的事件类型。

## 在沙盒内启动程序

- **沙盒初始阶段**：使用 [AutoExec](../Content/AutoExec.md) 执行一次性初始化操作（如导入初始注册表设置）。关闭并重新打开沙盒不会重复执行该操作。
- **沙盒启动阶段**：每次沙盒启动时自动运行指定的[程序](../Content/StartProgram.md)或[服务](../Content/StartService.md)，适合每次会话都需要运行的辅助组件。

## 在宿主机上运行命令

> [!WARNING]
> 以下操作在沙盒外部以 SandMan 的权限运行。请务必选择宿主机上受信任的程序，切勿指向存放在沙盒内部的文件。

- **[在沙盒所有进程终止时](../Content/OnBoxTerminate.md)**：当 SandMan 检测到沙盒内最后一个进程结束时运行命令。只要沙盒内仍有其他进程运行，关闭单个程序不会触发该事件。
- **[内容删除阶段](../Content/OnBoxDelete.md)**：在 SandMan 清空沙盒内容前运行命令。如果操作仅与清理有关，应选用此项而非进程终止触发器。
- **[文件恢复阶段](../Content/OnFileRecovery.md)**：在 SandMan 将每个文件移至宿主机前先运行检查器，SandMan 会将沙盒内文件路径传给检查器。

有关命令参数、执行顺序以及 SandMan 对失败情况的处理方式，请参阅 [SandMan 触发器](../Content/SandManTriggers.md)。
