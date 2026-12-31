# 自定义颜色

在 SandMan 中切换沙盒类型预设配置时保留当前的边框颜色。该按沙盒生效的标志默认关闭。[^1]

## 语法

```ini
CustomColor=(y|n)
```

请直接在 `Sandboxie.ini` 的对应沙盒配置节中设置此项；SandMan 不会从全局设置或模板继承该值。

## 用法

```ini
[DefaultBox]
CustomColor=y
```

`CustomColor` 本身并不定义颜色，实际颜色仍保存在 [`BorderColor`](BorderColor.md) 中。`CustomColor=y` 仅指示 SandMan 在切换 **沙盒类型预设配置** 时保留该颜色；未启用此标志时，更改预设可能会套用新预设对应的颜色。即使不启用此标志也仍可使用自定义 `BorderColor`，该标志只影响切换预设时是否保留颜色。

此设置不会开启边框、不包含 RGB 数值，也不控制边框宽度或透明度。同时它不会保留旧的安全性/隔离预设：即使颜色得以保留，切换 **沙盒类型预设配置** 仍会更改对应的预设选项。

界面中没有名为 `CustomColor` 的复选框，其状态由 **沙盒选项 > 常规选项 > 沙盒边框** 下的颜色控件自动管理。选择或调整自定义颜色并在应用后，会记录 `CustomColor=y`；重置为预设颜色并在应用后，则会移除该标志。未直接设置该值时，读取端默认按禁用处理。

有关各项显示设置的交互关系与生效时机，请参阅[沙盒展示与操作](BoxPresentation.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L1465-L1482)
