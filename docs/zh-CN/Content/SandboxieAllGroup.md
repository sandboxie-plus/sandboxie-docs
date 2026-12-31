# Sandboxie 公共组

<div id="sandboxieallgroup"></div>

当 Sandboxie 构造常规受限令牌时，`SandboxieAllGroup` 会将共享的 `Sandboxie\All Sandboxes` SID 作为已启用组添加到令牌中。该选项自 1.14.1 / 5.69.1 起引入。

## 语法

```ini
SandboxieAllGroup=(y|n)
```

该开关作用于整个沙盒，不支持按单个程序映像配置。

## 用法

```ini
[DefaultBox]
SandboxieAllGroup=n
UseCreateToken=y
```

此示例保留现代令牌构造路径，但不添加该共享组。针对该组的 Windows 访问规则将不再通过此组成员身份生效。此组并非由 [SandboxieLogon](SandboxieLogon.md) 选择的按沙盒独立的令牌用户。

默认值 `y` 也会独立于 [UseCreateToken](UseCreateToken.md) 选择现代令牌构造路径。[ReplicateToken](ReplicateToken.md) 分支会跳过常规组添加步骤。更改后请重启沙盒内进程。

## 版本历史

- **1.17.0 / 5.72.0 变更：** 该共享组改为默认启用。

请参阅[高级令牌设置](AdvancedTokenSettings.md)。
