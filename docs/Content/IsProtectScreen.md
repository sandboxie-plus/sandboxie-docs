# Is Protect Screen

`IsProtectScreen` was introduced in 1.13.2 / 5.68.2 to protect sandboxed windows from capture. Use [Cover Boxed Windows](CoverBoxedWindows.md) in current configurations.[^1]

## Syntax

```ini
IsProtectScreen=y
```

> [!NOTE]
> This is historical syntax. Current versions do not read this setting.

## Version history

- **Changed** in 1.13.3 / 5.68.3 with fixes to window protection.
- **Renamed** in 1.13.6 / 5.68.6 to `CoverBoxedWindows`. This is distinct from restricting capture *by* a sandboxed application with [Block Screen Capture](BlockScreenCapture.md).

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L1330-L1407)
