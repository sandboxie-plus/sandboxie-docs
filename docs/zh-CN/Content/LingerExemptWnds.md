# 窗口驻留豁免

_LingerExemptWnds_ 是 [Sandboxie Ini](SandboxieIni.md) 中一项按沙盒的布尔设置，自 Sandboxie Plus 1.13.4 / Classic 5.68.4 起可用。默认值为 `y`。

```ini
[DefaultBox]
LingerExemptWnds=n
```

当自动驻留清理本应发生时，只要仍有沙盒进程持有可见的顶层窗口，`LingerExemptWnds=y` 就会阻止这次清理。设为 `n` 则取消该可见窗口豁免。

该设置不会让进程成为驻留程序，也不会单独触发终止。[驻留进程](LingerProcess.md) 负责识别已配置的驻留候选，`LingerLeniency` 则控制另外的启动豁免与宽限期豁免。

在 Sandboxie Plus 1.19.2 及更高版本中，打开 **沙盒选项 > 程序控制 > 停止行为**，在 **Lingering cleanup options** 下找到 **Delay cleanup while a sandboxed program has a visible window**。采用独立选项卡的旧版本可在 **停止选项** 下找到 **不要停止含有窗口的驻留进程**。对应默认的 `y` 行为，该复选框处于选中状态。

该值在驻留清理求值时读取。更改相关的引导程序、驻留或宽容策略之后，请重启或重建受影响的沙盒进程树，以获得可预期的行为。

完整生命周期概述参见 [程序停止设置](ProgramStopSettings.md)。
