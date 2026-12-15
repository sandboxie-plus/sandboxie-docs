# 开放 Window Station

<div id="openwndstation"></div>

`OpenWndStation` 为兼容性放宽 Sandboxie 常规的桌面与 Window Station 隔离路径。它是 [Sandboxie Ini](SandboxieIni.md) 中一项对整个沙盒生效的设置，默认禁用。它会改变 GUI 初始化、部分 API 钩子、令牌处理以及作业对象 UI 限制；它不会为沙盒创建独立的桌面。[^1][^2][^3]

<div id="syntax"></div>

## 语法

`OpenWndStation=(y|n)`

- `y` 为该沙盒启用这项兼容性放宽。
- `n` 保留常规的桌面与 Window Station 隔离路径。没有其它有效配置覆盖它时，这就是默认值。

本设置不支持 [UseSbieWndStation](UseSbieWndStation.md) 和 [UseSbieDeskHack](UseSbieDeskHack.md) 所使用的 `program.exe,value` 写法。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
OpenWndStation=y
```

只有在应用程序确实需要更宽泛的兼容路径时才使用它。要恢复常规路径，请设置 `OpenWndStation=n`；如果没有任何全局值或模板值启用它，也可以直接移除该条目。

> [!WARNING]
> 启用本设置会削弱桌面隔离，包括部分令牌限制与作业对象限制。它比两个 `UseSbie*` 兼容设置更宽泛，并不是它们的等效替代品。

更改本设置后，请重新启动受影响的沙盒化进程树。已存在的进程不会因为编辑 INI 文件而重建其令牌、GUI 引导或作业对象设置。

<div id="gui-initialization-and-hooks"></div>

## GUI 初始化与钩子

通常，Sandboxie 在初始化期间先使用临时的占位 GUI 对象，之后再把这些句柄替换为真实交互式 Window Station 和桌面的句柄。设置 `OpenWndStation=y` 后，它跳过这条占位对象引导路径，使 Windows 能把进程更直接地连接到交互式对象。[^1]

`Gui_InitEnum` 这一组桌面与 Window Station 钩子不再安装，其中包括常规的 `CreateWindowStation`、`CreateDesktop` 和 `OpenDesktop` 兼容包装函数。`UseSbieDeskHack` 所使用的相关安全信息钩子也会被关闭。[^1][^4]

这不会禁用全部 GUI 钩子，也不会禁用独立的窗口类、窗口消息或剪贴板策略。设置 `NoSecurityIsolation=y` 时，常规的 GUI 引导、令牌替换以及相关的作业对象 UI 限制路径本就已被绕过，因此对这几个机制来说，`OpenWndStation` 在很大程度上是多余的。共享架构与相互作用参见[沙盒桌面与 Window Station](SandboxDesktop.md)。

<div id="token-and-integrity-behavior"></div>

## 令牌与完整性行为

在常规的受限令牌路径下，Sandboxie 使用不受信任完整性，并对登录 SID 组施加限制。设置 `OpenWndStation=y` 后改用低完整性，并保留带 `SE_GROUP_LOGON_ID` 标记的组。[^2]

还有两个相关的令牌选项会影响这一区别：

- `NoUntrustedToken=y` 独立地选择低完整性而非不受信任完整性。
- `KeepTokenIntegrity=y` 保留源完整性级别，会取代上述「低完整性还是不受信任完整性」的选择。

这些改动不会保留原始令牌的所有属性。管理员组、特权以及其它令牌限制仍然各自独立生效。

<div id="job-object-ui-restrictions"></div>

## 作业对象 UI 限制

设置 `OpenWndStation=y` 时，Sandboxie 会通过其作业对象设置省去常规的基础 UI 限制集：[^3]

- `JOB_OBJECT_UILIMIT_EXITWINDOWS`；
- `JOB_OBJECT_UILIMIT_HANDLES`；
- `JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS`；
- `JOB_OBJECT_UILIMIT_READCLIPBOARD`。

进程仍可能属于某个 Sandboxie 作业对象。省去这些限制并不会关闭全部剪贴板钩子，不会移除文件系统、注册表、IPC 或网络隔离，也不会授予对 GUI 对象的无限制访问。

<div id="sandbox-options"></div>

## 沙盒选项

在 SandMan 中，打开 **沙盒选项（Sandbox Options） > 安全选项（Security Options） > 安全隔离（Security Isolation） > 桌面隔离（Desktop Isolation）**，使用：

**打开 Window Station（通过减少桌面隔离来提高兼容性）（Open Window Station (improves compatibility by reducing desktop isolation)）**

勾选该复选框会写入 `OpenWndStation=y`。取消勾选会移除沙盒中的显式值，而不是写入 `n`，因此继承来的全局值或模板值可能因此生效。只有在没有任何继承值启用它时，未勾选状态才对应运行时的默认关闭状态。[^5]

运行时行为位于 Sandboxie 的共享组件中；这个 SandMan 控件并不表示 Sandboxie Control Classic 中有等效控件。

<div id="version-history"></div>

## 版本历史

- **在 1.15.6 / 5.70.6 中变更：** 修复了一处 Windows 10 蓝屏（BSoD）问题，涉及 `OpenWndStation=y` 与调用 `CreateDesktopA/W` 的应用。当前路径会省去相关的作业对象 UI 限制；旧的故障不是当前仍有记录的限制。[^6]
- **在 1.16.7 / 5.71.7 中变更：** 通过在加入 Sandboxie 组之前先保留登录 SID，修复了与 `SandboxieAllGroup=y` 的相互影响。[^7]

<div id="related-pages"></div>

## 相关页面

- [沙盒桌面与 Window Station](SandboxDesktop.md)
- [UseSbieWndStation](UseSbieWndStation.md)
- [UseSbieDeskHack](UseSbieDeskHack.md)
- [高级令牌设置](AdvancedTokenSettings.md)
- [开放窗口类](OpenWinClass.md)
- [不重命名窗口类](NoRenameWinClass.md)

[^1]: 来源：[GUI initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/gui.c#L963-L977) 与 [Desktop/Window Station hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L250)，1.19.1 / 5.74.1。
[^2]: 来源：[Token integrity selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L1320-L1351)、[integrity-preservation override](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L2344-L2359)，以及 [logon-SID preservation](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L1424-L1433)。
[^3]: 来源：[GuiServer Job Object UI restrictions](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/svc/GuiServer.cpp#L1070-L1092)。
[^4]: 来源：[ADVAPI security-information hook gate](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L244-L253) 与 [NTMARTA hook gate](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L685-L688)。
[^5]: 来源：[SandMan loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L229)、[saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L501)，以及 [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199)。
[^6]: 来源：[1.15.6 / 5.70.6 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L878-L896)。
[^7]: 来源：[1.16.7 / 5.71.7 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L561-L570)。
