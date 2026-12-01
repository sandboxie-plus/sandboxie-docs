# 不自动退出资源管理器

`NoAutoExitExplorer` 会关掉 Sandboxie 的窗口监视：当沙盒化的 Windows 资源管理器和旧版 Internet Explorer 的相关窗口都消失后，该监视会把它们关掉。它并不会禁止这些进程以其它方式退出。[^1]

## 语法

`NoAutoExitExplorer=<value>`

在 [Sandboxie.ini](SandboxieIni.md) 中写 `y` 即可抑制该监视。它不是布尔设置：Sandboxie 只检查能否读到一个非空的首个值。能读到的 `n` 同样会抑制监视。[^1]

## 用法

只在一个沙盒中抑制该监视：

```ini
[DefaultBox]
NoAutoExitExplorer=y
```

重新加载配置，并重启受影响的 Windows 资源管理器或 Internet Explorer 进程。要恢复监视，先删掉该条目，再检查有没有从模板或 `[GlobalSettings]` 继承来的值，然后重新加载并再次重启。不要把值改成空赋值：INI 解析器会拒绝这种写法。[^1] [^2]

## 另请参阅

- [程序停止设置](ProgramStopSettings.md)

[^1]: [监视的建立](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/sh.c#L1395-L1410)以及[窗口监视的行为](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/sh.c#L1814-L1871)。
[^2]: [INI 解析器对空值的处理](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L694-L702)。
