# Start Run Alert Denied

<div id="startrunalertdenied"></div>

`StartRunAlertDenied` blocks otherwise unsandboxed starts matching the global program-alert lists. This is a global setting. It was introduced in 0.5.0 / 5.45.0.

## Syntax

```ini
StartRunAlertDenied=y|n
```

The default `n` allows ordinary alert matches to report [SBIE1301](SBIE1301.md) without blocking. `y` denies the start. [AlertStartRunAccessDenied](AlertStartRunAccessDenied.md) controls only the accompanying [SBIE1308](SBIE1308.md) message.

## Usage

```ini
[GlobalSettings]
AlertProcess=example.exe
StartRunAlertDenied=y
```

If the global alert check matches `example.exe`, the launch is denied. This applies to the whole [AlertProcess](AlertProcess.md) and [AlertFolder](AlertFolder.md) lists, not just this entry. A successful force selection or a paused force match is not an ordinary alert-list match. This is separate from a box's Start/Run restrictions.

See also: [Program Forcing Controls](ProgramForcingControls.md).
