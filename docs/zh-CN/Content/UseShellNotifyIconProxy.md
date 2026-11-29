# 使用 Shell 通知图标代理

_UseShellNotifyIconProxy_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它决定受支持的 `Shell_NotifyIcon` 操作是否经由 Sandboxie 的 GUI 代理转发，从而通过真实的桌面 shell 创建或更新通知区域图标。

```ini
[DefaultBox]
UseShellNotifyIconProxy=y
```

也可以关闭该设置，或只对某个程序生效：

```ini
UseShellNotifyIconProxy=n
UseShellNotifyIconProxy=program1.exe,y
UseShellNotifyIconProxy=program2.exe,n
```

还可以用取反的映像选择器，把规则应用到除某个程序之外的所有程序：

```ini
UseShellNotifyIconProxy=n
UseShellNotifyIconProxy=!program.exe,y
```

## 默认行为

默认值取决于沙盒的窗口访问配置：

- 生效中的 [`OpenWinClass=*`](OpenWinClass.md) 会让代理默认开启。显式写 `UseShellNotifyIconProxy=n` 可关闭。
- 没有 `OpenWinClass=*` 时代理默认关闭。显式写 `UseShellNotifyIconProxy=y` 可开启。

代理路径还要求 Sandboxie 的 GUI 代理服务可用。应用隔间模式和 `NoSandboxieDesktop=y` 都不使用该服务，因此在这些模式下无法靠这项设置强行启用代理。

## 兼容范围

这是一项通知区域／托盘图标的兼容设置。当沙盒化程序的托盘图标不显示，或无法通过直接路径正确更新时，它可能有所帮助。

它不会代理所有 shell API 或窗口消息，不会授予对宿主窗口的通用访问权，也不会改变已配置的 `OpenWinClass` 规则。

如果代理通道无法成功使用，Sandboxie 可以回退到直接调用原生通知图标路径。应用不应把某一种特定的 Windows 错误当作所有失败情形的标志。

## 应用更改

Sandboxie 在处理通知图标调用时会检查这项设置，但周围采用的 GUI 模式和代理是否可用是在进程初始化时确定的。改动这项设置或相关 GUI 配置后，要重启受影响的应用。

SandMan 和 Sandboxie Control Classic 都没有为这项设置提供专门的控件。请手工修改 `Sandboxie.ini`，或通过 INI 编辑器配置。

## 版本历史

- Sandboxie Plus 1.17.5 / Classic 5.72.5 引入该代理，用于改善 `OpenWinClass=*` 下托盘图标的兼容性。
- Sandboxie Plus 1.18.4 / Classic 5.73.4 允许在 `OpenWinClass=*` 之外显式启用，同时保留按条件决定的默认值。

## 相关配置

- [开放窗口类](OpenWinClass.md)
- [Sandboxie Ini](SandboxieIni.md)
