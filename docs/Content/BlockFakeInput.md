# Block Fake Input

`BlockFakeInput` was removed in the Sandboxie 4.x era. It controlled whether simulated keyboard input could reach a window outside the originating sandbox. There is no current Sandboxie Plus or Classic control for this setting.

## Syntax

> [!NOTE]
> This is historical syntax for interpreting older [Sandboxie.ini](SandboxieIni.md) files. It is not an active configuration option.

```ini
BlockFakeInput=(y|n)
```

The historical default allowed simulated input to windows in the same sandbox. Input directed outside it could be discarded and reported as [SBIE1304](SBIE1304.md). The old option does not describe how current versions handle input.

Historical [Sandboxie Control](SandboxieControl.md) setting: [Sandbox Settings > Restrictions > Hardware Access](RestrictionsSettings.md#hardware-access-removed).
