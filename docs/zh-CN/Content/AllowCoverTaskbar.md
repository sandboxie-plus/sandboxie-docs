<div id="allowcovertaskbar"></div>

# 允许覆盖任务栏

_AllowCoverTaskbar_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.14.2 起提供，默认关闭。

```ini
[DefaultBox]
BlockInterferenceControl=y
AllowCoverTaskbar=y
```

只有在 `BlockInterferenceControl=y` 时这项设置才起作用。干扰控制关掉时，_AllowCoverTaskbar_ 实际上不起任何作用。

## 行为

_AllowCoverTaskbar_ 是针对 _BlockInterferenceControl_ 部分限制的兼容选项。它本身不是独立的任务栏访问功能，也不等于允许程序随意操作 Windows 任务栏。

在 `BlockInterferenceControl=y`、`AllowCoverTaskbar=n` 时，Sandboxie 可能调整与覆盖任务栏有关的窗口位置、大小和 Z 序请求。启用 _AllowCoverTaskbar_ 后，涉及 `CreateWindowExW`、`MoveWindow` 和 `SetWindowPos` 的相关拦截操作会跳过这些具体调整。

这项设置不会关掉 _BlockInterferenceControl_ 的其余部分。对前台激活、`BringWindowToTop` API、直接移动光标、限制光标范围和隐藏光标的限制依然有效。它也不会恢复 _BlockInterferenceControl_ 在被拦截的窗口创建中移除的初始 `WS_EX_TOPMOST` 样式。

当前的应用窗口限制逻辑使用 Windows 的主显示器工作区，而不是按每台显示器分别建模任务栏。不要指望它能精确对应每一块副屏的任务栏、跨多台显示器的窗口，或特殊的 shell／应用栏布局。

## 运行时行为

_AllowCoverTaskbar_ 在沙盒化进程初始化时读取。改动设置后要重启已在运行的沙盒化进程；新启动的进程才会拿到新值。这项设置没有公开的逐程序语法。

## Sandboxie Plus 界面

该选项位于 **沙盒选项 > 常规选项 > 限制 > 其它限制**，标签为 **允许沙盒窗口覆盖任务栏**。

复选框默认不勾选，且只有在启用 **阻止对用户界面的干扰（实验性）** 后才可用。它没有专门的工具提示。

## 版本历史

_AllowCoverTaskbar_ 在 Sandboxie Plus 1.14.2 中作为 _BlockInterferenceControl_ 的兼容选项引入，默认值一直是关闭。

## 相关设置

* [Sandboxie Ini](SandboxieIni.md)
* `BlockInterferenceControl` 是本设置直接依赖的设置。
* [边框排除任务栏](BorderExcludeTaskbar.md)单独控制 Sandboxie Plus 的可视边框叠加层，不会改变应用窗口的限制。
