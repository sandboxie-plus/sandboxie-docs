# Block Drivers

`BlockDrivers` was removed in the Sandboxie 4.x era. It controlled whether a sandboxed program could load a driver into the operating system. There is no current Sandboxie Plus or Classic control for this setting.

## Syntax

> [!NOTE]
> This is historical syntax for interpreting older [Sandboxie.ini](SandboxieIni.md) files. It is not an active configuration option.

```ini
BlockDrivers=(y|n)
```

Driver loading and driver installation were separate operations. This setting controlled loading, not installation. Older versions could report [SBIE2103](SBIE2103.md) when a load request was denied. The old installation instructions are not a configuration procedure for current versions.

Historical [Sandboxie Control](SandboxieControl.md) setting: [Sandbox Settings > Restrictions > Low-Level Access](RestrictionsSettings.md#low-level-access-removed).
