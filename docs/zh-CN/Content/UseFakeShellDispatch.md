# 使用伪 Shell Dispatch

_UseFakeShellDispatch_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.17.3 起提供。它提供 Shell 自动化的兼容回退，默认启用。

```ini
[DefaultBox]
UseFakeShellDispatch=y
```

这项设置既不替代所有 COM 激活，也不仿真完整的 Windows Shell，并且不限于 Electron 或 WebView2 应用。

## Shell Dispatch 行为

对于经由 `IShellWindows::FindWindowSW` 发出的符合条件的桌面 dispatch 请求，Sandboxie 可以保留一个可用的沙盒本地 dispatch 对象，或回退到一条部分合成的 Shell Dispatch 链。

在常规的安全隔离沙盒中，Sandboxie 先尝试保留一个与该沙盒关联、确实可用的真实 Shell dispatch。如果它不可用，可能会再试其它可用的真实 Shell Dispatch 路径，之后才回退到合成实现。

在隔间模式下，符合条件的桌面 dispatch 请求会使用合成的 Shell Dispatch 链，而不是原本的宿主桌面 dispatch。该行为只针对符合条件的 Shell Dispatch 请求，并不是对所有 COM 通信的通用替换。

该回退支持这条兼容路径所需的核心 `IShellDispatch` 和 `IShellDispatch2` 接口，不承诺支持较新的 `IShellDispatch3` 到 `IShellDispatch6` 接口。

## 支持的操作

合成对象提供了一组有限的属性和动作，包括：

- `Application`
- `Parent`
- `Windows`
- `Open`
- `Explore`
- `ControlPanelItem`
- `ShellExecute`

`Open`、`Explore`、`ControlPanelItem` 和 `ShellExecute` 可以通过 Sandboxie 现有的 shell 执行路径执行真实的 Shell 动作，而不只是返回一个编造的成功结果。

这个回退有意只做一部分，不实现完整的 `IShellDispatch` 或 `IShellDispatch2` 接口面。`BrowseForFolder`、`MinimizeAll`、`ShutdownWindows`、`FindFiles` 和 `ServiceStart` 等操作是尚未实现的典型例子。不受支持的操作可能返回“未实现”或“找不到成员”之类的 COM 失败，而不是被悄悄当作成功。

因此，一个符合条件的请求可能出现几种结果：使用真实可用的 dispatch、使用合成的 dispatch、对不支持的合成操作报错，或在所需接口或对象无法创建时返回 COM 失败。

## 逐进程配置

_UseFakeShellDispatch_ 支持带映像限定的值：

```ini
[DefaultBox]
UseFakeShellDispatch=y
UseFakeShellDispatch=problem.exe,n
UseFakeShellDispatch=another.exe,y
```

未限定的值提供沙盒级的常规默认值。带进程限定的条目可以为特定可执行文件关闭或开启该行为，精确到映像的设置会按 Sandboxie 常规的按映像配置行为优先。

## Electron 与 WebView2

这项功能在引入时部分是为了解决 WebView2 相关软件遇到的 Shell Dispatch 兼容问题，但实现本身是通用的。它是一个 Shell 自动化兼容回退，也可能对某些基于 WebView2 的应用有帮助。

_UseFakeShellDispatch_ 与 [使用 Electron 检测](UseElectronDetection.md)是彼此独立的兼容控制：

- _UseFakeShellDispatch_ 不依赖 Chrome 或 Electron 的进程分类。
- _UseElectronDetection_ 不会开启或关闭伪 Shell Dispatch。
- _UseFakeShellDispatch_ 在出现符合条件的 Shell Dispatch 调用时评估，而 _UseElectronDetection_ 是在启动期间对进程分类。

## COM 与隔离方面的考虑

Sandboxie 常规的 COM 和 CLSID 限制依然适用。回退本身不会授予 `OpenClsid` 访问权，也不会绕过 `ClosedClsid` 的处理；初始的 COM 激活必须先通过 Sandboxie 的正常路径成功，`IShellWindows` 兼容钩子才会起作用。`BoxedCOM` 是一项范围更广的相关 COM 隔离设置，而不是这个回退的前提条件。

该设置减少了对宿主资源管理器 dispatch 对象的依赖，同时把受支持的 Shell 动作导向 Sandboxie 现有的 shell 执行路径。它是兼容机制，不是独立的安全边界。由此发起的启动仍可能受另行配置的[分离沙盒进程](BreakoutProcess.md)或[分离文档](BreakoutDocument.md)规则影响；本设置本身不会产生分离行为。

## 应用更改

该设置在出现符合条件的 `FindWindowSW` 请求时，按当前映像判断是否生效。配置改动可以影响已在运行的进程后续符合条件的调用，但不会追溯替换已经返回的 COM 对象或结果。通常不必仅为了后续符合条件的调用能用上新值而重启应用。

## Sandboxie Plus 界面

SandMan 目前没有为 _UseFakeShellDispatch_ 提供专用复选框。请通过 Sandboxie 的 INI 配置设置。没有复选框并不意味着该功能被关闭；它的运行时默认值是启用。

## 版本历史

_UseFakeShellDispatch_ 在 Sandboxie Plus 1.17.3 中引入。它默认启用，支持按进程关闭，目前没有专门的 SandMan 复选框。

## 相关配置

- [Sandboxie Ini](SandboxieIni.md)
- [分离沙盒进程](BreakoutProcess.md)
- [分离文档](BreakoutDocument.md)
- `OpenClsid`
- `ClosedClsid`
- `BoxedCOM`
