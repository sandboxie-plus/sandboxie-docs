<div id="blockinterferencecontrol"></div>

# 阻止界面干扰

_BlockInterferenceControl_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.13.6 起提供。它默认关闭，目前标记为实验性。

例如：

```ini
[DefaultBox]
BlockInterferenceControl=y
```

启用后，这项设置会限制沙盒化进程执行的特定光标、前台、激活和置顶窗口操作。它不会拦截所有可能的用户界面或输入交互，因此不能当作完整的桌面隔离。

## 受影响的行为

该设置限制与下列 Windows API 相关的部分行为：

- `SetCursorPos`
- `ClipCursor`
- `ShowCursor`
- `SetForegroundWindow`
- `SetActiveWindow`
- `BringWindowToTop`
- `SwitchToThisWindow`
- 经由 `CreateWindowEx`、`MoveWindow` 和 `SetWindowPos` 执行的特定操作

这些 API 的处理方式并不相同。有些调用会被直接阻止，而部分窗口创建、定位和置顶请求则是在传给 Windows 之前被改写。

## 光标行为

_BlockInterferenceControl_ 会阻止通过 `SetCursorPos` 直接移动光标。

通过 `ClipCursor(rect)` 建立或修改光标范围同样会被阻止。`ClipCursor(NULL)` 仍然允许，以便释放已有的范围限制。

通过 `ShowCursor(FALSE)` 隐藏光标的请求会被拦下，而显示光标的请求照常放行。

这项设置并不专门拦截 `SendInput`、原始输入、鼠标捕获、光标形状改变或其它各种模拟输入的机制。其中一些路径可能受 Sandboxie 另设的保护约束。

## 前台与窗口激活

该设置会拦下通过 `SetForegroundWindow`、`SetActiveWindow`、`BringWindowToTop` 和 `SwitchToThisWindow` 发出的显式调用。

这些限制并不只针对沙盒外的目标窗口。当前行为对同一沙盒内的目标同样生效。`SetFocus` 不在本设置的范围内。

## 置顶窗口与 Z 序

对于被拦截的窗口创建路径，Sandboxie 会移除 `WS_EX_TOPMOST` 样式。在不允许覆盖任务栏时，通过 `SetWindowPos` 发出的特定 `HWND_TOPMOST` 请求也会被削弱。

该设置限制的是特定的置顶请求，并不会阻止所有常规的 Z 序变化。窗口定位和大小请求也可能被调整，以免沙盒窗口遮住任务栏。

## 允许覆盖任务栏

相关设置：

```ini
AllowCoverTaskbar=y
```

会放宽 _BlockInterferenceControl_ 围绕 `MoveWindow`、`SetWindowPos` 和特定窗口创建定位所施加的部分位置与大小限制。

_AllowCoverTaskbar_ 并不会关闭干扰控制的全部行为。尤其是，它既不会恢复被拦下的前台激活 API，也不会恢复所有置顶请求。

## 兼容性

部分被拦下的操作会向应用返回失败，而不是被悄悄放行。依赖这些受限行为运作的程序，在沙盒里的表现可能因此不同。

Sandboxie 项目提示该选项可能与游戏产生兼容问题，不建议在游戏沙盒里使用。游戏可能依赖光标范围限制、直接移动光标、前台激活，或全屏与置顶窗口行为。这条提示并不意味着每个游戏都不兼容。

## 运行时与范围

该设置在沙盒化进程初始化时读取。改动配置后通常需要重启已有进程；新启动的沙盒化进程才会拿到新值。

它作用于沙盒和进程层级，没有公开的逐程序语法。这些限制主要通过在沙盒化进程内部拦截用户态 API 来实现，而不是由内核强制执行。本设置未涵盖的其它 API 不应被假定为已被阻止。

## Sandboxie Plus 界面

该选项位于：

**沙盒选项 > 常规选项 > 限制 > 阻止对用户界面的干扰（实验性）**

默认不勾选。它的工具提示提示：阻止鼠标移动、把窗口提到最前之类的操作很可能导致游戏出现问题。

启用该选项后，**允许沙盒窗口覆盖任务栏** 控件才可用。

## 版本历史

_BlockInterferenceControl_ 在 Sandboxie Plus 1.13.6 中引入。_AllowCoverTaskbar_ 后来作为兼容选项加入。_BlockInterferenceControl_ 的默认值一直是关闭。

## 相关设置

- [Sandboxie Ini](SandboxieIni.md)
- [阻止屏幕截图](BlockScreenCapture.md)，它采用另一套屏幕截图保护机制
- [BlockInterferePower](BlockInterferePower.md)
