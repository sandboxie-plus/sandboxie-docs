# Block Sys Param

`BlockSysParam` was removed in the Sandboxie 4.x era. It controlled whether a sandboxed program could change Windows system parameters such as the desktop wallpaper. There is no current Sandboxie Plus or Classic control for this setting.

## Syntax

> [!NOTE]
> This is historical syntax for interpreting older [Sandboxie.ini](SandboxieIni.md) files. It is not an active configuration option.

```ini
BlockSysParam=(y|n)
```

Older releases could record a blocked [SystemParametersInfo](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-systemparametersinfoa) request in the [Resource Access Monitor](ResourceAccessMonitor.md). In an entry such as `SystemParametersInfo:nnnnnnnn`, the hexadecimal number identified the requested action.

Historical [Sandboxie Control](SandboxieControl.md) setting: [Sandbox Settings > Restrictions > Low-Level Access](RestrictionsSettings.md#low-level-access-removed).
