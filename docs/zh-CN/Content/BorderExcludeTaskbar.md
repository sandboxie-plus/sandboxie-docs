<div id="borderexcludetaskbar"></div>

# 边框排除任务栏

_BorderExcludeTaskbar_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.17.3 起提供，默认开启。

```ini
[DefaultBox]
BorderExcludeTaskbar=y
```

这项设置只影响 Sandboxie Plus（SandMan）绘制的可视边框叠加层。它不会移动、缩放或裁剪被沙盒化的应用窗口。

## 边框叠加层的行为

Sandboxie Plus 把彩色边框，以及可选的沙盒名或别名标签，画在一个独立的叠加窗口中。启用 _BorderExcludeTaskbar_ 后，SandMan 会从该叠加层中裁去各显示器工作区之外的排除区域。这些区域通常包括 Windows 任务栏，也可能包括其它已注册的应用栏或预留的桌面区域。

裁剪逻辑根据每台显示器上报的显示器矩形和工作区矩形推导排除区域，因此能按显示器分别处理，也能兼顾多台显示器上的预留工作区。实际结果取决于 Windows 上报的信息；自动隐藏的任务栏、特殊的 shell 替代品和不常见的应用栏布局可能表现不同。

使用置顶行为的沙盒化目标窗口不受这种边框叠加层裁剪的限制。这只是叠加层绘制的例外，并不代表该应用有权改变任务栏行为。

彩色边框和沙盒标签画在同一个叠加层中，所以排除区域会同时作用于两者与预留工作区相交的部分，采用标签的边框模式也包括在内。

只有在 Sandboxie Plus 显示可视沙盒边框或标签时，_BorderExcludeTaskbar_ 才有意义。如果边框显示已关闭，就没有可供该设置裁剪的叠加层。参见 [边框颜色](BorderColor.md)。

## 配置与运行时行为

这项设置可以按沙盒配置。全局配置中的值作为回退，默认开启。没有公开的逐程序语法。

这是 SandMan 的叠加层行为，所以改动设置后不需要重启沙盒化应用。边框区域重建时改动就会生效。在聚焦窗口边框模式下，可能需要重新聚焦、移动或缩放目标窗口，改动后的排除效果才会显现。

在当前 SandMan 布局中，请打开 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）**，在 **可见性（Visibility）** 下找到 **任务栏（Taskbar）**：

| 选项 | 应用后对应的配置 |
| --- | --- |
| **使用继承/默认设置（Use inherited/default setting）** | 选择该项而非某个显式值时，会移除沙盒上的直接覆盖；此时跟随全局值，若没有设置全局值则使用默认的开启状态。 |
| **避免覆盖任务栏（Avoid covering the taskbar）** | 写入 `BorderExcludeTaskbar=y`。 |
| **允许覆盖任务栏（Allow covering the taskbar）** | 写入 `BorderExcludeTaskbar=n`。 |

当边框模式为 **边框已禁用（Border disabled）** 时，该选择器被禁用。允许叠加层覆盖任务栏不会改变由 [Allow Cover Taskbar](AllowCoverTaskbar.md) 控制的应用窗口限制。

> [!NOTE]
> 旧版 SandMan 布局把边框控件放在 **常规选项 > 沙盒选项 > 外观（Appearance）** 下，可能不提供这个选择器。如果没有，请直接在 INI 文件中配置 `BorderExcludeTaskbar`。

## 版本历史

_BorderExcludeTaskbar_ 在 Sandboxie Plus 1.17.3 中引入。最初只配合全窗口边框行为，当前实现也适用于聚焦窗口边框模式。它的默认值始终是开启。

## 相关设置

* [Sandboxie Ini](SandboxieIni.md)
* [边框颜色](BorderColor.md)
* [Allow Cover Taskbar](AllowCoverTaskbar.md)控制的是部分应用窗口限制，与本边框叠加层设置相互独立。
