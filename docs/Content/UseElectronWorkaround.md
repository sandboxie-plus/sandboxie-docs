# Use Electron Workaround

`UseElectronWorkaround` was a compatibility switch for Electron applications. It is not an alias for [Use Electron Detection](UseElectronDetection.md), which identifies applications by their file layout.[^1]

## Syntax

```ini
UseElectronWorkaround=(y|n)
```

> [!NOTE]
> This is historical syntax. Current versions do not read this setting.

## Version history

- **Changed** in 1.3.4 / 5.58.4: the workaround was off by default.[^2]
- **Removed** in 1.17.4 / 5.72.4. Do not copy this switch into new configurations.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L461)
[^2]: [Change of default](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L2558-L2559)
