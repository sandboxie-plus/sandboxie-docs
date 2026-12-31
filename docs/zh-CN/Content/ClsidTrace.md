# CLSID 跟踪

<div id="clsidtrace"></div>

`ClsidTrace` 为沙盒化进程增加详细的 COM 操作记录。它引入于 0.5.3a / 5.45.2。

<div id="syntax"></div>

## 语法

```ini
ClsidTrace=<nonempty value>
```

缺失此设置时，该选项处于关闭状态。DLL 检查第一个值在四字符缓冲区中是否为非空文本，而不是将其视为布尔值或访问过滤器。即使写 `n` 也会启用它。要关闭它，请删除该条目，并检查是否存在继承的值。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
ClsidTrace=*
```

SandMan 的 **COM 类跟踪** 复选框会写入此值。它不会改变 COM 类的访问许可。请重启受影响的进程，并在复现操作之前启用跟踪日志。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
