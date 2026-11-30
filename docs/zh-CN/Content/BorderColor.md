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

当前控件位于：

**沙盒选项 > 常规选项 > 沙盒边框（Box Border）**

这一页提供边框模式、颜色、宽度、不透明度、标签位置、仅显示标签选项与标签大小控件。对位于窗口外侧的模式，**最大化或贴靠时显示在窗口内侧** 启用 _BorderInsideMaximized_。它的工具提示说明：会被显示器边缘裁掉的外侧边框，改而在最大化或贴靠的窗口内侧绘制。

Sandboxie Plus 1.19.1 把这些控件从 **沙盒选项** 移到了独立的 **沙盒边框** 页。沙盒图标与自定义颜色控件仍在 **沙盒选项** 的 **外观** 分组下。

相关 [沙盒管理器](SandboxieControl.md) 设置：[沙盒设置 > 外观](AppearanceSettings.md)
