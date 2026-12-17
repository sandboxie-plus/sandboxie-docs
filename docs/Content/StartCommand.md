# Start Command

`StartCommand` ran a command through Start.exe when a sandbox started. Introduced in 0.9.5 / 5.51.5, it was an automatic startup entry, not a [Run Command](RunCommand.md) menu item.[^1]

## Syntax

```ini
StartCommand=<command>
```

> [!NOTE]
> This is historical syntax. Current versions do not read this setting.

## Version history

- **Superseded** in 1.0.10 / 5.55.10 by the enhanced [Start Program](StartProgram.md) setting. The release notes give `StartProgram=%SbieHome%\Start.exe ...` as the migration pattern. Replace the ellipsis with the intended Start.exe arguments.[^2]

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L3589)
[^2]: [Startup migration](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L3098-L3099)
