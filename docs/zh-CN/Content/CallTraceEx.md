# 系统调用跟踪扩展

<div id="calltraceex"></div>

`CallTraceEx` 请求进程插桩回调以进行高级系统调用诊断，与驱动侧的 [CallTrace](CallTrace.md) 相互独立。

<div id="syntax"></div>

## 语法

```ini
CallTraceEx=<nonempty value>
```

缺失此设置时，该选项处于关闭状态。DLL 检查第一个值在四字符缓冲区中是否为非空文本，而不是将其视为布尔值或访问过滤器。即使写 `n` 也会启用它。要关闭它，请删除该条目，并检查是否存在继承的值。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
CallTraceEx=*
```

启动时，DLL 会尝试安装回调。该实现不支持内部版本号低于 10041 的 Windows 系统、原生 x86 环境及 ARM64EC。32 位路径需要 WoW64。安装失败可能为 `ProcessInstrumentationCallback` 产生 SBIE2205。SandMan 中没有专门的复选框。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
