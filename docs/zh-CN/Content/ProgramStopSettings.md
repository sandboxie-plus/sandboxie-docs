# 程序停止设置

Sandboxie 提供了多项相互独立的设置，用于决定何时停止沙盒中剩余的进程、在初始化期间出于兼容性考虑重启进程，以及选择处理终止请求的方式。引导程序与驻留程序的分类由沙盒内的 SandboxieRpcSs 负责评估；SandMan 与 Sandboxie Control 仅提供配置界面，自身并不执行运行时分类。

<div id="leader-cleanup"></div>

## 引导程序清理

[引导进程](LeaderProcess.md)（`LeaderProcess`）用于指定一个或多个主要可执行映像。已配置的引导程序必须先被观测到正在运行；此后，当不再有任何已配置的引导程序映像仍在运行时，Sandboxie 会请求终止剩余进程。

多个条目会作为一个整体生效。如果同时配置并观测到了 `browser.exe` 与 `viewer.exe`，那么只要 `viewer.exe` 仍在运行，`browser.exe` 退出就不会触发清理。由引导程序触发的清理会绕过针对驻留程序的宽容机制、近期进程宽限以及可见窗口检查。

```ini
[DefaultBox]
LeaderProcess=browser.exe
LeaderProcess=viewer.exe
```

名称按精确、不区分大小写的方式匹配。当前实现不解释通配符。

<div id="linger-cleanup"></div>

## 驻留程序清理

[驻留进程](LingerProcess.md)（`LingerProcess`）用于指定在不再有普通的非驻留程序运行时，可作为清理候选的辅助程序或后台可执行文件。匹配的进程不会仅仅因为启动或出现在列表中就被终止；只有当剩余相关进程全都被归类为驻留程序且没有适用的豁免阻止清理时，才会考虑自动清理。Sandboxie 在内部也会把自己的一些辅助进程视作驻留程序。

```ini
[DefaultBox]
LingerProcess=helper.exe
LingerProcess=updater.exe
```

名称按精确、不区分大小写的方式匹配；当前实现不支持通配符。

<div id="lingerleniency"></div>

### LingerLeniency

`LingerLeniency` 是一项按沙盒的布尔设置，默认值为 `y`。启用时提供三项兼容性行为：

1. 保留 SandboxieRpcSs 初始化时已经活动的、匹配配置的驻留程序；
2. 对通过相关强制路径或 `Start.exe` 路径显式启动的、匹配配置的驻留程序给予豁免；
3. 在自动驻留清理之前，对最近启动的剩余进程施加当前的五秒宽限检查。

```ini
[DefaultBox]
LingerLeniency=n
```

将其设为 `n` 会禁用上述宽容行为。五秒间隔不能通过该设置自定义。`LingerLeniency` 于 Sandboxie Plus 1.0.7 / Classic 5.55.7 引入；Sandboxie Plus 1.13.4 / Classic 5.68.4 扩展了禁用行为，使 `n` 同时取消五秒宽限检查。

<div id="visible-window-exemption"></div>

### 可见窗口豁免

[窗口驻留豁免](LingerExemptWnds.md)（`LingerExemptWnds`）默认值为 `y`。当自动驻留清理本已满足条件时，只要仍有沙盒进程持有可见的顶层窗口，它就会保留剩余清理候选。设为 `n` 则移除该豁免。该设置不会把进程归类为驻留程序，也不会单独触发终止。

<div id="process-initialization-restart-settings"></div>

## 进程初始化重启设置

这些设置涉及进程初始化期间的兼容性重启，并非崩溃恢复服务，也不会在应用程序之后正常退出时重新启动它。

<div id="forcerestart"></div>

### ForceRestart

`ForceRestart` 是一项可重复的按沙盒列表设置。当某个强制进程按精确、不区分大小写的方式匹配已配置的映像名称时，Sandboxie 会在正常执行继续之前，通过当前的强制进程重启路径干净地重启该进程。当前实现不支持通配符。

