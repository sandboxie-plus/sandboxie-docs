# 双击动作

选择在 SandMan 中双击该沙盒时执行的操作。默认动作为打开沙盒选项。[^1]

## 语法

```ini
DblClickAction=(!options|!browse|!recovery|!run)
DblClickAction=<command>
```

请直接在 `Sandboxie.ini` 的对应沙盒配置节中设置此项；SandMan 不会从全局设置或模板继承该值。

## 用法

`DblClickAction` 用于指定在沙盒上触发双击时执行的动作：

```ini
[DefaultBox]
DblClickAction=!browse
```

在 **沙盒选项 > 常规选项 > 沙盒选项 > 双击动作：** 下，可编辑的下拉框提供以下预设：

| 取值 | SandMan 界面标签 | 行为 |
| --- | --- | --- |
| `!options` | **打开沙盒选项** | 打开沙盒选项窗口。 |
| `!browse` | **浏览内容** | 打开 SandMan 的沙盒内容浏览器。 |
| `!recovery` | **开始恢复文件** | 打开文件恢复窗口并扫描，不会启用即时恢复。 |
| `!run` | **显示运行对话框** | 通过 `Start.exe` 打开“在沙盒中运行”对话框。 |

省略或留空时会打开沙盒选项。选择 **打开沙盒选项** 通常会直接移除 `DblClickAction`，而非写入 `!options`。以 `!` 开头的未知值同样会打开沙盒选项。无论配置为何，按住 **Ctrl 并双击** 始终会打开沙盒选项。

不以 `!` 开头的非空值会作为命令文本转发给该沙盒对应的 `Start.exe`，例如：

```ini
[DefaultBox]
DblClickAction="C:\Tools\example.exe" --example
```

此处填写的不是 [`RunCommand`](RunCommand.md) 名称、运行菜单标题或程序别名。调度器不会将其按运行菜单条目解析，当前下拉框也不会自动列出这些条目。它也不是完整的 Shell 命令解析器，请勿假定管道或重定向会被解析。

无效的自定义命令文本仍会触发启动尝试，而不会自动回退到打开沙盒选项。后续可能出现启动错误，且失败后不会自动删除已配置的值。在界面中更改双击动作时还可能同时更新自定义图标选择，应用更改前请先核对。

SandMan 对内置命令按不区分大小写的方式匹配。对于以 `\` 开头的自定义命令，会在转发前自动拼接该沙盒的文件根目录路径。

有关各项显示设置的交互关系与生效时机，请参阅[沙盒展示与操作](BoxPresentation.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L2372-L2399)
