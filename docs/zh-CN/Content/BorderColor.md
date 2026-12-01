# 边框颜色

_BorderColor_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它控制 SandMan 在适用的沙盒化窗口周围显示的彩色边框及可选沙盒名称标签。边框仅为可视指示，不会调整或移动应用窗口，也不改变沙盒隔离。

<div id="syntax"></div>

## 语法

当前格式为：

```ini
BorderColor=#hex_color_code,border_mode,border_width,border_color_alpha,label_mode[,label_font_size]
```

例如：

```ini
[DefaultBox]
BorderColor=#00FFFF,ttl,6,192,in,6
```

颜色以六位十六进制值按 #BBGGRR 顺序给出：蓝、绿、红。

* 井号前缀一个六位十六进制数字。
* 前两位数字表示蓝色分量。
* 接下来的两位数字表示绿色分量。
* 最后两位数字表示红色分量。

其余字段的含义如下：

| 字段 | 取值与行为 |
| --- | --- |
| `border_mode` | 选择边框显示的时机与位置。参见[边框模式](#border-modes)。 |
| `border_width` | 边框宽度，单位为像素。当前默认值为 `6`。 |
| `border_color_alpha` | 边框不透明度，取值范围 `0` 到 `255`。当前默认值与非法值回退值均为 `192`。 |
| `label_mode` | `no` 隐藏标签，`out` 把标签放在所选边的边框外侧，`in` 把标签放在边框内侧。 |
| `label_font_size` | 标签的可选参考大小。省略或非法时，使用边框宽度。 |

<div id="border-modes"></div>

## 边框模式

SandMan 目前把主要模式呈现如下：

| INI 模式 | SandMan 标签 | 行为 |
| --- | --- | --- |
| `off` | **边框已禁用（Border disabled）** | 不显示边框。 |
| `ttl` | **仅当标题获得焦点时显示（Show only when title is in focus）** | 按标题焦点行为显示边框。 |
| `on` | **始终显示（仅聚焦窗口）（Always show (focused window only)）** | 为获得焦点的适用窗口显示边框。 |
| `all` | **为此沙盒中的所有窗口显示（Show for all windows in this box）** | 为该沙盒中所有适用的窗口显示边框。 |

`ttloutside`、`onoutside` 和 `alloutside` 变体使用对应模式，但把边框绘制在应用程序框架之外。SandMan 在选择器里用 **(outside)** 标识这些条目。

运行时还接受 `ttllbl`、`onlbl` 和 `alllbl`。这些仅标签形式只显示沙盒名或别名，不绘制彩色边框。仅标签模式使用非外侧摆放；该模式不保留 `outside` 后缀。

<div id="label-placement"></div>

## 标签位置

`label_mode` 字段对应以下 SandMan 选项：

| INI 值 | SandMan 标签 |
| --- | --- |
| `no` | **不在边框中显示（Don't show in border）** |
| `out` | **显示在边框外侧（Show outside the border）** |
| `in` | **显示在边框内侧（Show within the border）** |

[边框标签位置](BorderLabelPosition.md)选择所在边、该边上的位置、侧边文字方向，以及被裁剪时的移动方式。[边框标签字体](BorderLabelFont.md)选择字体和可选的显式磅值。

显示的文字可能受沙盒别名以及 [沙盒别名](BoxAlias.md)中所述的全局别名显示设置影响。

<div id="borderinsidemaximized"></div>

## BorderInsideMaximized

_BorderInsideMaximized_ 控制外侧边框或摆放于外侧的标签在窗口最大化或贴靠（snapped）时如何放置。该设置默认启用。

启用后，当外侧摆放会超出应用程序框架时，SandMan 会在这样的窗口内侧绘制叠加层。这只改变边框叠加层的摆放位置，不改变应用程序窗口的大小或位置。

要关闭自动的内侧摆放：

```ini
[DefaultBox]
BorderInsideMaximized=n
```

设置元数据把 _BorderInsideMaximized_ 记为 1.18.1 版引入，而该功能在 Sandboxie Plus 1.18.2 / Classic 5.73.2 的发布说明中描述。

<div id="sandman-interface"></div>

## SandMan 界面

在当前 SandMan 中，边框控件位于 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）**。

> [!NOTE]
> 在旧版 SandMan 布局中，边框控件位于 **常规选项 > 沙盒选项 > 外观**。如果没有 **沙盒边框（Box Border）** 选项卡，请在旧位置查找。选项卡位置变化不需要重命名现有的 INI 设置。

本节中带英文对照的项目采用与现有术语一致的说明性译名，便于识别对应控件。实际界面的文字可能因版本和翻译情况而有所不同。

| 区域 | 控件 |
| --- | --- |
| **边框（Frame）** | 边框模式、颜色、宽度、不透明度，以及 **最大化或贴靠时显示在窗口内侧（Inside when maximized or snapped）**。 |
| **沙盒标签（Sandbox label）** | 标签的显示与内外侧摆放、仅标签显示、大小、字体、所在边、位置、侧边文字方向和自适应移动。 |
| **可见性（Visibility）** | **任务栏（Taskbar）**（[BorderExcludeTaskbar](BorderExcludeTaskbar.md)）和 **屏幕捕获（Screen capture）**（[HideBordersFromCapture](HideBordersFromCapture.md)）。 |

**最大化或贴靠时显示在窗口内侧** 控制 `BorderInsideMaximized`；当边框或已启用的标签位于外侧时可用。字体和位置控件要求启用标签；任务栏和捕获选项要求启用边框模式，包括仅显示标签的模式。

这些控件只影响 SandMan 绘制的边框和标签叠加层，不会改变应用程序窗口的大小、位置或沙盒隔离。SandMan 必须保持运行才能显示叠加层。

<div id="sandboxie-control-classic"></div>

## Sandboxie Control Classic

Sandboxie Control Classic 在[沙盒设置 > 外观](AppearanceSettings.md)下提供其既有的边框控件。Classic 可用的控件可能不同于当前 SandMan 的模式与选项；特别是不要假定历史 Classic 界面会暴露每一个较新的 SandMan 模式。
