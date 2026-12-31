# 网络防火墙跟踪

<div id="netfwtrace"></div>

`NetFwTrace` 在沙盒化程序中启用特定的 DLL 层防火墙及 BindIP 诊断功能。它引入于 0.9.0 / 5.51.0。

<div id="syntax"></div>

## 语法

```ini
NetFwTrace=<nonempty value>
```

缺失此设置时，该选项处于关闭状态。DLL 检查第一个值在四字符缓冲区中是否为非空文本，而不是将其视为布尔值或访问过滤器。即使写 `n` 也会启用它。要关闭它，请删除该条目，并检查是否存在继承的值。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
NetFwTrace=*
```

SandMan 的 **网络防火墙** 跟踪复选框会写入此值。DLL 可以记录带地址、端口和协议的网络规则决策，以及绑定套接字时关于地址选择的 `BindIP;` 消息。

> [!NOTE]
> 驱动会读取跟踪标志，但其 WFP 流量日志记录块处于禁用状态。这不是数据包捕获，也不是防火墙决策的完整日志。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
