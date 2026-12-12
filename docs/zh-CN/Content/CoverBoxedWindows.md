# 覆盖沙盒窗口

_CoverBoxedWindows_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，它要求 Windows 把符合条件的沙盒化应用程序窗口从兼容的捕获途径中排除。它并不会让每一个沙盒窗口在所有情况下都无法被捕获。

```ini
[DefaultBox]
CoverBoxedWindows=y
```

默认值为 `n`。

<div id="how-it-works"></div>

## 工作方式

Sandboxie 会拦截沙盒化进程中的 ANSI 与 Unicode `CreateWindowEx` 路径。当某个窗口在父窗口/所有者参数为空的情况下创建成功后，Sandboxie 会以 `WDA_EXCLUDEFROMCAPTURE`（`0x00000011`）调用 Windows 的 `SetWindowDisplayAffinity` API。

这适用于经由上述被拦截的创建路径创建的、符合条件的无父窗口。Sandboxie 不会把该显示亲和性递归应用到子窗口，也不会应用到以非空父窗口/所有者参数创建的所属窗口。当前实现不检查 `SetWindowDisplayAffinity` 是否成功，调用失败时也不会重试或采用回退方案。

<div id="windows-behavior-and-limitations"></div>

## Windows 行为与限制

Microsoft 的文档指出，`SetWindowDisplayAffinity` 要求目标是由调用进程拥有的顶层窗口，并且只在桌面窗口管理器正在合成桌面时生效。它影响的是操作系统公开的一组特定捕获功能，而不是每一种捕获手段。

从 Windows 10 版本 2004 起，`WDA_EXCLUDEFROMCAPTURE` 才提供其排除行为。在更早的受支持 Windows 版本上，Microsoft 的文档说明该值的行为等同于 `WDA_MONITOR`，即在显示器上显示该窗口，但在其他场合呈现为没有内容。

Windows 的显示亲和性不是一项安全功能，也不构成 DRM 保证。捕获结果取决于 Windows 以及所使用的捕获途径。参见 Microsoft 的 [`SetWindowDisplayAffinity` 文档](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity)。

此外还有一些本项目特有的限制：

- _CoverBoxedWindows_ 目前对 128 及以后版本的 Chromium 内核浏览器不起作用；[issue #4302](https://github.com/sandboxie-plus/Sandboxie/issues/4302) 仍处于开启状态。
- 不支持 `cmd.exe` 这类控制台应用程序。
- 不要假定子窗口、所属窗口或其他未被处理的窗口也会获得显示亲和性。

<div id="configuration-and-runtime-changes"></div>

## 配置与运行时变更

_CoverBoxedWindows_ 是一项沙盒设置。当沙盒本身没有提供覆盖值时，正常模板与全局回退值可以共同决定其有效值。

该值会在沙盒化进程初始化其 GUI 钩子时被缓存，并且会在每个符合条件的窗口创建时请求亲和性。更改设置不会更新已在运行的进程，也不会为已有窗口补加亲和性。更改后请重启受影响的沙盒化应用程序；通常不需要重启 SandMan、服务或驱动程序。

<div id="sandman"></div>

## SandMan

请打开 **沙盒选项 > 安全选项 > 沙盒保护**，然后使用：

> 阻止进程捕获在沙盒中的窗口的图像

项目元数据将这项设置归类为实验性功能。

<div id="related-settings"></div>

## 相关设置

- [阻止屏幕截图](BlockScreenCapture.md) 限制沙盒化进程针对桌面或其沙盒之外的窗口发起的特定捕获尝试。
- [HideBordersFromCapture](HideBordersFromCapture.md) 单独作用于 SandMan 的边框与标签叠加层。

<div id="version-history"></div>

## 版本历史

该功能最初以 `IsProtectScreen` 之名在 Sandboxie Plus 1.13.2 / Classic 5.68.2 引入，并在 1.13.3 / 5.68.3 得到修复。它在 1.13.6 / 5.68.6 更名为 `CoverBoxedWindows`。
