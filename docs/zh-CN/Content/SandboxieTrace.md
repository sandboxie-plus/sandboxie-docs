# Sandboxie 跟踪

Sandboxie 提供多种相互独立的跟踪机制，用于排查兼容性与隔离规则问题。这些机制的输出会汇集到按会话共享的监控缓冲区中，并可通过以下界面查看：

* Sandboxie Plus 中的[跟踪日志](../PlusContent/TraceLog.md)；
* Sandboxie Control（经典版）中的[资源访问监视器](ResourceAccessMonitor.md)。

打开任一查看器都会激活监控消费者，但不会自动启用下文介绍的所有细粒度跟踪选项。部分基础资源活动无需额外设置即可观察到，而 `ApiTrace`、`HookTrace`、`DebugTrace` 和 `ErrorTrace` 等选项则会增加专项或更高体量的诊断记录。

当没有活动的监控消费者时，系统不会维护共享监控缓冲区，其消息也不会保留供后续查看。但在查看器关闭期间，显式启用的跟踪选项仍可能在沙盒进程内安装挂钩或执行进程侧诊断工作。

监控机制与[日志消息事件](LogMessageEvents.md)相互独立，后者负责将选定的 Sandboxie 消息发送到 Windows 事件日志。崩溃转储与进程启动暂停相关内容请参阅[崩溃与调试器诊断](CrashAndDebuggerDiagnostics.md)。

## 资源访问跟踪 {#resource-access-tracing}

资源跟踪设置有助于识别文件、注册表、IPC 及相关操作，从而定位沙盒内应用失败的原因。在支持过滤的驱动资源设置中，可使用以下常用值：

| 值 | 含义 |
| ----- | ------- |
| `A` | 成功或被允许的操作 |
| `D` | 失败或被拒绝的操作 |
| `I` | 被忽略设备的操作（在支持的设置中有效） |
| `*` | 宽泛跟踪 |

支持 `AD` 等组合，使用该过滤器的设置也接受 `ad` 等小写组合。各字母并非在所有跟踪选项中都统一实现。

### FileTrace {#filetrace}

[FileTrace](FileTrace.md) 跟踪文件、目录、卷与设备访问。

### KeyTrace、PipeTrace 与 IpcTrace {#keytrace-pipetrace-and-ipctrace}

[KeyTrace](KeyTrace.md) 覆盖注册表，[PipeTrace](PipeTrace.md) 覆盖命名管道和邮槽，[IpcTrace](IpcTrace.md) 覆盖其他 IPC 对象与进程访问。只有 `IpcTrace` 同时会请求 RPC 诊断信息。

### GuiTrace {#guitrace}

[GuiTrace](GuiTrace.md) 是面向 Windows XP Win32k 挂钩路径的旧版 GUI 资源过滤器。

### ClsidTrace {#clsidtrace}

[ClsidTrace](ClsidTrace.md) 为沙盒进程增加详细的 COM 操作记录。

### NetFwTrace {#netfwtrace}

[NetFwTrace](NetFwTrace.md) 在沙盒程序中启用选定的 DLL 防火墙与 BindIP 诊断记录。

## 排查被拒绝的资源 {#troubleshooting-a-denied-resource}

单条被拒绝的跟踪记录本身并不代表该访问必须放行，许多拒绝操作都是预期且无害的。只有当某事件与程序故障存在合理因果关联时才应测试配置调整，并优先使用范围最窄的资源规则；开放宿主机资源可能会降低沙盒隔离强度。

可按资源类型查找对应的配置项：

| 跟踪资源 | 相关访问设置 |
| -------------- | ----------------------- |
| 文件、目录、卷与设备 | [开放文件路径](OpenFilePath.md)、[封闭文件路径](ClosedFilePath.md)、[只读文件路径](ReadFilePath.md) |
| 注册表项 | [开放注册表路径](OpenKeyPath.md)、[封禁注册表项路径](ClosedKeyPath.md)、[只读注册表路径](ReadKeyPath.md) |
| 命名管道与邮槽 | [开放管道路径](OpenPipePath.md) |
| IPC 与进程间对象 | [开放 IPC 路径](OpenIpcPath.md)、[封禁 IPC 路径](ClosedIpcPath.md) |
| GUI 与窗口访问 | [开放窗口类](OpenWinClass.md) |
| COM 类 | [开放 Clsid](OpenClsid.md)、[封闭 Clsid 路径](ClosedClsid.md) |

例如，如果在可复现故障发生的同时反复出现对 `\BaseNamedObjects\Xyzzy` 的 IPC 拒绝记录，且有明确理由测试放行该对象：

```ini
[DefaultBox]
OpenIpcPath=\BaseNamedObjects\Xyzzy
```

实用的排查步骤如下：

1. 在启用跟踪日志的状态下复现问题。
2. 定位故障附近出现的拒绝事件并识别其资源类型。
3. 判断该具体事件是否能合理解释当前故障。
4. 如确有可能，临时添加范围最窄的对应规则。
5. 按需重新加载或应用配置，重启受影响的程序并重新测试。
6. 对比行为变化；如果未能解决问题，请移除该临时规则。

