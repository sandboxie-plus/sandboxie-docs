# Sandboxie Trace

Sandboxie provides several independent tracing mechanisms for troubleshooting compatibility and isolation rules. Their output is collected in a shared per-session monitor buffer and can be viewed through:

* [Trace logging](../PlusContent/TraceLog.md) in Sandboxie Plus;
* [Resource Access Monitor](ResourceAccessMonitor.md) in Sandboxie Control Classic.

Opening either viewer activates the monitor consumer. It does not automatically enable every detailed trace option described below. Some baseline resource activity is available without additional settings, while options such as `ApiTrace`, `HookTrace`, `DebugTrace`, and `ErrorTrace` add specialized or higher-volume diagnostics.

When no monitor consumer is active, the shared monitor buffer is not maintained and its messages are not retained for later display. Explicitly enabled trace options can still install hooks or perform process-side diagnostic work while the viewer is closed.

The monitor is separate from [Log Message Events](LogMessageEvents.md), which sends selected Sandboxie messages to the Windows Event Log. Crash dumps and process startup pauses are covered under [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).

## Resource-access tracing

Resource trace settings help identify file, registry, IPC, and related operations that may explain why a sandboxed application fails. Driver resource filters use these practical values where the particular setting supports them:

| Value | Meaning |
| ----- | ------- |
| `A` | Successful or allowed operations |
| `D` | Failed or denied operations |
| `I` | Ignored-device operations, where supported |
| `*` | Broad tracing |

Combinations such as `AD` are supported, and lowercase combinations such as `ad` are accepted by settings that use this filter. The letters are not implemented uniformly by every trace option.

### FileTrace

[FileTrace](FileTrace.md) traces file, directory, volume and device access.

### KeyTrace, PipeTrace, and IpcTrace

[KeyTrace](KeyTrace.md) covers the registry, [PipeTrace](PipeTrace.md) covers named pipes and mailslots, and [IpcTrace](IpcTrace.md) covers other IPC objects and process access. Only `IpcTrace` also requests RPC diagnostics.

### GuiTrace

[GuiTrace](GuiTrace.md) is a legacy GUI resource filter for the Windows XP Win32k hook path.

### ClsidTrace

[ClsidTrace](ClsidTrace.md) adds detailed COM operation records for sandboxed processes.

### NetFwTrace

[NetFwTrace](NetFwTrace.md) enables selected DLL firewall and BindIP diagnostics in sandboxed programs.

## Troubleshooting a denied resource

A denied trace record does not by itself mean that access should be allowed. Many denied operations are expected and harmless. Test a configuration change only when the event plausibly correlates with the application failure, and prefer the narrowest resource-specific rule. Opening host resources can reduce sandbox isolation.

Use the resource type to identify the relevant configuration family:

| Trace resource | Related access settings |
| -------------- | ----------------------- |
| Files, directories, volumes, and devices | [Open File Path](OpenFilePath.md), [Closed File Path](ClosedFilePath.md), [Read File Path](ReadFilePath.md) |
| Registry keys | [Open Key Path](OpenKeyPath.md), [Closed Key Path](ClosedKeyPath.md), [Read Key Path](ReadKeyPath.md) |
| Named pipes and mailslots | [Open Pipe Path](OpenPipePath.md) |
| IPC and process-to-process objects | [Open Ipc Path](OpenIpcPath.md), [Closed Ipc Path](ClosedIpcPath.md) |
| GUI and window access | [Open Win Class](OpenWinClass.md) |
| COM classes | [Open Clsid](OpenClsid.md), [Closed Clsid Path](ClosedClsid.md) |

For example, if a denied IPC event for `\BaseNamedObjects\Xyzzy` repeatedly appears at the time of a reproducible failure and there is a clear reason to test access to that object:

```ini
[DefaultBox]
OpenIpcPath=\BaseNamedObjects\Xyzzy
```

A practical test is:

1. Reproduce the problem while Trace Logging is active.
2. Locate a denied event near the failure and identify its resource type.
3. Decide whether that specific event plausibly explains the failure.
4. If so, add the narrowest appropriate rule temporarily.
5. Reload or apply the configuration as needed, restart the affected application, and reproduce the test.
6. Compare the behavior and remove the rule if it does not solve the problem.

