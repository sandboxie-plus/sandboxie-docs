# IPC Trace

<div id="ipctrace"></div>

`IpcTrace` adds driver tracing for IPC objects and process-to-process access in a sandbox.

## Syntax

```ini
IpcTrace=A|D|AD|*
```

The driver scans the first effective value for `A` (allowed or successful) and `D` (denied or failed), ignoring case. Combine letters as `AD` or use `*` for both. `I` has no separate effect here. Without a filter, ordinary monitoring can still show some activity.

The DLL also uses a short, nonempty `IpcTrace` value to enable RPC diagnostics independently of the driver filter. Remove the entry rather than using `n` to disable those diagnostics.

## Usage

```ini
[DefaultBox]
IpcTrace=AD
```

This requests records for both successful and failed operations. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
