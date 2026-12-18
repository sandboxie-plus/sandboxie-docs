# Wait For Debugger

<div id="waitfordebugger"></div>

`WaitForDebugger` pauses selected sandboxed executables at startup until a debugger attaches.

## Syntax

```ini
WaitForDebugger=<image name>
```

Enter one executable name per line. Matching is exact and case-insensitive, without wildcards. No images are selected by default. The list reader skips entries too long for its 64-character buffer.

## Usage

```ini
[DefaultBox]
WaitForDebugger=program.exe
```

The next sandboxed `program.exe` waits during DLL initialization. There is no timeout. [WaitForDebuggerSilent](WaitForDebuggerSilent.md) determines whether attachment also triggers a breakpoint.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
