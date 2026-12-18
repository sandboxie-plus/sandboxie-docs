# Error Trace

<div id="errortrace"></div>

`ErrorTrace` records nonzero Win32 last-error assignments in sandboxed processes.

## Syntax

```ini
ErrorTrace=y|n
```

The default is `n`. Sandboxie hooks `RtlSetLastWin32Error`, not every error source or NTSTATUS return.

## Usage

```ini
[DefaultBox]
ErrorTrace=y
```

Look for `SetError:` records. A last-error assignment alone does not establish why an operation failed. Output can be very noisy. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
