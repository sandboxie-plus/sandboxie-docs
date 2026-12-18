# File Trace

<div id="filetrace"></div>

`FileTrace` traces file, directory, volume and device access. The same name also enables selected file API diagnostics inside sandboxed processes.

## Syntax

```ini
FileTrace=<filter>
FileTrace=y|n
FileTrace=<program>,(y|n)
```

The driver accepts `A`, `D`, `I` and `*`. Letters can be combined and are case-insensitive. No detailed filter is set by default.

The separate DLL Boolean defaults to `n`. Set `FileTrace=y` or `FileTrace=program.exe,y` for API records. These readers are independent: the driver scans the entire first value, so letters in an image name can also select resource classes. [ApiTrace](ApiTrace.md) can produce file API records independently.

## Usage

```ini
[DefaultBox]
FileTrace=AD
```

This requests successful and failed file activity. To narrow or broaden the trace, use one of these alternatives in the same box:

```ini
FileTrace=A
FileTrace=D
FileTrace=I
FileTrace=*
```

Choose `A` for successes alone, `D` for failures alone, `I` for ignored devices or `*` for all three classes. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
