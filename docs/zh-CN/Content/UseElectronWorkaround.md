# 使用 Electron 兼容绕过方案

`UseElectronWorkaround` 曾是面向 Electron 应用程序的兼容性开关。它并非[使用 Electron 检测](UseElectronDetection.md)的别名——后者根据文件布局识别应用程序。[^1]

## 语法

```ini
UseElectronWorkaround=(y|n)
```

> [!NOTE]
> 这是历史语法，当前版本不再读取该设置。

## 版本历史

- **1.3.4 / 5.58.4 变更**：该兼容方案改为默认关闭。[^2]
- **1.17.4 / 5.72.4 移除**：请勿将此开关复制到新配置中。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L461)
[^2]: [默认值变更](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2558-L2559)
