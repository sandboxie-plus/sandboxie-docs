# Wait For Debugger Cmd Line

<div id="waitfordebuggercmdline"></div>

`WaitForDebuggerCmdLine` pauses sandboxed processes whose command line contains specified text.

## Syntax

```ini
WaitForDebuggerCmdLine=<substring>
```

Each entry is a case-insensitive literal substring, not a wildcard or regular expression. Repeat the setting for alternatives. The reader skips entries too long for its 64-character buffer. No text is selected by default.

## Usage

```ini
[DefaultBox]
WaitForDebuggerCmdLine=some argument
```

The next matching process waits indefinitely during startup, even if its name is not listed in [WaitForDebugger](WaitForDebugger.md). The text can match anywhere in the command line, not just a complete argument.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
