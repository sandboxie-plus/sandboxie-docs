# 引导进程

_LeaderProcess_ 是 [Sandboxie Ini](SandboxieIni.md) 中一项可重复的按沙盒设置。它用于指定 Sandboxie 应当共同视为沙盒主要程序的可执行映像。

```ini
[DefaultBox]
LeaderProcess=browser.exe
LeaderProcess=viewer.exe
```

名称按精确、不区分大小写的方式匹配。当前实现不做通配符匹配。

已配置的引导程序必须先被观测到正在运行。在一个或多个已配置的引导程序出现过之后，当不再有任何已配置的引导程序映像仍在运行时，Sandboxie 会请求终止沙盒中其余进程。以上述示例而言，只要 `viewer.exe` 仍在运行，`browser.exe` 退出就不会触发清理。

由引导程序触发的清理会绕过针对驻留程序的可见窗口豁免、宽容豁免以及近期进程宽限检查。在尚未观测到任何匹配进程运行之前，仅配置了引导程序名称并不会生效。

引导列表在沙盒内的 SandboxieRpcSs 初始化时加载。更改后请重启或重建受影响的沙盒进程树，以获得可预期的行为。

在 Sandboxie Plus 1.19.2 及更高版本中，打开 **沙盒选项 > 程序控制 > 停止行为**，然后选择 **添加程序 > 引导程序**。在使用旧版分栏布局的版本中，请使用 **停止行为 > 引导进程**。

Sandboxie Control Classic 提供历史页面 [沙盒设置 > 程序停止 > 引导程序](ProgramStopSettings.md#leader-programs)。

完整生命周期概述参见 [程序停止设置](ProgramStopSettings.md)。
