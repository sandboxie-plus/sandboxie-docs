# Edit Admin Only

`EditAdminOnly` restricts who can change configuration in [Sandboxie.ini](SandboxieIni.md). It does not determine who may launch programs in the sandbox. Use [Enabled](Enabled.md) to restrict sandbox use.

## Syntax

```ini
EditAdminOnly=(y|n)
```

## Configuration

In [SandMan](PlusMigrationGuide.md), choose the scope you want to protect:

- **Global Settings > Advanced Config > Sandboxie.ini:** Select **Only Administrator user accounts can make changes**. You need administrator rights to change this control.
- **Sandbox Options > Security Options > Box Protection:** Select **Only Administrator user accounts can make changes to this sandbox** to protect a particular sandbox.

The global restriction applies to configuration changes through SandMan and [Sandboxie Control](SandboxieControl.md). It does not prevent users from changing their own user settings.

## Usage

To protect the global configuration and sandbox sections:

```ini
[GlobalSettings]
EditAdminOnly=y
```
