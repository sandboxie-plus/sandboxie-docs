# Box Alias Disabled

SandMan stores a hidden alias in the sandbox section so you can restore it later. This feature was introduced in 1.17.2 / 5.72.2.[^1]

## Syntax

```ini
BoxAliasDisabled=<saved alias>
```

This is the stored format, not a second display name. Normally the entry is absent.

## Hiding and restoring an alias

The current SandMan **Rename Sandbox** dialog has separate controls for the real sandbox name and its alias. It can hide an alias without discarding its text by moving the value between _BoxAlias_ and _BoxAliasDisabled_:

* With an active alias, _BoxAlias_ stores the text and _BoxAliasDisabled_ is absent.
* With **Hide alias** selected, _BoxAlias_ is removed and _BoxAliasDisabled_ stores the text.
* Clearing the alias removes both settings.
* Re-enabling the saved alias restores it to the active _BoxAlias_ setting.

For example, a hidden alias may be stored as:

```ini
[DefaultBox]
BoxAliasDisabled=Development & Testing
```

_BoxAliasDisabled_ is UI persistence for a hidden alias, not another active alias. Normal display paths read _BoxAlias_; hiding an alias does not change _BoxAliasDisplayMode_.

See [Box Alias](BoxAlias.md) and [Box Alias Display Mode](BoxAliasDisplayMode.md).

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L1898-L1913)