```ini
[DefaultBox]
ForceRestart=program.exe
```

目前 SandMan 没有为单个 `ForceRestart` 条目提供专门的列表编辑器。该设置于 Sandboxie Plus 0.8.0 / Classic 5.50.0 引入。

<div id="forcerestartall"></div>

### ForceRestartAll

`ForceRestartAll` 是一项按沙盒的布尔设置，默认禁用。启用后，强制进程重启路径会应用于所有强制进程，而不仅限于 `ForceRestart` 列出的映像。

```ini
[DefaultBox]
ForceRestartAll=y
```

SandMan 在 **沙盒选项 > 其它杂项 > 兼容性** 下将其显示为 **在开始执行之前重新启动强制进程**。设置元数据标注版本为 0.8.0；专用界面选项于 Sandboxie Plus 1.14.5 / Classic 5.69.5 添加。

<div id="norestartonpca"></div>

### NoRestartOnPCA

Windows 程序兼容性助手（PCA）可能会在 PCA 作业对象中启动进程。对于带有 Sandboxie PCA 作业标志的非 AppContainer 进程，Sandboxie 会优先走 PCA 重启路径。该 PCA 分支优先于单独的强制进程 `ForceRestart` / `ForceRestartAll` 分支；只要满足 PCA 条件，本次初始化就不会再评估强制进程分支。

```ini
[DefaultBox]
NoRestartOnPCA=y
```

`NoRestartOnPCA=y` 会抑制常规的 PCA 重启。由于 PCA 条件已经选中了该分支，抑制此次重启并不会在同一进程初始化过程中回退到 `ForceRestart` 或 `ForceRestartAll`。因此该设置独立于 `ForceRestartAll`，既不是其别名，也不是其从属开关。

SandMan 在 **沙盒选项 > 其它杂项 > 兼容性** 下提供了反向的正向选项 **重新启动在 PCA（程序兼容性助手）作业对象中启动的强制进程**。当未设置 `NoRestartOnPCA` 或其值为 `n` 时，复选框处于勾选状态；取消勾选会写入反向设置 `NoRestartOnPCA=y`。当勾选 `ForceRestartAll` 时，SandMan 会禁用该复选框。

修正后的 `NoRestartOnPCA` 拼写于 Sandboxie Plus 1.11.4 / Classic 5.66.4 载入文档；专用复选框于 Sandboxie Plus 1.16.7 添加。

<div id="global-terminate-all-exclusion"></div>

## 全局“终止所有进程”排除

`ExcludeFromTerminateAll` 是一项按沙盒的布尔设置，默认禁用。SandMan 常规的全局 **终止所有进程** 操作会跳过配置了以下项的沙盒：

```ini
[DefaultBox]
ExcludeFromTerminateAll=y
```

这不会阻止普通的单沙盒终止、引导或驻留清理以及其他终止途径。SandMan 在 **沙盒选项 > 其它杂项 > 兼容性** 下将其显示为 **调用“终止所有进程”时，不终止此沙盒内的进程。**。设置元数据标注版本为 1.12.0。

已配置的全局终止/紧急热键在其 1 秒计数窗口内具备单独的重复触发覆盖机制：第一次触发执行常规操作，第二次快速触发有意不执行终止，第三次及之后的快速触发则会绕过排除项执行全局终止。该行为仅属于热键机制，重复点击普通菜单命令并非同一机制。

<div id="termination-route"></div>

## 终止途径

`TerminateUsingService` 是一项实质上的全局布尔设置，默认值为 `y`。启用时，Sandboxie 会先尝试由服务协助取消进程；若未成功，则回退到常规的内核调度终止路径。设为 `TerminateUsingService=n` 时会跳过服务协助尝试。

```ini
[GlobalSettings]
TerminateUsingService=n
```

这并不保证优雅关闭；它选择的是常规的逐进程终止途径，独立于 [作业对象](JobObjects.md) 中描述的 `TerminateJobObject` 行为。引导程序与驻留程序清理最终都会请求常规的全部终止行为。设置元数据标注版本为 0.8.5，目前 SandMan 未提供专用界面控件。

