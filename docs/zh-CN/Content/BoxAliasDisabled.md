# 已禁用的沙盒别名

SandMan 会在沙盒配置节中保存已隐藏的别名，以便日后恢复。该功能自 1.17.2 / 5.72.2 起引入。[^1]

## 语法

```ini
BoxAliasDisabled=<saved alias>
```

这是用于持久化存储的格式，而不是第二个显示名称。通常情况下该条目不存在。

## 隐藏与恢复别名

当前 SandMan 的 **重命名沙盒** 对话框为真实沙盒名称与别名提供了各自独立的控件。它通过在 _BoxAlias_ 与 _BoxAliasDisabled_ 之间转移值来隐藏别名，而不会丢弃别名文本：

* 启用别名时，_BoxAlias_ 保存别名文本，_BoxAliasDisabled_ 不存在。
* 勾选 **隐藏别名** 时，_BoxAlias_ 会被移除，文本转移保存到 _BoxAliasDisabled_。
* 清空别名会同时移除这两项设置。
* 重新启用已保存的别名时，会将其恢复到生效的 _BoxAlias_ 设置中。

例如，已隐藏的别名可能以如下形式存储：

```ini
[DefaultBox]
BoxAliasDisabled=Development & Testing
```

_BoxAliasDisabled_ 仅用于界面持久化已隐藏的别名，并非另一个生效中的别名。常规显示路径读取的是 _BoxAlias_；隐藏别名不会改变 _BoxAliasDisplayMode_。

请参阅[沙盒别名](BoxAlias.md)与[沙盒别名显示模式](BoxAliasDisplayMode.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L1898-L1913)
