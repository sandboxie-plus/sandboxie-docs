# 任务栏唯一标识

`TaskbarUnique` 是一项当前不生效的设置，用来给 Sandboxie 构造任务栏应用 ID（`AppUserModelID`）前缀时追加一段文字。它不是任务栏分组功能的开关。[^1]

## 语法

`TaskbarUnique=<text>`

> [!NOTE]
> 仓库中的标准构建没有定义 `CUSTOM_APPUSERMODELID`，因此不会读取这条设置。本应把这段文字加进前缀的目标缓冲区和格式化函数也已被注释掉。仅定义该宏并不能恢复这项功能。[^1]

## 标准行为

Sandboxie 给任务栏应用 ID 加前缀时，前缀是 `Sandbox.<box>.`，其中 `<box>` 换成实际的沙盒名。前缀中不包含 `TaskbarUnique` 的值。[^1]

## 另请参阅

- [任务栏名称](TaskbarName.md)
- [任务栏程序](TaskbarProgram.md)

[^1]: [任务栏 ID 前缀的构造](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/taskbar.c#L173-L202)。
