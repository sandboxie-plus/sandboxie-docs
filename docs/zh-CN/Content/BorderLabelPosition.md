<div id="border-label-position"></div>

# 边框标签位置

`BorderLabelPosition` 用于控制 [Sandboxie Plus 边框](BorderColor.md)上沙盒名称标签所在的边及其位置。这是从版本 1.19.1 开始提供的单个沙盒设置。必须在 `BorderColor` 中启用标签。

<div id="syntax"></div>

## 语法

`BorderLabelPosition=placement,percent[,text_mode[,movement_mode]]`

| 字段 | 值 |
| --- | --- |
| `placement` | `top`、`bottom`、`left` 或 `right`。 |
| `percent` | `0` 到 `100` 之间的整数，按扣除标签大小和边框留白后的可移动范围计算。上边和下边从左向右，左边和右边从上向下。 |
| `text_mode` | `stacked`、`stacked-compact`、`rotated` 或 `mirrored`；省略时为 `stacked`。 |
| `movement_mode` | `fixed`、`adaptive`、`adaptive-opposite` 或 `adaptive-any`；省略时为 `adaptive-any`。 |

值缺失或无效时，使用 `top,50,stacked,adaptive-any`。现有的双字段值（如 `bottom,50`）仍然有效。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
BorderLabelPosition=left,50,rotated,adaptive-any
```

这会将标签放在左边的中间位置，文字从上向下阅读。如果所选位置会被裁剪，自适应模式可能改用其他边。在英文界面中，这些控件位于 **Sandbox Options > General Options > Box Border** 的 **Sandbox label** 区域。

> [!NOTE]
> 在旧版 SandMan 布局中，边框控件位于 **General Options > Box Options > Appearance**。如果缺少某个标签位置控件，当前版本可能尚未提供该选项。有关当前布局，请参阅[边框颜色](BorderColor.md#sandman-interface)。

<div id="side-label-text"></div>

## 两侧标签文字

上边和下边的文字为横向显示。文字模式控制左边和右边的显示方式：

| 模式 | 行为 |
| --- | --- |
| `stacked` | 将正立字符纵向排列。 |
| `stacked-compact` | 将正立字符纵向排列，不增加行间距，上下各留 1 像素空白；字号不变。 |
| `rotated` | 文字从上向下阅读；英文界面中显示为 **Rotated down**。 |
| `mirrored` | 文字从下向上阅读；英文界面中显示为 **Rotated up**。 |

在字体支持时，堆叠模式会使用竖排括号。文字放不下时会被裁剪，不会缩小字体。

<div id="movement-when-clipped"></div>

## 被裁剪时的移动方式

| 模式 | 行为 |
| --- | --- |
| `fixed` | 不自动移动标签。 |
| `adaptive` | 沿所选边将被裁剪的标签向内移动。 |
| `adaptive-opposite` | 先尝试对边；如果仍被裁剪，则在所选边向内移动。 |
| `adaptive-any` | 依次尝试所选边、对边和其余各边，最后向内移动。所选边再次能够容纳标签时，会移回所选边。 |

对于能够容纳标签的其余各边，`adaptive-any` 会选择距显示器边界余量更大的边；余量相同时按固定顺序选择。应用 `BorderExcludeTaskbar` 时，自适应位置计算使用显示器工作区，否则使用显示器边界；现有的置顶窗口例外仍然适用。窗口完全位于屏幕外或可见空间不足时，可能无法完整显示标签。

`BorderColor` 的标签模式 `in` 和 `out` 相对于所选边生效。`BorderInsideMaximized` 是独立设置，即使移动模式为 `fixed`，仍可将最大化或贴靠窗口外侧的边框和标签移到内侧。有关字体选择，请参阅[边框标签字体](BorderLabelFont.md)。
