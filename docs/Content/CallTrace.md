# Call Trace

<div id="calltrace"></div>

`CallTrace` records intercepted system calls in the driver, unlike the DLL API records from [ApiTrace](ApiTrace.md). It was introduced in 0.5.4c / 5.46.2.

## Syntax

```ini
CallTrace=A|D|AD|*
```

No filter is active by default. `A` requests calls reaching the trace path, including failures. `D` selects returns other than `STATUS_SUCCESS`, not just access denials. The driver scans the first value case-insensitively. `AD` and `*` select both.

## Usage

```ini
[DefaultBox]
CallTrace=*
```

This is the value written by SandMan's **Syscall Trace** checkbox. To select the status filter manually, use one of these alternatives:

```ini
CallTrace=A
CallTrace=D
CallTrace=AD
```

Use `D` alone to focus on results other than `STATUS_SUCCESS`. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
