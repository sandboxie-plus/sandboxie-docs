# 设置隔间模式

`SetCompartmentMode` 覆盖 SbieDll 在初始化时对沙盒化进程所作的归类。该设置自 1.17.0 / 5.72.0 起提供。它改的只是 DLL 一侧的应用隔间标志，既不会改变驱动程序强制执行的沙盒模式，也不会创建 Windows AppContainer。[^1] [^2]

## 语法

`SetCompartmentMode=(y|n)`

在 [Sandboxie.ini](SandboxieIni.md) 中，`y` 强制打开 DLL 的标志，`n` 强制关闭。沙盒自身的有效值优先于全局回退值。如果有效值缺失或无法识别，SbieDll 使用驱动程序报告的值。[^2]

## 用法

只为一个沙盒强制设置 DLL 一侧的应用隔间标志：

```ini
[DefaultBox]
SetCompartmentMode=y
```

重新加载配置并重启受影响的进程。即使驱动程序侧的沙盒模式没变，DLL 现在也可以采用隔间模式的行为。要配置真正的应用隔间，参见 [无安全隔离](NoSecurityIsolation.md)。[^2] [^3]

## 另请参阅

- [应用隔间](../PlusContent/compartment-mode.md)

[^1]: [1.17.0 / 5.72.0 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.17.0)以及[该版本的 DLL 初始化代码](https://github.com/sandboxie-plus/Sandboxie/blob/v1.17.0/Sandboxie/core/dll/dllmain.c#L308-L314)。
[^2]: [DLL 隔间标志的初始化](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/dllmain.c#L311-L314)、[布尔配置的读取](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/sbieapi.c#L1387-L1401)以及[驱动程序回退到全局设置](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1443-L1468)。
[^3]: [驱动程序中的隔间配置](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/process.c#L730-L739)以及[驱动程序的回退处理](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/process.c#L817-L829)。
