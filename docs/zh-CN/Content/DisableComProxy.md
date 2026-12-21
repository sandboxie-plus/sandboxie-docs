# 禁用 COM 代理

<div id="disablecomproxy"></div>

`DisableComProxy` 用于为沙盒化程序禁用 Sandboxie 的 COM 代理路径。该设置于 0.9.7 / 5.52.1 引入。

<div id="syntax"></div>

## 语法

```ini
DisableComProxy=(y|n)
```

沙盒级默认值为 `n`，即在适用时允许常规代理处理。开放 COM 模式本身也可以独立跳过该代理路径。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
DisableComProxy=y
```

启用后，Sandboxie 会对受影响的 COM 激活跳过代理路径，依赖该代理的应用程序可能会无法创建对象。OLE 初始化路径也会同时跳过 [`UseDragDropHack`](UseDragDropHack.md) 使用的拖放钩子。修改后请重启沙盒化程序，以重新初始化 COM 处理。

该选项不会添加 IPC 访问规则或授予 Windows 权限，也不是通用的 COM 允许/拒绝开关。

另请参阅[RPC 兼容性](RpcCompatibility.md)。
