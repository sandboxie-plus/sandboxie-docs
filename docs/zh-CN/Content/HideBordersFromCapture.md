<div id="hidebordersfromcapture"></div>

# 从屏幕捕获中隐藏边框

_HideBordersFromCapture_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.17.3 起提供。

```ini
[DefaultBox]
HideBordersFromCapture=y
```

这项设置针对的是 Sandboxie Plus 的可视边框叠加层，而不是沙盒化应用的内容。启用它并不会让应用自己的窗口变得无法被截取。

## 截取行为

Sandboxie Plus（SandMan）会为绘制彩色边框和沙盒名／别名标签的那个独立窗口设置 Windows 显示亲和性。启用 _HideBordersFromCapture_ 时，SandMan 先请求 `WDA_EXCLUDEFROMCAPTURE`；如果 Windows 拒绝该请求，就回退到 `WDA_MONITOR`。关闭该设置时，叠加层使用 `WDA_NONE`。

`WDA_EXCLUDEFROMCAPTURE` 会要求兼容的 Windows 截取路径略过该叠加层窗口，从 Windows 10 版本 2004 起受支持。在更早的 Windows 版本上，微软文档说明该值的行为等同于 `WDA_MONITOR`。`WDA_MONITOR` 回退能让叠加层在显示器上可见，但在别处可能显示为空白；`WDA_NONE` 则不加任何显示亲和性限制。兼容的操作系统级截取路径通常会略过或抹掉 Sandboxie 边框叠加层，但并不保证与每一种截取或录屏工具都兼容。

由于彩色边框和标签共用同一个叠加层，显示亲和性设置对两者同时生效。除非另有独立设置干预，沙盒化应用的内容仍然可以被截取。

Windows 显示亲和性不是 DRM 机制，也不是安全边界。这个选项的用意是让 Sandboxie 的可视边框和标签不出现在兼容的截图或录屏中；它并不为沙盒化应用提供截图防护。

Windows API 的语义与限制参见微软的 [`SetWindowDisplayAffinity` 文档](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity)。

## 默认值与配置范围

_HideBordersFromCapture_ 的元数据默认值是关闭。显式的逐沙盒值优先，其次是显式的全局值。如果两者都不存在，SandMan 使用沙盒本地的 _CoverBoxedWindows_ 值作为回退。如果沙盒内两项设置都未启用，实际行为就是关闭。

这个回退专门指向沙盒本地的 _CoverBoxedWindows_ 值，不会使用该设置经由模板或全局继承来的值。_HideBordersFromCapture_ 没有公开的逐程序语法。

## 运行时行为

已有的 SandMan 边框叠加层可以动态更新显示亲和性状态，边框子系统也会刷新已有的叠加层。通常不需要重启沙盒化应用。

在当前 SandMan 布局中，请打开 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）**，在 **可见性（Visibility）** 下找到 **屏幕捕获（Screen capture）**：

| 选项 | 应用后对应的配置 |
| --- | --- |
| **使用继承/自动设置（Use inherited/automatic setting）** | 选择该项而非某个显式值时，会移除沙盒上的直接覆盖；此时应用全局值或上文所述的自动回退。 |
| **从捕获中隐藏边框与标签（Hide border and label from capture）** | 写入 `HideBordersFromCapture=y`。 |
| **在捕获中包含边框与标签（Include border and label in capture）** | 写入 `HideBordersFromCapture=n`。 |

当边框模式为 **边框已禁用（Border disabled）** 时，该选择器被禁用。它只控制 SandMan 的叠加层，不控制对应用程序自身的截图防护。

> [!NOTE]
> 旧版 SandMan 布局把边框控件放在 **常规选项 > 沙盒选项 > 外观（Appearance）** 下，可能不提供这个选择器。如果没有，请直接在 INI 文件中配置 `HideBordersFromCapture`。

## 相关设置

* [Sandboxie Ini](SandboxieIni.md)
* [边框颜色](BorderColor.md)控制可视边框是否显示以及如何显示。
* [覆盖沙盒窗口](CoverBoxedWindows.md)针对的是沙盒化应用窗口的截取与显示亲和性行为，而 _HideBordersFromCapture_ 针对的是 SandMan 的边框与标签叠加层。两者的回退和继承语义并不相同。
* [阻止屏幕截图](BlockScreenCapture.md)独立控制沙盒化进程发起的截取操作，它不决定 SandMan 的叠加层是否会出现在兼容的宿主侧截取路径中。

## 版本历史

_HideBordersFromCapture_ 在 Sandboxie Plus 1.17.3 中引入，目的是把边框叠加层的截取行为从范围更广的 _CoverBoxedWindows_ 行为中分离出来。它的显式元数据默认值仍为关闭，并受上文所述运行时回退的影响。
