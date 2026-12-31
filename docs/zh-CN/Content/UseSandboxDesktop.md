# 使用沙盒桌面

<div id="usesandboxdesktop"></div>

`UseSandboxDesktop` 是 SandMan 中用于保存隔离桌面偏好的存储选项。仅在配置中存在此项并不意味着沙盒实际运行在独立桌面上。

## 语法

```ini
UseSandboxDesktop=(y|n)
```

> [!NOTE]
> 这是存储格式说明，并非可用配置示例。在未启用 `INSIDER_BUILD` 的构建中，SandMan 会隐藏该控件并省略其读写路径。当前上游源码中未发现对应的运行时桌面实现。

在启用 `INSIDER_BUILD` 的构建中，SandMan 会读取此按沙盒生效的布尔值（默认回退为 `n`）；勾选该选项会写入 `y`，取消勾选则会移除显式值。驱动的证书标志说明中虽提及该名称，但并未实现桌面创建功能。请勿依赖此项提供桌面隔离。

请参阅[沙盒桌面与窗口站](SandboxDesktop.md)。
