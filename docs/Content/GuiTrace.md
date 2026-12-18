# Gui Trace

<div id="guitrace"></div>

`GuiTrace` is a legacy GUI resource filter for the Windows XP Win32k hook path.

## Syntax

```ini
GuiTrace=A|D|AD|*
```

The historical filter selects successful (`A`) or failed (`D`) operations, or both (`AD` or `*`). No filter is selected by default.

> [!NOTE]
> Current supported Windows versions do not use that XP hook path. The SandMan checkbox can still write `GuiTrace=*`, but other GUI and window-class events in the monitor do not establish that this legacy trace is active.

See also: [Sandboxie Trace](SandboxieTrace.md).
