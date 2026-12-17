# Crash and Debugger Diagnostics

Sandboxie's crash-dump and debugger-wait options are separate from [Trace Log monitoring](SandboxieTrace.md). Minidump settings create files after qualifying unhandled crashes, while debugger-wait settings pause matching processes early during Sandboxie DLL initialization so that a debugger can attach.

## Minidump crash diagnostics

### EnableMiniDump

[EnableMiniDump](EnableMiniDump.md) installs a crash handler in matching sandboxed processes.

### MiniDumpFlags

[MiniDumpFlags](MiniDumpFlags.md) selects the contents of crash dumps for a box.

## Waiting for a debugger

### WaitForDebugger

[WaitForDebugger](WaitForDebugger.md) pauses selected sandboxed executables at startup until a debugger attaches.

### WaitForDebuggerAll

[WaitForDebuggerAll](WaitForDebuggerAll.md) pauses every process that reaches the debugger check in the box.

### WaitForDebuggerCmdLine

[WaitForDebuggerCmdLine](WaitForDebuggerCmdLine.md) selects processes by literal substring. Any one of the three selectors can trigger a wait. There is no timeout; attach a debugger to release the waiting process.

### WaitForDebuggerSilent

[WaitForDebuggerSilent](WaitForDebuggerSilent.md) controls what happens after a debugger attaches to a waiting sandboxed process.

## SandMan configuration

SandMan's **Sandbox Options > Advanced Options > Debug > Debug Options** generic settings editor exposes at least `EnableMiniDump` and `WaitForDebugger`. It does not provide dedicated checkboxes for `MiniDumpFlags`, `WaitForDebuggerAll`, `WaitForDebuggerCmdLine`, or `WaitForDebuggerSilent`.

No equivalent dedicated Sandboxie Control Classic settings panel was identified for these options. The compatible manual INI settings are consumed by the shared runtime.

## Applying changes

These options are evaluated during process initialization. Restart matching sandboxed processes after changing them; recreating the affected sandbox process tree is the most reliable approach. A SandMan, service, or driver restart is not normally required.

## Related pages

* [How To Use WinDbg](HowToUseWinDbg.md)
* [Sandboxie Trace](SandboxieTrace.md)
* [Sandboxie Ini](SandboxieIni.md)
