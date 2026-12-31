# DNS 跟踪

<div id="dnstrace"></div>

`DnsTrace` 记录沙盒化进程中被拦截的 Winsock 服务查询。它引入于 1.14.0 / 5.69.0。

<div id="syntax"></div>

## 语法

```ini
DnsTrace=<nonempty value>
```

缺失此设置时，该选项处于关闭状态。DLL 检查第一个值在四字符缓冲区中是否为非空文本，而不是将其视为布尔值或访问过滤器。即使写 `n` 也会启用它。要关闭它，请删除该条目，并检查是否存在继承的值。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
DnsTrace=y
```

跟踪日志可以显示查询名称、IPv4 和 IPv6 结果、错误、完成情况，以及受 `NetworkDnsFilter` 影响的响应。

它不会跟踪每一个 DNS API，不会捕获 DNS 数据包，也不涵盖使用自身解析器直接进行 DNS 解析的应用程序。查询的主机名和返回的地址可能出现在跟踪日志中，因此分享跟踪输出之前请先检查。`DnsTrace` 不会启用 `NetworkDnsFilter`。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
