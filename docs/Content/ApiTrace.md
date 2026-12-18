# API Trace

<div id="apitrace"></div>

`ApiTrace` records calls through Sandboxie's common DLL hooks for selected sandboxed processes. It was introduced in 1.13.0 / 5.68.0.

## Syntax

```ini
ApiTrace=y|n
ApiTrace=<program>,(y|n)
```

The default is `n`. Use `y` alone for all eligible programs or qualify it with an image name. Coverage depends on the installed hooks, not every Windows API the application uses.

## Usage

```ini
[DefaultBox]
ApiTrace=program.exe,y
```

Trace Logging shows API-call records for `program.exe`. This can be intrusive and produce substantial output. Enable it only for troubleshooting and restart affected processes after changes. See [ApiTraceDll](ApiTraceDll.md) for additional exports and [HookTrace](HookTrace.md) for hook installation diagnostics.

See also: [Sandboxie Trace](SandboxieTrace.md).
