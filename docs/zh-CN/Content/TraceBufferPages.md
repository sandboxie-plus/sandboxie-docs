# 跟踪缓冲区页数

<div id="tracebufferpages"></div>

`TraceBufferPages` 控制共享会话监控缓冲区的大小。请全局设置它，而不是在单个沙盒中设置。它引入于 0.7.0 / 5.48.0。

<div id="syntax"></div>

## 语法

```ini
TraceBufferPages=<page count>
```

默认值为 `256`。请使用十进制正整数。驱动将该计数乘以 `PAGE_SIZE`，再乘以 `sizeof(WCHAR)`，得到分配请求。不要假设每个单位恰好代表 4 KiB 的存储空间。

<div id="usage"></div>

## 用法

```ini
[GlobalSettings]
TraceBufferPages=2560
```

这会请求十倍于默认值的大小。更大的缓冲区使用更多内存，但可以减少溢出和丢弃的记录。如果分配失败，驱动可能报告 SBIE1201，并改用备用缓冲区大小重新尝试分配。

在监控处于活动状态时更改此设置不会调整当前缓冲区的大小。更改后请停止并重新启用跟踪日志记录或资源访问监控。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
