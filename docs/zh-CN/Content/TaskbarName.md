# 任务栏名称

`TaskbarName` 是一项当前不生效的设置，用来改写任务栏重新启动标签中方括号里的沙盒名。它不会给沙盒改名。[^1]

## 语法

`TaskbarName=<label-prefix>`

> [!NOTE]
> 读取该值的代码由 `CUSTOM_APPUSERMODELID` 宏控制，而仓库中的标准构建并没有定义这个宏。在这类构建里，写进 INI 也不起作用。[^1]

## 标准行为

Sandboxie 提供重新启动标签时，会把真实的沙盒名放在方括号里，拼在应用名称前面，例如 `[DefaultBox] Application`。方括号里的名称并不来自 `TaskbarName`。[^1]

## 另请参阅

- [任务栏程序](TaskbarProgram.md)
- [任务栏唯一标识](TaskbarUnique.md)

[^1]: [受条件控制的读取代码与标准任务栏标签](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/taskbar.c#L734-L751)。
