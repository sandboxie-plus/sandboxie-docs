# Enable Mini Dump

<div id="enableminidump"></div>

`EnableMiniDump` installs a crash handler in matching sandboxed processes. It is off by default and available since 1.0.5 / 5.55.5.

## Syntax

```ini
EnableMiniDump=y|n
EnableMiniDump=<program>,(y|n)
```

Use `y` for all eligible programs in the box or name just the program being diagnosed. [MiniDumpFlags](MiniDumpFlags.md) selects how much information is saved.

## Usage

```ini
[DefaultBox]
EnableMiniDump=program.exe,y
```

Restart `program.exe` to install the handler. For matching sandboxed processes, Sandboxie installs a process-local unhandled-exception dump handler that uses Windows DbgHelp `MiniDumpWriteDump` support. A dump is produced only for crashes that reach this top-level unhandled-exception path. The setting does not guarantee a dump for every crash or termination method, and it does not automatically cover unboxed SandMan, SbieSvc, SbieDrv, or every Sandboxie component.

Dump files are written inside the sandbox as:

```text
<sandbox root>\<image-name>.<runtime counter>.dmp
```

The crashing sandboxed process writes the file with its current permissions.

Review dumps for sensitive process data before sharing them.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
