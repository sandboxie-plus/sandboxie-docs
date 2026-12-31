# 沙盒显示顺序

Sandboxie Control Classic 及旧版 `Start.exe` 选择器使用此按用户存储的布局来对沙盒排序和分组。SandMan 仅将其作为[沙盒分组](BoxGrouping.md)的回退选项。[^1]

## 语法

```ini
BoxDisplayOrder=<box or group>[,<box or group>...]
```

分组采用 `Name(Box1,Box2)` 格式，且分组中可以嵌套其他分组。Classic 会优先读取当前用户布局，若不存在则回退至 `UserSettings_Default`，并将列表中遗漏的已启用沙盒追加到末尾。[^2]

## 用法

```ini
[UserSettings_Default]
BoxDisplayOrder=Browsers(BrowserBox,TestBox),DefaultBox
```

此默认布局会将两个沙盒放入 **Browsers** 分组，并将 `DefaultBox` 保留在顶层。若当前用户已有布局，则用户布局优先。

当不存在 `BoxGrouping` 映射时，SandMan 会先尝试读取自身的 `UIConfig/BoxDisplayOrder` 偏好设置，再回退到该用户设置。保存新版 SandMan 布局时只会写入 `BoxGrouping`，不会同步写回 Classic 布局。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L3281-L3289)
[^2]: [Classic 布局选择](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/apps/common/BoxOrder.c#L388-L424)
