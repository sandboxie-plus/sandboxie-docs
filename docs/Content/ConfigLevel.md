# Config Level

`ConfigLevel` records which configuration updates the manager has applied to a sandbox in [Sandboxie.ini](SandboxieIni.md). It is not a security level, a sandbox preset or a Sandboxie version number.

## Syntax

```ini
ConfigLevel=<number>
```

This is a stored value maintained by the manager. Leave it in place when editing an existing sandbox. Raising the number manually can cause the manager to skip updates, and lowering it can cause earlier changes to be applied again.

## Why the value changes

When SandMan loads a sandbox, it checks its configuration level. The update logic through level 10 applies the steps missing from earlier configurations and records `ConfigLevel=10`. A sandbox already at level 10 or higher skips those steps.

For example, the level 10 update replaces an enabled `OpenProtectedStorage` setting with the corresponding template. Other updates depend on the sandbox's existing settings. Two sandboxes at the same level need not have the same [templates](TemplateArchitecture.md).

[Sandboxie Control](SandboxieControl.md) distinguishes initial setup from an upgrade. It can write level 9 during initial setup and then advance an existing level 9 configuration to 10 on a later update. A value of 9 alone does not indicate that the configuration is damaged.

## Earlier versions

Before Sandboxie 3.x, `ConfigLevel` was stored in `[GlobalSettings]`. The per-sandbox mechanism does not use that old global entry. The change from level 8 to 9 dates to 0.7.5 / 5.49.8.
