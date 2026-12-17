# Double Click Action

Choose what SandMan does when you double-click this sandbox. The default action opens Sandbox Options.[^1]

## Syntax

```ini
DblClickAction=(!options|!browse|!recovery|!run)
DblClickAction=<command>
```

Set this directly in the sandbox section of `Sandboxie.ini`. SandMan does not inherit this value from global settings or templates.

## Usage

`DblClickAction` selects the action for an applicable double-click on a sandbox:

```ini
[DefaultBox]
DblClickAction=!browse
```

Under **Sandbox Options > General Options > Box Options > Double click action:**, the editable selector provides:

| Value | SandMan label | Action |
| --- | --- | --- |
| `!options` | **Open Box Options** | Opens Sandbox Options. |
| `!browse` | **Browse Content** | Opens SandMan's sandbox-content browser. |
| `!recovery` | **Start File Recovery** | Opens the file-recovery window and scans; it does not enable Immediate Recovery. |
| `!run` | **Show Run Dialog** | Opens the Run Sandboxed dialog through `Start.exe`. |

An absent or empty value opens Sandbox Options. Selecting **Open Box Options** normally removes `DblClickAction` rather than storing `!options`. An unknown value beginning with `!` also opens Sandbox Options. **Ctrl + double-click** opens Sandbox Options regardless of the configured action.

A non-empty value that does not begin with `!` is command text forwarded to `Start.exe` for that sandbox, for example:

```ini
[DefaultBox]
DblClickAction="C:\Tools\example.exe" --example
```

This is not a [`RunCommand`](RunCommand.md) name, Run Menu caption, or program alias. The dispatcher does not resolve it against Run Menu entries, and the current selector does not automatically list those entries. It is not an unrestricted shell-language parser; do not assume pipelines or redirection are interpreted.

Invalid custom command text still causes a launch attempt, not an automatic fallback to Sandbox Options. Downstream launch errors can occur, and the configured value is not automatically deleted on failure. Changing the action in the interface can also update the custom-icon selection; review it before applying changes.

SandMan compares built-in commands without regard to case. For a custom command beginning with `\`, it prepends the sandbox file root before forwarding the command.

See [Box Presentation and Actions](BoxPresentation.md) for interactions and when changes take effect.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Views/SbieView.cpp#L2372-L2399)
