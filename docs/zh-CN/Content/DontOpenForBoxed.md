# 不对沙盒内程序开放

自 1.0.0 / 5.55.0 起，`DontOpenForBoxed` 用于控制常规 `OpenFilePath` 和 `OpenKeyPath` 规则是否适用于从沙盒内部加载的可执行文件。在应用程序隔离沙盒模式之外，默认值为 `y`。[^1]

## 语法

```ini
DontOpenForBoxed=(y|n)
```

## 用法

```ini
[DefaultBox]
DontOpenForBoxed=y
OpenFilePath=viewer.exe,C:\Shared
```

在此示例中，宿主机上安装但在沙盒内运行的 `viewer.exe` 可以使用该规则；从沙盒内部加载的 `viewer.exe` 即使名称匹配也无法使用该规则。此设置本身不会封闭路径，其余[资源访问规则](ResourceAccess.md)仍然适用。

> [!WARNING]
> 设为 `n` 后，从沙盒内部加载且名称匹配的可执行文件也将能够使用这些直接访问规则。通过开放路径做出的修改会影响宿主机数据。

[应用程序隔离沙盒](NoSecurityIsolation.md)模式会关闭此项排除机制。`OpenPipePath` 和 `OpenConfPath` 不受此设置约束。关于带取反选择器的封闭规则，请参阅[始终对沙盒内程序封闭](AlwaysCloseForBoxed.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process.c#L798-L811)
