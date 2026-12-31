# API 跟踪 DLL

<div id="apitracedll"></div>

启用 [ApiTrace](ApiTrace.md) 时，`ApiTraceDll` 为所选模块中的指定导出函数添加仅用于跟踪的挂钩。

<div id="syntax"></div>

## 语法

```ini
ApiTraceDll=<module name>
```

默认不选择任何额外模块。可重复此设置以添加更多 DLL。匹配时使用模块的文件名而非完整路径，且不区分大小写。无法容纳于 64 字符列表缓冲区中的过长值将被跳过。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
ApiTrace=program.exe,y
ApiTraceDll=kernel32.dll
ApiTraceDll=user32.dll
```

重启后，Sandboxie 会尝试为 `program.exe` 跟踪这些模块中的额外导出函数。并非每个导出函数都能被跟踪。[ApiSkipTrace](ApiSkipTrace.md) 可按前缀排除名称。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
