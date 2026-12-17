# Custom Color

Keep the current border color when switching the box type preset in SandMan. This per-box flag is off by default.[^1]

## Syntax

```ini
CustomColor=(y|n)
```

Set this directly in the sandbox section of `Sandboxie.ini`. SandMan does not inherit this value from global settings or templates.

## Usage

```ini
[DefaultBox]
CustomColor=y
```

`CustomColor` does not define a color. The actual color remains in [`BorderColor`](BorderColor.md). `CustomColor=y` tells SandMan to preserve that color when changing **Box Type Preset**. Without the flag, changing the preset can apply the newly selected preset's color. A custom `BorderColor` can still be used without this flag; the flag concerns preservation during preset changes.

This setting does not enable the border, contain RGB values, or control border width or opacity. It also does not preserve the old security/isolation preset: changing **Box Type Preset** still changes the applicable preset controls even when the color is retained.

There is no checkbox labelled `CustomColor`. The color controls under **Sandbox Options > General Options > Box Border** manage its state. Selecting or adjusting a custom color records `CustomColor=y` when applied; resetting to the preset color removes the flag when applied. With no direct value, the consumer's fallback is disabled.

See [Box Presentation and Actions](BoxPresentation.md) for interactions and when changes take effect.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L1465-L1482)
