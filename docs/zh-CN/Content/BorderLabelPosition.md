# 边框标签位置

`BorderLabelPosition` 控制 [Sandboxie Plus 边框](BorderColor.md)上沙盒名标签贴在哪条边、处于什么位置。它是逐沙盒设置，自 1.19.1 版起提供。标签必须在 `BorderColor` 中启用。

## 用法

```ini
[DefaultBox]
BorderLabelPosition=left,50,rotated,adaptive-any
```

这会把标签放在左边一半处，文字自上而下排列。如果选定位置会把标签裁掉，自适应模式可能改选另一条边。SandMan 在 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）** 下提供了这些控件。

## 语法

```ini
BorderLabelPosition=placement,percent[,text_mode[,movement_mode]]
```

| 字段 | 取值 |
| --- | --- |
| `placement` | `top`、`bottom`、`left` 或 `right`。 |
| `percent` | 整数，`0` 到 `100`，按扣除标签尺寸和边框留白后可用范围内的位置计算。上下两条边从左往右计，左右两条边从上往下计。 |
| `text_mode` | `stacked`、`stacked-compact`、`rotated` 或 `mirrored`，省略时为 `stacked`。 |
| `movement_mode` | `fixed`、`adaptive`、`adaptive-opposite` 或 `adaptive-any`，省略时为 `adaptive-any`。 |

值缺失或不合法时使用 `top,50,stacked,adaptive-any`。已有的两字段写法（例如 `bottom,50`）依然有效。

## 侧边标签的文字

上下两条边上的文字是水平的。文字模式只影响左右两条边：

| 模式 | 行为 |
| --- | --- |
| `stacked` | 字符保持正立，竖向排列。 |
| `stacked-compact` | 字符保持正立，行间不留额外间隙，上下各留 1 像素内边距；字号不变。 |
| `rotated` | 文字自上而下阅读；在 SandMan 中显示为 **Rotated down**。 |
| `mirrored` | 文字自下而上阅读；在 SandMan 中显示为 **Rotated up**。 |

字体支持时，堆叠模式会使用竖排括号。放不下的文字会被裁掉，而不会缩小字号。

## 被裁剪时的移动方式

| 模式 | 行为 |
| --- | --- |
| `fixed` | 不自动移动标签。 |
| `adaptive` | 标签被裁剪时，沿选定的边向内移动。 |
| `adaptive-opposite` | 先试对边；对边也被裁剪时，回退到选定的边向内移动。 |
| `adaptive-any` | 依次尝试选定的边、对边，然后是其余各边，都不行时向内回退。重新放得下时会回到选定的边。 |

在放得下的其余各边中，`adaptive-any` 选择与显示器边界留白更多的那条，留白相同时按固定顺序决定。适用 `BorderExcludeTaskbar` 时，自适应摆放使用显示器工作区，否则使用显示器边界；现有的置顶窗口例外依然适用。窗口完全在屏幕外或可见空间不足时，标签可能无法完整显示。

`BorderColor` 的标签模式 `in` 和 `out` 以选定边为基准生效。`BorderInsideMaximized` 独立起作用：即使移动方式为 `fixed`，它仍可把外侧边框和标签移到最大化或贴靠的窗口之内。字体选择参见 [边框标签字体](BorderLabelFont.md)。
