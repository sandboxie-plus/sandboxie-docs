# Wait For Debugger All

<div id="waitfordebuggerall"></div>

`WaitForDebuggerAll` pauses every process that reaches the debugger check in the box.

## Syntax

```ini
WaitForDebuggerAll=y|n
```

The default is `n`. Enabling this switch removes the need to match [WaitForDebugger](WaitForDebugger.md) or [WaitForDebuggerCmdLine](WaitForDebuggerCmdLine.md).

## Usage

```ini
[DefaultBox]
WaitForDebuggerAll=y
```

Each affected process waits indefinitely for attachment, including helpers. This can prevent applications from starting normally. Prefer an image or command-line selector for a single target.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
