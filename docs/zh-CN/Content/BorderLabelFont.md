# 边框标签字体

`BorderLabelFont` 指定 [Sandboxie Plus 边框](BorderColor.md)上沙盒名标签所用的字体。它是逐沙盒设置，自 1.19.1 版起提供。不写或留空时使用 **Segoe UI Bold**，并沿用 `BorderColor` 中已有的标签大小参照。

## 用法

```ini
[DefaultBox]
BorderLabelFont=Arial,bold,pt=12
```

标签必须在 `BorderColor` 中启用才会显示。SandMan 也在 **沙盒选项 > 常规选项 > 沙盒边框（Box Border）** 下提供了字体和标签大小控件。字体选择器可以预览系统支持的字体；它的“重置”按钮会清除字体覆盖，恢复旧有的尺寸计算方式。

## 语法

```ini
BorderLabelFont=family[,weight][,italic][,underline][,strikeout][,style=name][,face=name][,native=family][,pt=points][,script=id]
```

| 字段 | 含义 |
| --- | --- |
| `family` | 字体族。省略时使用 Segoe UI。 |
| `weight` | `thin`、`extralight`、`light`、`regular`、`medium`、`demibold`、`bold`、`extrabold` 或 `black`，默认粗体。其它字重可用 `weight=1` 到 `weight=1000` 指定。 |
| `italic`、`underline`、`strikeout` | 可选的格式效果。 |
| `style`、`face` | 字形样式名和完整的字体外观名。命名字形必须能对应到所要求的字体轮廓。 |
| `native` | 与 Qt 字体族不同的 GDI 字体族。 |
| `pt` | 明确指定磅值，范围 `1` 到 `512`。不写时沿用 `BorderColor` 中已有的标签大小参照。 |
| `script` | 选择器记住的非负书写系统筛选 ID，`0` 表示“任意”。它不决定标签的语种、方向或渲染字符集。 |

例如，SandMan 保存的选择可能是：

```ini
BorderLabelFont=Arial,bold,style=Bold,face=Arial Bold,pt=12.50,script=1
```

对命名字形来说，字重和斜体由字形的原生元数据决定；下划线和删除线仍是独立的效果。如果保存的字形不可用或无法使用，SandMan 会给出诊断信息，并回退到 Segoe UI Bold。

## 字体名称与兼容性

一般的空格、Unicode 字符和安全标点可以直接保留。在带键名称的字段中，百分号、逗号、控制字符和首尾空白要写成 UTF-8 百分号转义。字体族本身需要转义时，请把第一个字段留空，改用 `family` 键，例如：

```ini
BorderLabelFont=,bold,family=Example%2C Font
```

`family` 键的优先级高于第一个字段。旧的字体族写法和只写格式的写法仍然有效；无法识别的旧式样式标记会被忽略，字重则取最后一个标记。已识别的带键字段如果重复或格式有误，视为无效。

标签的摆放位置参见 [边框标签位置](BorderLabelPosition.md)。
