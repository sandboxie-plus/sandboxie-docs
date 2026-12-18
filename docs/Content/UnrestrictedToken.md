# Unrestricted Token

<div id="unrestrictedtoken"></div>

`UnrestrictedToken` duplicates the preliminary token instead of restricting or reconstructing it. It was introduced in 0.2.1 / 5.41.1.

## Syntax

```ini
UnrestrictedToken=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `UnrestrictedToken=n`.

## Usage

```ini
[DefaultBox]
UnrestrictedToken=y
```

The example skips the heavy token-restriction or reconstruction stage, causing Sandboxie to duplicate the token received from the earlier stage.

That token may already have been modified by preliminary filtering. Enabling *UnrestrictedToken* alone does not restore groups, privileges, or other properties removed earlier.

This setting does not disable file-system or registry virtualization and isolation, IPC controls, network restrictions, or other independent sandbox mechanisms.

See [Advanced Token Settings](AdvancedTokenSettings.md).
