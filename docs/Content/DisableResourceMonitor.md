# Disable Resource Monitor

<div id="disableresourcemonitor"></div>

`DisableResourceMonitor` suppresses many ordinary monitor submissions for a sandbox. It was introduced in 0.8.0 / 5.50.0.

## Syntax

```ini
DisableResourceMonitor=y|n
```

The default is `n`. This box-wide switch is not an image selector or a global restriction on opening the monitor.

## Usage

```ini
[DefaultBox]
DisableResourceMonitor=y
```

After restarting affected processes, ordinary file, registry, IPC and user-mode reports can disappear. Explicit driver traces can still produce records. To restrict monitor activation, see [MonitorAdminOnly](MonitorAdminOnly.md).

See also: [Sandboxie Trace](SandboxieTrace.md).
