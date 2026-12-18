# Wait For Debugger Silent

<div id="waitfordebuggersilent"></div>

`WaitForDebuggerSilent` controls what happens after a debugger attaches to a waiting sandboxed process.

## Syntax

```ini
WaitForDebuggerSilent=y|n
```

The default `y` continues without a deliberate breakpoint. `n` requests a breakpoint. Neither value selects processes or suppresses the initial wait.

## Usage

```ini
[DefaultBox]
WaitForDebugger=program.exe
WaitForDebuggerSilent=n
```

When a debugger attaches to `program.exe`, Sandboxie raises a breakpoint. Continue execution from the debugger. SandMan has no **Resume** action.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
