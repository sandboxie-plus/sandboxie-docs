# Use Vivaldi Workaround

`UseVivaldiWorkaround` controlled a temporary fix for a Vivaldi browser hooking problem in 1.0.19 / 5.55.19. The fix was active by default.[^1]

## Syntax

```ini
UseVivaldiWorkaround=n
```

The historical release notes document `n` to disable the workaround. It was not a general browser detection switch.

> [!NOTE]
> This is historical syntax. Current versions do not read this setting.

## Version history

- **Removed** in 1.4.2 / 5.59.2 after the underlying [Vivaldi issue](https://github.com/sandboxie-plus/Sandboxie/issues/1783) was fixed. No replacement switch is required.[^2]

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2938-L2939)
[^2]: [Vivaldi fix](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2486)
