# 沙盒图标

在 SandMan 中为单个沙盒指定自定义图标。未设置 `BoxIcon` 时，SandMan 会根据显示界面自动选择图标。[^1]

## 语法

```ini
BoxIcon=<resource-path>,<index>
BoxIcon=<image-path>
```

请直接在 `Sandboxie.ini` 的对应沙盒配置节中设置此项；SandMan 不会从全局设置或模板继承该值。

## 用法

`BoxIcon` 可按 `path,index` 格式指定 Windows 图标资源：

```ini
[DefaultBox]
BoxIcon=C:\Windows\System32\shell32.dll,0
```

也可以手动配置绝对图像路径：

```ini
[DefaultBox]
BoxIcon=C:\Icons\box.png
```

直接指定图像文件时采用 Qt 图像加载机制，具体支持的格式取决于当前构建包含的图像插件支持。在相关图标显示偏好启用的前提下，`BoxIcon` 会用于 SandMan 的主沙盒列表/树形视图、“在沙盒中运行”沙盒选择器、沙盒选项预览以及系统托盘沙盒列表/菜单。

自定义图标、按颜色生成的图标、沙盒类型图标和状态叠加标记属于彼此独立的显示层。如果自定义图标无法加载，各显示界面的回退行为有所不同：托盘在回退到常规颜色/类型图标前，可能会尝试使用非内置 `DblClickAction` 目标的图标；主沙盒树形视图则不使用该回退。选择图标不会改变沙盒类型、安全预设或运行时隔离策略。

在 **沙盒选项 > 常规选项 > 沙盒边框** 中打开颜色按钮菜单并选择 **自定义图标**。该图标选择器会将选中的 Windows 资源保存为 `path,index`，并非专用的图像路径编辑器。颜色重置控件只会重置颜色，不会清除 `BoxIcon`。

> [!NOTE]
> 旧版 SandMan 布局将颜色控件放在 **常规选项 > 沙盒选项 > 外观** 中。关于专用选项卡的布局，请参阅[边框颜色](BorderColor.md#sandman-interface)。

有关各项显示设置的交互关系与生效时机，请参阅[沙盒展示与操作](BoxPresentation.md)。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L404-L413)
