# Enable Win32 Hook

<div id="enablewin32hook"></div>

`EnableWin32Hook` adds matching eligible calls to the driver-wide Win32k hook selection. It was introduced in 1.0.4 / 5.55.4.

## Syntax

```ini
EnableWin32Hook=<name-or-pattern>
```

The driver reads `[SysCallPresets]` and global entries, not box-specific lists. Repeat the setting for more names. Match the `win32u.dll` export without `Nt`, preserving case. Wildcards `*` and `?` are supported.

## Usage

```ini
[GlobalSettings]
EnableWin32Hook=GdiDdDDI*
```

The example matches the family already selected by default. It does not enable hooks for an application that would otherwise skip them.

The driver checks the stability blacklist before either pattern list. It compares the strongest matching enable and disable patterns; disabling wins ties. Without a match it selects names beginning with `GdiDdDDI`. Reloading approvals alone does not rebuild this table.

> [!WARNING]
> Changing the hook set can disrupt mediation or cause a system crash. Keep the shipped selection unless diagnosing a specific issue.

See [Win32k Hooks](Win32kHooks.md).
