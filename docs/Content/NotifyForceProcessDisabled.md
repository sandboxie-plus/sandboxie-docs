# Notify Force Process Disabled

<div id="notifyforceprocessdisabled"></div>

`NotifyForceProcessDisabled` reports [SBIE1301](SBIE1301.md) when a matching force rule is skipped during a temporary pause. Introduced in 1.3.2 / 5.58.2.

## Syntax

```ini
NotifyForceProcessDisabled=y|n
```

The default is `n`. This global option applies at process start, not when you click **Pause Forcing Programs**. An ordinary alert-list match can still issue SBIE1301 independently. See [Program Forcing Controls](ProgramForcingControls.md).

## Usage

```ini
[GlobalSettings]
NotifyForceProcessDisabled=y
```

A skipped force match can now generate a message. Forcing is not paused by this setting.

See also: [Notification Settings](NotificationSettings.md).
