# 使用创建令牌构造器

<div id="usecreatetoken"></div>

即使禁用了共享 Sandboxie 组，`UseCreateToken` 仍会选用现代令牌构造器。该选项自 1.14.1 / 5.69.1 起引入。

## 语法

```ini
UseCreateToken=(y|n)
```

这是 Sandboxie 准备进程令牌时按整个沙盒生效的选择项。

## 用法

```ini
[DefaultBox]
SandboxieAllGroup=n
UseCreateToken=y
```

Sandboxie 会构造新的受限令牌，但不添加共享组。`UseCreateToken` 的默认回退值为 `n`，但 [SandboxieAllGroup](SandboxieAllGroup.md) 默认值为 `y` 且会独立选用该构造器。即使两项设置均关闭，当旧版过滤器不可用时，驱动仍会重建令牌。

在 SandMan 中，这种组合以令牌创建控件的半选状态表示。全选状态会启用共享组并清除单独的 `UseCreateToken` 覆盖；取消勾选两者则在可用时请求走旧版路径。

[UnrestrictedToken](UnrestrictedToken.md) 会在该决策之前优先选择令牌复制。[NoSecurityIsolation](NoSecurityIsolation.md) 通常会完全跳过主令牌替换。

请参阅[高级令牌设置](AdvancedTokenSettings.md)。
