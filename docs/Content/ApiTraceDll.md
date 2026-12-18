# API Trace DLL

<div id="apitracedll"></div>

`ApiTraceDll` adds trace-only hooks for named exports in selected modules when [ApiTrace](ApiTrace.md) is enabled.

## Syntax

```ini
ApiTraceDll=<module name>
```

No extra modules are selected by default. Repeat the setting for additional DLLs. Matching uses the module base name, ignoring case, not a full path. Long values that do not fit the 64-character list buffer are skipped.

## Usage

```ini
[DefaultBox]
ApiTrace=program.exe,y
ApiTraceDll=kernel32.dll
ApiTraceDll=user32.dll
```

On restart, Sandboxie attempts to trace additional exports in these modules for `program.exe`. Not every export can be traced. [ApiSkipTrace](ApiSkipTrace.md) excludes names by prefix.

See also: [Sandboxie Trace](SandboxieTrace.md).
