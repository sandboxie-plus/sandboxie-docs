# API 跳过跟踪

<div id="apiskiptrace"></div>

`ApiSkipTrace` 用于从 [ApiTraceDll](ApiTraceDll.md) 请求的额外导出挂钩中排除特定函数名前缀。

<div id="syntax"></div>

## 语法

```ini
ApiSkipTrace=<function prefix>
```

匹配区分大小写。可重复此设置以指定多个前缀。默认情况下，此列表不排除任何内容。放不进 64 字符列表缓冲区的过长条目会被跳过。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
ApiTrace=program.exe,y
ApiTraceDll=ntdll.dll
ApiSkipTrace=Nt
```

这会跳过所选模块中以 `Nt` 开头的名称的额外挂钩。它不会抑制 Sandboxie 的常规挂钩。更改后请重启受影响的程序。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
