# Drop Admin Rights

`DropAdminRights=y` prevents programs in this sandbox from using rights granted by membership in the Administrators and Power Users groups. A program that needs those rights may fail to install or change settings. If your account already lacks those rights, you may notice little difference.

## Syntax

```ini
DropAdminRights=(y|n)
```

Setting `n` does not grant administrator rights to a standard user.

## Configuration

**Sandboxie Plus:** Open **Sandbox Options > Security Options > Security Hardening** and select **Drop rights from Administrators and Power Users groups**. Enabling all security enhancements selects this option and prevents you from clearing it independently. The control is also unavailable when SandMan itself is running as administrator.

**Sandboxie Classic:** In [Sandboxie Control](SandboxieControl.md), open [Sandbox Settings > Restrictions > Drop Rights](RestrictionsSettings.md#drop-rights).

## Usage

To drop these rights in `DefaultBox`, use this entry in [Sandboxie.ini](SandboxieIni.md):

```ini
[DefaultBox]
DropAdminRights=y
```
