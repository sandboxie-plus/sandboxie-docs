# 始终对沙盒内程序封闭

自 0.8.0 / 5.50.0 起，`AlwaysCloseForBoxed` 用于控制从沙盒内部加载的可执行文件是否可以享受封闭路径规则中的取反选择器（`!`）豁免。在应用程序隔离沙盒模式之外，默认值为 `y`。[^1]

## 语法

```ini
AlwaysCloseForBoxed=(y|n)
```

## 用法

```ini
[DefaultBox]
AlwaysCloseForBoxed=y
ClosedFilePath=!viewer.exe,C:\Private
```

在此示例中，宿主机上安装的 `viewer.exe` 可豁免该封闭规则，但从沙盒内部加载的 `viewer.exe` 副本无法豁免。判断依据是可执行文件所在的位置，而不仅仅是它是否在沙盒中运行。

设为 `n` 将恢复常规选择器匹配。同样的处理也适用于带取反选择器的 `ClosedKeyPath` 和 `ClosedIpcPath` 规则。对于带取反选择器的封闭 IPC 规则，Sandboxie 自身组件享有单独的例外。正向选择器不会被转变为无差别限制。

[应用程序隔离沙盒](NoSecurityIsolation.md)模式会禁用此项处理。关于开放路径的独立控制规则，请参阅[资源访问](ResourceAccess.md)和[不对沙盒内程序开放](DontOpenForBoxed.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_util.c#L463-L501)
