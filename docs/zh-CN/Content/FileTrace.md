# 文件跟踪

<div id="filetrace"></div>

`FileTrace` 跟踪文件、目录、卷和设备访问。同一个名称还会启用沙盒化进程内选定的文件 API 诊断。

<div id="syntax"></div>

## 语法

```ini
FileTrace=<filter>
FileTrace=y|n
FileTrace=<program>,(y|n)
```

驱动接受 `A`、`D`、`I` 和 `*`。字母可以组合，且不区分大小写。默认不设置详细的过滤器。

DLL 独立读取的布尔设置默认为 `n`。设置 `FileTrace=y` 或 `FileTrace=program.exe,y` 可获得 API 记录。驱动与 DLL 对该设置的读取和解析相互独立：驱动扫描整个第一个值，因此映像名称中的字母也可能选择资源类别。[ApiTrace](ApiTrace.md) 可以独立产生文件 API 记录。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
FileTrace=AD
```

这会记录成功和失败的文件访问活动。如需缩小或扩大跟踪范围，可在同一沙盒中使用以下替代值之一：

```ini
FileTrace=A
FileTrace=D
FileTrace=I
FileTrace=*
```

选择 `A` 仅查看成功，选择 `D` 仅查看失败，选择 `I` 查看被忽略的设备，选择 `*` 查看全部三个类别。请重启受影响的进程，并在复现操作之前启用跟踪日志。

另请参阅：[Sandboxie 跟踪](SandboxieTrace.md)。
