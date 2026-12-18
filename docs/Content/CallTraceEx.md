# Call Trace Ex

<div id="calltraceex"></div>

`CallTraceEx` requests process instrumentation callbacks for advanced syscall diagnostics, separately from driver [CallTrace](CallTrace.md).

## Syntax

```ini
CallTraceEx=<nonempty value>
```

The option is off when absent. The DLL tests the first value for nonempty text in a four-character buffer, not for a Boolean or an access filter. Even `n` enables it. Remove the entry to turn it off and check for inherited values.

## Usage

```ini
[DefaultBox]
CallTraceEx=*
```

On startup the DLL attempts to install a callback. The implementation rejects Windows builds before 10041, native x86 and ARM64EC. The 32-bit path requires WoW64. Installation failure can produce SBIE2205 for `ProcessInstrumentationCallback`. There is no dedicated SandMan checkbox.

See also: [Sandboxie Trace](SandboxieTrace.md).
