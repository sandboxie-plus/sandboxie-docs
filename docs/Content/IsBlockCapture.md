# Is Block Capture

`IsBlockCapture` was the original name of [Block Screen Capture](BlockScreenCapture.md). The 1.13.4 / 5.68.4 release notes describe it as restricting capture by sandboxed programs.[^1]

## Syntax

```ini
IsBlockCapture=y
```

> [!NOTE]
> This is historical syntax. Current versions do not read this setting.

## Version history

- **Renamed** in 1.13.6 / 5.68.6 to `BlockScreenCapture`. That release also corrected Windows 7 compatibility. Use the current name in new configurations.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L1329-L1374)
