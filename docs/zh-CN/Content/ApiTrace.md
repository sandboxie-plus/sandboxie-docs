# API 跟踪

<div id="apitrace"></div>

`ApiTrace` 记录所选沙盒化进程经过 Sandboxie 常规 DLL 挂钩的调用。它引入于 1.13.0 / 5.68.0。

<div id="syntax"></div>

## 语法

```ini
ApiTrace=y|n
ApiTrace=<program>,(y|n)
```

默认值为 `n`。单独使用 `y` 适用于所有符合条件的程序，也可以用映像名称加以限定。覆盖范围取决于已安装的挂钩，而不是应用程序使用的每一个 Windows API。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
ApiTrace=program.exe,y
```

跟踪日志会显示 `program.exe` 的 API 调用记录。此功能可能干扰程序的正常运行，并产生大量跟踪输出。仅应在排查问题时启用，并在更改后重启受影响的进程。有关额外导出函数，请参阅 [ApiTraceDll](ApiTraceDll.md)；有关挂钩安装诊断，请参阅 [Hook 跟踪](HookTrace.md)。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
