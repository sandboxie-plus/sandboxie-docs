# 边框颜色

_BorderColor_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它控制 Sandboxie 是否在活动的前台窗口周围显示彩色边框（如果该窗口属于沙盒化应用程序）。

用法：

```
   .
   .
   .
   [DefaultBox]
   BorderColor=#00FFFF,ttl,6
   BorderColor=#00FFFF,off,6
   BorderColor=#00FFFF,on,6
```
其默认值为 _"#00FFFF,ttl,6"_。该数字表示所绘制边框的默认像素宽度，可以省略。

如果 _BorderColor_ 以 _",off,6"_ 结尾，Sandboxie 不绘制边框，而在旧版本中它是 _",n"_。

颜色以类似 HTML 的 RGB 颜色表示法指定：

*   井号前缀后跟一个恰好 6 位长的十六进制（基数为 16）数字。
*   前两位十六进制数字表示颜色的红色分量。
*   接下来的两位十六进制数字表示颜色的绿色分量。
*   最后两位十六进制数字表示颜色的蓝色分量。

当 [沙盒管理器](SandboxieControl.md) 未运行时，不会绘制边框。

<div id="sandman-interface"></div>

## SandMan 界面

在当前 SandMan 英文界面中，边框控件位于 **Sandbox Options > General Options > Box Border**。

> [!NOTE]
> 在旧版 SandMan 布局中，边框控件位于 **General Options > Box Options > Appearance**。如果没有 **Box Border** 选项卡，请在旧位置查找。选项卡位置变化不需要重命名现有的 INI 设置。

| 区域（英文界面） | 控件 |
| --- | --- |
| **Frame** | 边框模式、颜色、宽度、不透明度和 **Inside when maximized or snapped**。 |
| **Sandbox label** | 标签显示、内外侧位置、仅显示标签、大小、[字体](BorderLabelFont.md)、[所在边及位置、文字方向和自适应移动](BorderLabelPosition.md)。 |
| **Visibility** | **Taskbar** 和 **Screen capture**。 |

**Inside when maximized or snapped** 控制 `BorderInsideMaximized`；当边框或已启用的标签位于外侧时可用。字体和位置控件要求启用标签；任务栏和捕获选项要求启用边框模式，包括仅显示标签的模式。

这些控件只影响 SandMan 绘制的边框和标签叠加层，不会改变应用程序窗口的大小、位置或沙盒隔离。SandMan 必须保持运行才能显示叠加层。

相关 [沙盒管理器](SandboxieControl.md) 设置：[沙盒设置 > 外观](AppearanceSettings.md)
