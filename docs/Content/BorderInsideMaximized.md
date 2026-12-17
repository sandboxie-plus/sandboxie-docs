# Border Inside Maximized

SandMan moves outside borders and labels inside maximized or snapped windows by default. This per-box setting changes the overlay, not the application window.[^1]

## Syntax

```ini
BorderInsideMaximized=(y|n)
```

## Usage

To disable the automatic inside placement:

```ini
[DefaultBox]
BorderInsideMaximized=n
```

The setting metadata lists _BorderInsideMaximized_ as added in version 1.18.1, while the feature is described in the 1.18.2 / 5.73.2 release notes.

SandMan detects maximized windows separately from snapped windows. Snap detection depends on the availability of `IsWindowArranged`. See [Border Color](BorderColor.md) for outside modes and [Border Label Position](BorderLabelPosition.md) for label placement.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/QSbieAPI/Sandboxie/BoxBorder.cpp#L196-L209)
