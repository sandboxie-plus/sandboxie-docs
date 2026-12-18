# Trace Buffer Pages

<div id="tracebufferpages"></div>

`TraceBufferPages` controls the size of the shared session monitor buffer. Set it globally, not in an individual box. It was introduced in 0.7.0 / 5.48.0.

## Syntax

```ini
TraceBufferPages=<page count>
```

The default is `256`. Use a positive decimal count. The driver multiplies the count by `PAGE_SIZE` and then by `sizeof(WCHAR)` for the allocation request. Do not assume each unit represents exactly 4 KiB of storage.

## Usage

```ini
[GlobalSettings]
TraceBufferPages=2560
```

This requests ten times the default size. A larger buffer uses more memory but can reduce overflow and dropped records. If allocation fails the driver can report SBIE1201 and retry with its fallback size.

Changing the setting while monitoring is active does not resize the current buffer. Stop and restart Trace Logging or the Resource Access Monitor after changing it.

See also: [Sandboxie Trace](SandboxieTrace.md).