切勿将宽泛的 `Open*` 通配符作为通用排障手段；跟踪类别本身不能机械地决定必须添加某条访问规则。

## API 调用跟踪 {#api-call-tracing}

### ApiTrace {#apitrace}

[ApiTrace](ApiTrace.md) 记录所选沙盒进程通过 Sandboxie 常用 DLL 挂钩发起的调用。

### ApiTraceDll {#apitracedll}

启用 [ApiTrace](ApiTrace.md) 时，[ApiTraceDll](ApiTraceDll.md) 为所选模块中的指定导出函数添加仅用于跟踪的挂钩。

### ApiSkipTrace {#apiskiptrace}

[ApiSkipTrace](ApiSkipTrace.md) 用于从 [ApiTraceDll](ApiTraceDll.md) 请求的额外导出挂钩中排除特定函数名前缀。

## 系统调用与内部跟踪 {#syscall-and-internal-tracing}

### CallTrace {#calltrace}

[CallTrace](CallTrace.md) 在驱动中记录被拦截的系统调用，不同于 [ApiTrace](ApiTrace.md) 生成的 DLL API 记录。

### CallTraceEx {#calltraceex}

[CallTraceEx](CallTraceEx.md) 请求进程插桩回调以进行高级系统调用诊断，与驱动侧的 [CallTrace](CallTrace.md) 相互独立。

### SbieTrace {#sbietrace}

[SbieTrace](SbieTrace.md) 记录 SbieDll 与其他 Sandboxie 组件之间选定的交互过程。

### DebugTrace {#debugtrace}

[DebugTrace](DebugTrace.md) 在沙盒监控中捕获应用程序的调试输出字符串。

### ErrorTrace {#errortrace}

[ErrorTrace](ErrorTrace.md) 记录沙盒进程中非零的 Win32 最后错误码赋值。

## DNS 跟踪 {#dns-tracing}

[DnsTrace](DnsTrace.md) 记录被拦截的 Winsock 解析请求，但不会抓包，也不会启用 DNS 过滤。

## 堆栈跟踪 {#stack-traces}

[MonitorStackTrace](MonitorStackTrace.md) 在可用时附加堆栈地址。修改 **显示堆栈跟踪** 后，请停止并重新启动监控。

## 监控缓冲区大小 {#monitor-buffer-size}

[TraceBufferPages](TraceBufferPages.md) 以更多内存换取更大容量，在新建监控缓冲区时生效。

## 相关监控控制 {#related-monitor-controls}

[DisableResourceMonitor](DisableResourceMonitor.md) 会抑制某个沙盒的大多数常规监控提交，但显式配置的驱动跟踪记录仍可能出现。

`MonitorAdminOnly` 将启用共享监控的权限限制为管理员，且在监控控制检查中实质上全局生效。请参阅[仅管理员监控](MonitorAdminOnly.md)。

## SandMan 配置 {#sandman-configuration}

可通过 **视图 > 启用跟踪日志** 打开实时查看器。单个沙盒的跟踪开关位于 **沙盒选项 > 高级选项 > 跟踪**，当前包含：

* 禁用资源访问监控；
* 系统调用、文件、管道、注册表项、IPC、GUI、COM 类、网络防火墙与 DNS 跟踪；
* 钩子、API、调试输出与错误跟踪。

未设独立界面控件的高级选项包括 `ApiTraceDll`、`ApiSkipTrace`、`CallTraceEx`、`SbieTrace` 与 `TraceBufferPages`。`MonitorStackTrace` 由跟踪日志中的 **显示堆栈跟踪** 控制，而非位于按沙盒划分的跟踪复选框组内。

## 应用更改 {#applying-changes}

许多跟踪设置由各个沙盒进程自行初始化或缓存，修改后需重启受影响的进程。影响共享监控缓冲区的选项（包括 `MonitorStackTrace` 和 `TraceBufferPages`）需要停止并重启监控，以便创建新的缓冲区。

即使未打开查看器，显式启用的跟踪设置也可能安装挂钩或执行进程侧工作。开启监控时的实际开销取决于启用的诊断项和事件量。

## 版本历史 {#version-history}

* `ApiTrace`、`ApiTraceDll` 与 `ApiSkipTrace` 属于 1.13.0 / 5.68.0 引入的高级 API 跟踪功能。
* `DnsTrace` 引入于 Sandboxie Plus 1.14.0 与 Sandboxie Classic 5.69.0。
* 设置目录记载 `CallTraceEx` 自 1.14.3 起可用。
* `HookTrace` 引入于 Sandboxie Plus 1.15.5 与 Sandboxie Classic 5.70.5。

## 相关页面 {#related-pages}

* [跟踪日志](../PlusContent/TraceLog.md)
* [资源访问监视器](ResourceAccessMonitor.md)
* [钩子跟踪](HookTrace.md)
* [崩溃与调试器诊断](CrashAndDebuggerDiagnostics.md)
* [Sandboxie Ini](SandboxieIni.md)