Do not use broad `Open*` wildcards as a generic troubleshooting method. A trace category does not mechanically determine that one particular access rule is required.

## API-call tracing

### ApiTrace

[ApiTrace](ApiTrace.md) records calls through Sandboxie's common DLL hooks for selected sandboxed processes.

### ApiTraceDll

[ApiTraceDll](ApiTraceDll.md) adds trace-only hooks for named exports in selected modules when [ApiTrace](ApiTrace.md) is enabled.

### ApiSkipTrace

[ApiSkipTrace](ApiSkipTrace.md) excludes function-name prefixes from extra export hooks requested with [ApiTraceDll](ApiTraceDll.md).

## Syscall and internal tracing

### CallTrace

[CallTrace](CallTrace.md) records intercepted system calls in the driver, unlike the DLL API records from [ApiTrace](ApiTrace.md).

### CallTraceEx

[CallTraceEx](CallTraceEx.md) requests process instrumentation callbacks for advanced syscall diagnostics, separately from driver [CallTrace](CallTrace.md).

### SbieTrace

[SbieTrace](SbieTrace.md) logs selected interactions between SbieDll and other Sandboxie components.

### DebugTrace

[DebugTrace](DebugTrace.md) captures application debug strings in the sandbox monitor.

### ErrorTrace

[ErrorTrace](ErrorTrace.md) records nonzero Win32 last-error assignments in sandboxed processes.

## DNS tracing

[DnsTrace](DnsTrace.md) records intercepted Winsock lookups. It does not capture packets or enable DNS filtering.

## Stack traces

[MonitorStackTrace](MonitorStackTrace.md) adds stack addresses where available. Stop and start monitoring after changing **Show Stack Trace**.

## Monitor buffer size

[TraceBufferPages](TraceBufferPages.md) trades memory for capacity. It applies when a new monitor buffer is created.

## Related monitor controls

[DisableResourceMonitor](DisableResourceMonitor.md) suppresses many ordinary monitor submissions for a sandbox. Explicit driver traces may still appear.

`MonitorAdminOnly` restricts activation of the shared monitor to administrators and is effectively global for the monitor-control check. See [Monitor Admin Only](MonitorAdminOnly.md).

## SandMan configuration

Open the live viewer through **View > Trace Logging**. Per-box trace controls are under **Sandbox Options > Advanced Options > Tracing** and currently include:

* Disable Resource Monitor;
* Syscall, File, Pipe, Registry Key, IPC, GUI, COM Class, Network Firewall, and DNS tracing;
* Hook, API, Debug Output, and Error tracing.

Advanced settings without dedicated controls include `ApiTraceDll`, `ApiSkipTrace`, `CallTraceEx`, `SbieTrace`, and `TraceBufferPages`. `MonitorStackTrace` is controlled by **Show Stack Trace** in the Trace Log rather than by the per-box tracing checkbox group.

## Applying changes

Many trace settings are initialized or cached by each sandboxed process. Restart affected processes after changing them. Options that affect the shared monitor buffer, including `MonitorStackTrace` and `TraceBufferPages`, require stopping and restarting monitoring so that a new buffer is created.

Explicitly enabled trace settings may install hooks or perform process-side work even while no viewer is open. Active monitoring overhead depends on the enabled diagnostics and event volume.

## Version history

* `ApiTrace`, `ApiTraceDll`, and `ApiSkipTrace` belong to the advanced API tracing feature introduced in 1.13.0 / 5.68.0.
* `DnsTrace` was introduced in Sandboxie Plus 1.14.0 and Sandboxie Classic 5.69.0.
* The settings catalog lists `CallTraceEx` from 1.14.3.
* `HookTrace` was introduced in Sandboxie Plus 1.15.5 and Sandboxie Classic 5.70.5.

## Related pages

* [Trace logging](../PlusContent/TraceLog.md)
* [Resource Access Monitor](ResourceAccessMonitor.md)
* [Hook Trace](HookTrace.md)
* [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md)
* [Sandboxie Ini](SandboxieIni.md)
