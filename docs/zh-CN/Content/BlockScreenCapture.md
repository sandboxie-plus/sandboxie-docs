# 阻止屏幕截图

_BlockScreenCapture_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，用于限制沙盒化进程对桌面或同一沙盒之外窗口发起的一部分捕获尝试。它覆盖 USER32 与 GDI 中部分常见的捕获路径，并不是完整的屏幕捕获防护机制。

```ini
[DefaultBox]
BlockScreenCapture=y
```

默认值为 `n`。

<div id="what-it-intercepts"></div>

## 拦截范围

在常规 GUI 隔离生效的情况下，启用 _BlockScreenCapture_ 后，Sandboxie 会拦截以下 USER32 函数：

- `GetDC`
- `GetWindowDC`
- `GetDCEx`
- `PrintWindow`
- `ReleaseDC`

对于 `GetDC`、`GetWindowDC` 和 `GetDCEx`，若请求的目标是空窗口句柄、桌面窗口或同一沙盒之外的窗口，调用会收到一个由占位位图支撑的兼容内存 DC，而不是真实的显示器或窗口 DC。`ReleaseDC` 能够识别并释放这些替代 DC。

对上述同一类外部目标，`PrintWindow` 会失败、返回零，并把 Windows 错误设为“拒绝访问”。目标为同一沙盒内窗口的调用仍可执行正常的 API 操作。

当 ANSI 与 Unicode 版本的 `CreateDC` 路径请求 `DISPLAY` 驱动且未指定具体设备时，Sandboxie 也会拦截，并以占位 DC 替代。当前实现并不挂钩 `BitBlt` 或 `StretchBlt` 本身。

<div id="scope-and-limitations"></div>

## 适用范围与限制

此设置属于实验性功能，可能导致界面显示异常。正如 SandMan 的工具提示所述，它只阻止部分常见的屏幕捕获方式。不要把它当作能够防范所有捕获 API、捕获程序、显示驱动或录制手段的保护。

配置了 `OpenWinClass=*` 时，SandMan 会禁用常规的 _BlockScreenCapture_ 复选框，Sandboxie 也不再安装上文所述的主要 USER32 拦截路径。如果手动强制启用该设置，独立的 GDI 显示 DC 拦截仍可初始化，但不应把这种部分生效的行为视为正常或完整的捕获防护。

<div id="configuration-and-runtime-changes"></div>

## 配置与运行时变更

_BlockScreenCapture_ 是沙盒级设置。当沙盒本身没有提供覆盖值时，常规模板与全局回退值可以共同决定它的有效值。

该值在沙盒化进程初始化 GUI/GDI 钩子时被缓存。修改后请重启受影响的沙盒化应用程序；通常不需要重启 SandMan、服务或驱动程序。

<div id="sandman"></div>

## SandMan

打开 **沙盒选项 > 常规选项 > 限制**，然后使用：

> 阻止沙盒进程捕获窗口图像（实验性，可能会导致UI故障）

工具提示为：

> 此功能仅能阻止常见的一些，而不是所有的屏幕捕获方法。

<div id="related-settings"></div>

## 相关设置

- [覆盖沙盒窗口](CoverBoxedWindows.md) 请求 Windows 在支持的捕获路径中排除符合条件的沙盒化应用程序窗口。
- [从屏幕捕获中隐藏边框](HideBordersFromCapture.md) 作用于 SandMan 单独绘制的边框与标签叠加层。

这些控件相互独立，作用方向也不同。

<div id="version-history"></div>

## 版本历史

该功能以 `IsBlockCapture` 之名在 Sandboxie Plus 1.13.4 / Classic 5.68.4 中引入，并在 1.13.6 / 5.68.6 中更名为 `BlockScreenCapture`，同一版本还包含针对 Windows 7 与 KeePass 的兼容性修复。