<div id="when-cleanup-makes-the-sandbox-empty"></div>

## 当清理使沙盒变空时

引导或驻留清理会使沙盒变空，从而间接引发 `OnBoxTerminate` 事件；这两项设置本身不会直接执行触发器。一旦 SandMan 观测到沙盒正常过渡为空状态，文档记载的生命周期可在适用情况下依次包含 `OnBoxTerminate`、恢复或 [自动删除](AutoDelete.md) 处理，以及清理前的 `OnBoxDelete`。详细顺序参见 [SandMan 触发器](SandManTriggers.md)。

<div id="sandboxie-plus-interface"></div>

## Sandboxie Plus 界面

打开 **沙盒选项 > 程序控制 > 停止行为**。

在 Sandboxie Plus 1.19.2 及更高版本中：

* 合并列表同时显示 `LeaderProcess` 与 `LingerProcess` 条目。点击 **添加程序**，然后选择 **引导程序** 或 **驻留程序** 即可添加条目。如需更改本地条目的角色，请直接编辑其 **类型**。
* 在列表下方的 **驻留清理选项** 中，可配置 **使用驻留宽容** 与 **当沙盒内程序存在可见窗口时延迟清理**。这两个选项都不会阻止 Sandboxie 在最后一个正在运行的引导程序退出时终止其余程序。

在使用旧版分栏布局的版本中，两个独立列表分别位于 **引导进程** 与 **驻留程序**，清理复选框位于 **停止选项**。

上文介绍的重启与全局终止排除控件位于 **沙盒选项 > 其它杂项 > 兼容性**。

<div id="sandboxie-control-classic"></div>

## Sandboxie Control Classic

Sandboxie Control 保留了历史上的 **程序停止** 页面：

[Sandboxie Control](SandboxieControl.md) > [沙盒设置](SandboxSettings.md) > 程序停止

![](../Media/ProgramStopSettings.png)

<div id="残留程序"></div>

### 驻留程序 {#lingering-programs}

[Sandboxie Control](SandboxieControl.md) > [沙盒设置](SandboxSettings.md) > 程序停止 > 驻留程序

![](../Media/LingeringProgramsSettings.png)

此页面用于配置 [驻留进程](LingerProcess.md)（`LingerProcess`）。[程序设置](ProgramSettings.md#linger) 窗口也提供了历史上的按程序快捷入口。

<div id="主导程序"></div>

### 引导程序 {#leader-programs}

[Sandboxie Control](SandboxieControl.md) > [沙盒设置](SandboxSettings.md) > 程序停止 > 引导程序

![](../Media/LeaderProgramsSettings.png)

此页面用于配置 [引导进程](LeaderProcess.md)（`LeaderProcess`）。[程序设置](ProgramSettings.md#leader) 窗口也提供了历史上的按程序快捷入口。

共享运行时可读取兼容的手动 INI 设置，但不应假定 Sandboxie Control Classic 为 SandMan 提供的每一项较新生命周期选项都配有专用控件。

<div id="applying-changes"></div>

## 使更改生效

`LeaderProcess` 与 `LingerProcess` 列表在 SandboxieRpcSs 初始化时加载。`LingerLeniency` 在初始化以及后续清理检查时都会读取，而 `LingerExemptWnds` 在清理求值时读取。更改引导、驻留、宽容或重启策略之后，请重启或重建受影响的沙盒进程树，以获得可预期的行为。

`ForceRestart`、`ForceRestartAll` 与 `NoRestartOnPCA` 在进程初始化时读取。`ExcludeFromTerminateAll` 在 SandMan 执行全局终止时读取，`TerminateUsingService` 则在每次相关驱动终止请求时读取。通常仅更改这些设置不需要重启服务或驱动程序。

关于单独的资源管理器窗口监视器，参见 [不自动退出资源管理器](NoAutoExitExplorer.md)。
