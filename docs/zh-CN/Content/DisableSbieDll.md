# 禁用 SbieDll

`DisableSbieDll` 是一项调试选项，让 SbieDll 在初始化阶段提前返回。名字虽然叫“禁用”，它并不会阻止 Windows 加载 SbieDll。带保护的读取代码在 1.7.0 / 5.62.0 的源码中已经存在。[^1]

## 语法

`DisableSbieDll=(y|n)`

> [!NOTE]
> 该选项需要定义了 `WITH_DEBUG` 的 SbieDll 构建才会生效。仓库中的 `SbieRelease` 配置并没有定义它，所以在这些构建里这条设置不起作用。[^2]

在会读取它的构建中，请写在 [Sandboxie.ini](SandboxieIni.md) 中。沙盒自身的有效值优先于全局回退值。默认值为 `n`。[^3]

## 调试构建下的行为

设为 `y` 时，DLL 会跳过新启动的沙盒化进程后续的常规初始化，包括它惯常安装的用户态钩子。该进程仍由驱动程序沙盒化，但缺少这些钩子后，应用可能出错。这条设置不会撤销一个已经在运行的进程的初始化。[^4]

## 另请参阅

- [钩子与加载器兼容性](HookAndLoaderCompatibility.md)

[^1]: [1.7.0 / 5.62.0 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.7.0)以及[该版本的 SbieDll 源码](https://github.com/sandboxie-plus/Sandboxie/blob/v1.7.0/Sandboxie/core/dll/dllmain.c#L357-L366)。
[^2]: [SbieDll 的构建配置](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/SboxDll.vcxproj#L165-L350)。
[^3]: [布尔配置的读取](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/sbieapi.c#L1387-L1401)以及[驱动程序中的配置读取](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1443-L1468)。
[^4]: [仅在调试构建中钩子初始化之前提前返回](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/dllmain.c#L376-L402)。
