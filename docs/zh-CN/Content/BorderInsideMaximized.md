# 最大化时在窗口内绘制边框

默认情况下，SandMan 会将最大化或贴靠（Snapped）窗口的外部边框与标签移至窗口内侧绘制。此项为按沙盒生效的设置，仅改变叠加绘制效果，不会改动应用程序窗口本身。[^1]

## 语法

```ini
BorderInsideMaximized=(y|n)
```

## 用法

如需禁用自动内侧绘制：

```ini
[DefaultBox]
BorderInsideMaximized=n
```

设置元数据将 _BorderInsideMaximized_ 标注为在 1.18.1 版本新增，而该功能在 1.18.2 / 5.73.2 的发布说明中进行了介绍。

SandMan 会分别检测最大化窗口与贴靠窗口。贴靠检测依赖于 `IsWindowArranged` 是否可用。关于外框模式请参阅[边框颜色](BorderColor.md)，关于标签位置请参阅[边框标签位置](BorderLabelPosition.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/QSbieAPI/Sandboxie/BoxBorder.cpp#L196-L209)
