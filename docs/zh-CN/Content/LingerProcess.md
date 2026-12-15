# 驻留进程

_LingerProcess_ 是 [Sandboxie Ini](SandboxieIni.md) 中一项可重复的按沙盒设置。它指定一些辅助程序或后台可执行文件，当沙盒中不再有普通的非驻留程序时，Sandboxie 可以把它们视为清理候选。

```ini
[DefaultBox]
LingerProcess=helper.exe
LingerProcess=updater.exe
```

名称按精确、不区分大小写的方式匹配。当前的实现不做通配符匹配。

匹配的进程不会被立即终止。只有当沙盒中剩余的相关进程全都是驻留程序，并且没有适用的豁免阻止清理时，才会考虑自动清理。Sandboxie 在内部也会把自己的一些服务或辅助进程当作驻留程序；这份实现清单可能会变化。

<div id="linger-leniency"></div>

## 驻留宽容

`LingerLeniency` 默认启用。启用期间，它会：

1. 保留 SandboxieRpcSs 初始化时已经活动的、匹配配置的驻留程序；
2. 对通过相关强制路径或 `Start.exe` 路径显式启动的、匹配配置的驻留程序给予豁免；
3. 在自动清理之前，对最近启动的剩余进程施加当前的五秒宽限检查。

```ini
[DefaultBox]
LingerLeniency=n
```

把它设为 `n` 会禁用上述行为。因此该设置的范围比单纯的超时开关更宽，五秒的间隔也不能通过它配置。它不支持「沙盒中的第一个进程始终豁免」这样无条件的规则。

`LingerLeniency` 于 Sandboxie Plus 1.0.7 / Classic 5.55.7 引入。Sandboxie Plus 1.13.4 / Classic 5.68.4 扩展了 `LingerLeniency=n`，使其同时禁用五秒宽限检查。

<div id="visible-windows"></div>

## 可见窗口

[窗口驻留豁免](LingerExemptWnds.md) 单独控制一个可见的顶层窗口是否会阻止原本符合条件的驻留清理。它并不会把该进程归类为驻留程序。

驻留列表在沙盒内的 SandboxieRpcSs 初始化时加载。更改列表或宽容策略之后，请重启或重建受影响的沙盒进程树，以获得可预期的行为。

在 Sandboxie Plus 1.19.2 及更高版本中，打开 **沙盒选项 > 程序控制 > 停止行为**，选择 **添加程序 > Lingering Program**。列表下方的 **Lingering cleanup options** 提供 `LingerLeniency` 与可见窗口豁免。采用独立选项卡的旧版本可在 **停止行为 > 驻留程序** 中编辑列表，在 **停止选项** 中调整清理选项。

Sandboxie Control（Classic）提供历史页面 [沙盒设置 > 程序停止 > 驻留程序](ProgramStopSettings.md#残留程序)，但不应假定它提供所有较新的 SandMan 控件。

完整生命周期概述参见 [程序停止设置](ProgramStopSettings.md)。
