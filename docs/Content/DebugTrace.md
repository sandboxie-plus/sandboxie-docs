# Debug Trace

<div id="debugtrace"></div>

`DebugTrace` captures application debug strings in the sandbox monitor. It was introduced in 0.5.0 / 5.45.0.

## Syntax

```ini
DebugTrace=y|n
```

The default is `n`. The DLL hooks both `OutputDebugStringA` and `OutputDebugStringW` and still forwards the original calls.

## Usage

```ini
[DefaultBox]
DebugTrace=y
```

Look for debug-output events, including the initialization message. Long strings may be truncated. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
