# Monitor Stack Trace

<div id="monitorstacktrace"></div>

`MonitorStackTrace` adds stack addresses to records passing through the shared monitor path. This global option was introduced in 1.9.6 / 5.64.6.

## Syntax

```ini
MonitorStackTrace=y|n
```

The default is `n`. The driver reads this option when it creates a session monitor buffer.

## Usage

```ini
[GlobalSettings]
MonitorStackTrace=y
```

Not every diagnostic source is guaranteed to include a stack, and stacks may be incomplete or contain frames that cannot be symbolized. SandMan resolves symbols asynchronously and may use or install DbgHelp and symbol support. Stack capture and symbol resolution add diagnostic cost, and symbol downloads can involve network access.

SandMan exposes this setting through **Show Stack Trace** in the Trace Log. Changing it does not rebuild an active monitor buffer. For reliable activation or deactivation:

1. Change **Show Stack Trace**.
2. Stop Trace Logging.
3. Start Trace Logging again.

A service or driver restart is not normally required.

See also: [Sandboxie Trace](SandboxieTrace.md).
