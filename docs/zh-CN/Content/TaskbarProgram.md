# 任务栏程序

`TaskbarProgram` 是一项当前不生效的设置，用来给任务栏的重新启动命令换一个启动器。它管的是由哪个可执行文件发起重新启动，而不是任务栏要重启哪个应用。[^1]

## 语法

`TaskbarProgram=<executable-path>`

> [!NOTE]
> 只有由 `CUSTOM_APPUSERMODELID` 宏控制的代码才会读取这个路径。仓库中的标准构建没有定义该宏，因此会忽略这条设置。[^1]

## 标准行为

Sandboxie 构造重新启动命令时，用的是自带安装目录里的 `Start.exe`，后面跟 `/box:` 加沙盒名，再接要重启的应用。它不会从 INI 里取启动器路径。[^1]

## 另请参阅

- [任务栏名称](TaskbarName.md)
- [任务栏唯一标识](TaskbarUnique.md)

[^1]: [受条件控制的读取代码与标准重新启动命令](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/taskbar.c#L696-L727)。
