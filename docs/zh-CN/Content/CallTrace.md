# 系统调用跟踪

<div id="calltrace"></div>

`CallTrace` 在驱动中记录被拦截的系统调用，不同于 [ApiTrace](ApiTrace.md) 生成的 DLL API 记录。它引入于 0.5.4c / 5.46.2。

<div id="syntax"></div>

## 语法

```ini
CallTrace=A|D|AD|*
```

默认不启用任何过滤器。`A` 用于记录所有进入跟踪处理路径的调用，包括失败的调用。`D` 选择 `STATUS_SUCCESS` 以外的返回结果，而不仅仅是访问拒绝。驱动以不区分大小写的方式扫描第一个值。`AD` 和 `*` 同时选择两者。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
CallTrace=*
```

这是 SandMan 的 **系统调用追踪（产生大量输出）** 复选框写入的值。如需手动选择状态过滤器，可使用以下替代值之一：

```ini
CallTrace=A
CallTrace=D
CallTrace=AD
```

单独使用 `D` 可聚焦于 `STATUS_SUCCESS` 以外的结果。请重启受影响的进程，并在复现操作之前启用跟踪日志。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
