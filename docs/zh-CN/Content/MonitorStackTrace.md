# 监控堆栈跟踪

<div id="monitorstacktrace"></div>

`MonitorStackTrace` 为通过共享监控路径的记录附加堆栈地址。这个全局选项引入于 1.9.6 / 5.64.6。

<div id="syntax"></div>

## 语法

```ini
MonitorStackTrace=y|n
```

默认值为 `n`。驱动在创建会话监控缓冲区时读取此选项。

<div id="usage"></div>

## 用法

```ini
[GlobalSettings]
MonitorStackTrace=y
```

并非每个诊断来源都保证包含堆栈，堆栈也可能不完整，或包含无法解析符号的帧。SandMan 异步解析符号，并可能使用或安装 DbgHelp 和符号支持。堆栈捕获和符号解析会增加诊断开销，符号下载还可能涉及网络访问。

SandMan 通过跟踪日志中的 **显示堆栈跟踪** 暴露此设置。更改它不会重建正在活动的监控缓冲区。为了可靠地启用或禁用：

1. 更改 **显示堆栈跟踪**。
2. 停止跟踪日志。
3. 再次启动跟踪日志。

通常不需要重启服务或驱动。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
