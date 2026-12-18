# Use Change Speed

<div id="usechangespeed"></div>

`UseChangeSpeed` enables timing hooks in sandboxed processes. Introduced in 1.14.0 / 5.69.0, it changes selected API results and requests, not CPU speed or the Windows clock.

## Syntax

```ini
UseChangeSpeed=y|n
```

The fallback is `n`. A box can also inherit the setting from applicable templates or `[GlobalSettings]`. The six factors default to `1`, so enabling hooks alone does not request a speed change.

## Usage

```ini
[DefaultBox]
UseChangeSpeed=y
AddSleepSpeed=2
```

After restarting the application, a 1000 ms delay intercepted by `SleepEx` becomes a 500 ms request. This does not change clock or timer factors.

`UseChangeSpeed` is read by the relevant initializer. Reloading configuration does not replay completed initializers or retroactively install or remove timing hooks. Restart affected sandboxed applications to reliably change hook installation. A GUI initializer that has not yet run may read a newly effective value later; that is deferred initialization, not reinstallation caused by reload.

See also: [Process Speed Settings](ProcessSpeedSettings.md).
