# 使用 Vivaldi 兼容绕过方案

`UseVivaldiWorkaround` 曾用于控制在 1.0.19 / 5.55.19 中针对 Vivaldi 浏览器 Hook 问题的临时修复，该修复当时默认启用。[^1]

## 语法

```ini
UseVivaldiWorkaround=n
```

历史发布说明记录了使用 `n` 禁用该临时方案，它并非通用的浏览器检测开关。

> [!NOTE]
> 这是历史语法，当前版本不再读取该设置。

## 版本历史

- **1.4.2 / 5.59.2 移除**：底层 [Vivaldi 问题](https://github.com/sandboxie-plus/Sandboxie/issues/1783)修复后已移除，无需替代开关。[^2]

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2938-L2939)
[^2]: [Vivaldi 修复记录](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2486)
