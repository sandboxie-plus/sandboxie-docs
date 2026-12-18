# Mini Dump Flags

<div id="minidumpflags"></div>

`MiniDumpFlags` selects the contents of crash dumps for a box. Available since 1.0.5 / 5.55.5, it requires [EnableMiniDump](EnableMiniDump.md) and does not install the handler itself.

## Syntax

```ini
MiniDumpFlags=Extended
MiniDumpFlags=0x<hexadecimal mask>
```

The default includes handle, unloaded-module and process/thread data. Unrecognized ordinary text leaves this preset unchanged. `Extended` adds full memory and other details, including token information. The preset check compares only the first three letters, ignoring case. A `0x` prefix selects hexadecimal Windows `MINIDUMP_TYPE` flags instead. `0xAABBCCDD` illustrates the notation, not a recommended mask.

## Usage

```ini
[DefaultBox]
EnableMiniDump=program.exe,y
MiniDumpFlags=Extended
```

After restart, a qualifying crash of `program.exe` requests the extended preset.

> [!WARNING]
> Extended or full-memory-style dumps can be large and may contain sensitive memory, including application data, document contents, credentials, or other secrets resident in the process. Review dumps before sharing them and do not use `Extended` as a routine default without a troubleshooting need.

See also: [Crash and Debugger Diagnostics](CrashAndDebuggerDiagnostics.md).
