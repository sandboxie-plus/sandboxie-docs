# Pin To Tray

Keep this sandbox in the pinned subset of SandMan’s tray list. Pinning is off by default.[^1]

## Syntax

```ini
PinToTray=(y|n)
```

Set this directly in the sandbox section of `Sandboxie.ini`. SandMan does not inherit this value from global settings or templates.

## Usage

```ini
[DefaultBox]
PinToTray=y
```

`PinToTray` marks the box as pinned for SandMan's tray-list filters. With no direct value, its consumer and checkbox fall back to unpinned. It does not create a separate notification-area icon for the sandbox.

The checkbox is under **Sandbox Options > General Options > Box Options**, labelled **Always show this sandbox in the systray list (Pinned)**. Checking it writes a direct `PinToTray=y`; unchecking it normally removes the direct scalar value. It does not display an inherited template/global value.

The SandMan preference `Options/SysTrayFilter` is configured under **Global Settings > Shell Integration > System Tray > Show boxes in tray list:**. It is a manager preference, not a `GlobalSettings` value inherited by these box consumers. Its absent-value fallback is **All Boxes**.

| Tray mode | Inactive, not pinned | Active, not pinned | Pinned |
| --- | --- | --- | --- |
| All Boxes | shown | shown | shown |
| Active + Pinned | hidden | shown | shown |
| Pinned Only | hidden | hidden | shown |

This assumes the box is otherwise enabled and available. Pinning does not force a disabled or unavailable box into the tray list; the checkbox's "Always" wording does not bypass those conditions.

See [Box Presentation and Actions](BoxPresentation.md) for interactions and when changes take effect.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/SandManTray.cpp#L768-L786)
