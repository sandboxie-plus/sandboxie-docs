# API Skip Trace

<div id="apiskiptrace"></div>

`ApiSkipTrace` excludes function-name prefixes from extra export hooks requested with [ApiTraceDll](ApiTraceDll.md).

## Syntax

```ini
ApiSkipTrace=<function prefix>
```

Matching is case-sensitive. Repeat the setting for multiple prefixes. There are no exclusions from this list by default. Entries too long for the 64-character list buffer are skipped.

## Usage

```ini
[DefaultBox]
ApiTrace=program.exe,y
ApiTraceDll=ntdll.dll
ApiSkipTrace=Nt
```

This skips additional hooks for names starting with `Nt` in the selected module. It does not suppress ordinary Sandboxie hooks. Restart the affected program after changes.

See also: [Sandboxie Trace](SandboxieTrace.md).
