# Block Win Hooks

`BlockWinHooks` was removed in the Sandboxie 4.x era. It controlled how Sandboxie handled requests to install system-wide Windows hooks. There is no current Sandboxie Plus or Classic control for this setting.

## Syntax

> [!NOTE]
> This is historical syntax for interpreting older [Sandboxie.ini](SandboxieIni.md) files. It is not an active configuration option.

```ini
BlockWinHooks=(y|n)
```

The historical default limited the hook to applications in the same sandbox as the requesting program. This description explains the old setting, not a guarantee about the current implementation.

Historical [Sandboxie Control](SandboxieControl.md) setting: [Sandbox Settings > Restrictions > Low-Level Access](RestrictionsSettings.md#low-level-access-removed).
