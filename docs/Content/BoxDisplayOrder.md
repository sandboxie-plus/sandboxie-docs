# Box Display Order

Sandboxie Control Classic and the legacy Start.exe selector use this per-user layout to order and group sandboxes. SandMan uses it only as a fallback for [Box Grouping](BoxGrouping.md).[^1]

## Syntax

```ini
BoxDisplayOrder=<box or group>[,<box or group>...]
```

A group has the form `Name(Box1,Box2)`. Groups can contain other groups. Classic reads the user layout first, falls back to `UserSettings_Default` if absent and adds missing enabled sandboxes to the list.[^2]

## Usage

```ini
[UserSettings_Default]
BoxDisplayOrder=Browsers(BrowserBox,TestBox),DefaultBox
```

This default layout puts two sandboxes in **Browsers** and leaves `DefaultBox` at the top level. An existing user layout takes precedence.

When no `BoxGrouping` map is available, SandMan tries its own `UIConfig/BoxDisplayOrder` preference before the user setting. Saving a modern SandMan layout writes `BoxGrouping`, not a synchronized Classic layout.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L3281-L3289)
[^2]: [Classic layout selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/apps/common/BoxOrder.c#L388-L424)
