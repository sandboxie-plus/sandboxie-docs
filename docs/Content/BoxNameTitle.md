# Box Name Title

`BoxNameTitle` controls how Sandboxie marks the window titles of sandboxed programs. Including the sandbox name helps distinguish windows of the same application running in different sandboxes.

## Syntax

```ini
BoxNameTitle=(y|n|-)
```

## Configuration

In Sandboxie Plus, open **Sandbox Options > General Options > Box Options** and find **Sandbox Indicator in title**.

| SandMan choice | Value | Example title |
| --- | --- | --- |
| Don't alter the window title | `-` | `Document` |
| Display [#] indicator only | `n` | `[#] Document [#]` |
| Display box name in title | `y` | `[#] [DefaultBox] Document [#]` |

Selecting the indicator-only option in SandMan clears the sandbox's explicit value instead of writing `n`. An inherited setting can therefore affect the result.

In [Sandboxie Control](SandboxieControl.md), see [Sandbox Settings > Appearance](AppearanceSettings.md).

## Usage

To display the sandbox name, add this entry to [Sandboxie.ini](SandboxieIni.md):

```ini
[DefaultBox]
BoxNameTitle=y
```

Sandboxie may skip title modification for windows detected as using custom or client-drawn title bars to avoid excessive DWM repaint activity and high CPU usage. See [Disable Custom Title Optimization](DisableCustomTitleOpt.md) for the per-program opt-out.
