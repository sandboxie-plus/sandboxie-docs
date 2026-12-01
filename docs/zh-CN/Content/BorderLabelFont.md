<div id="border-label-font"></div>

# 边框标签字体

`BorderLabelFont` 用于选择 [边框颜色](BorderColor.md)上沙盒名称标签的字体。这是一项逐沙盒设置，自 1.19.1 版起提供。未设置或值为空时，使用 **Segoe UI Bold**，并沿用 `BorderColor` 的标签大小参考值。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
BorderLabelFont=Arial,bold,pt=12
```

必须在 `BorderColor` 中启用标签，标签才会显示。字体和标签大小控件位于 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）** 的 **沙盒标签（Sandbox label）** 区域。字体选择器可预览支持的原生字体；重置按钮会清除字体覆盖设置并恢复旧的大小计算方式。

> [!NOTE]
> 在旧版 SandMan 布局中，这些控件位于 **常规选项 > 沙盒选项 > 外观（Appearance）**。当前布局和本文所用译名请参阅[边框颜色](BorderColor.md#sandman-interface)。

<div id="syntax"></div>

## 语法

```ini
BorderLabelFont=family[,weight][,italic][,underline][,strikeout][,style=name][,face=name][,native=family][,pt=points][,script=id]
```

| 字段 | 含义 |
| --- | --- |
| `family` | 字体族名称。省略时使用 Segoe UI。 |
| `weight` | `thin`、`extralight`、`light`、`regular`、`medium`、`demibold`、`bold`、`extrabold` 或 `black`。默认为 bold。其他原生字重可使用 `weight=1` 到 `weight=1000` 指定。 |
| `italic`、`underline`、`strikeout` | 可选的斜体、下划线和删除线效果。 |
| `style`、`face` | 原生样式名称和完整字体名称。命名样式必须能解析为请求的原生轮廓字体。 |
| `native` | 原生 GDI 字体族名称，用于其与 Qt 字体族名称不同的情况。 |
| `pt` | 显式指定 `1` 到 `512` 之间的字号，单位为磅。省略时沿用 `BorderColor` 的旧标签大小参考值。 |
| `script` | 字体选择器记住的非负书写系统筛选 ID；`0` 表示 Any。它不会设置标签的语言、方向或渲染器字符集。 |

例如，SandMan 保存的字体选择可能如下：

```ini
BorderLabelFont=Arial,bold,style=Bold,face=Arial Bold,pt=12.50,script=1
```

命名字体的字重和斜体由原生样式元数据决定；下划线和删除线仍为独立效果。如果保存的字体不存在或无法使用，SandMan 会输出诊断信息并回退到 Segoe UI Bold。

<div id="font-names-and-compatibility"></div>

## 字体名称和兼容性

普通空格、Unicode 字符和安全标点可以保留为可读文本。对于带键的名称字段，百分号、逗号、控制字符以及首尾空白必须使用 UTF-8 百分号转义。如果字体族名称需要转义，请将第一个字段留空，并使用 `family` 键，例如：

```ini
BorderLabelFont=,bold,family=Example%2C Font
```

`family` 键优先于第一个字段。旧的字体族和仅含格式的值仍然有效；未知的旧样式标记会被忽略，最后一个字重标记生效。已识别的带键字段如果重复或格式错误，则该值无效。

有关标签位置，请参阅[边框标签位置](BorderLabelPosition.md)。
