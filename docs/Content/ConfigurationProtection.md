# Configuration Protection

Use configuration protection to control who can change [Sandboxie.ini](SandboxieIni.md). This is separate from deciding [who may run programs in a sandbox](Enabled.md).

## Sandboxie Plus

In [SandMan](../PlusContent/SandMan.md), open **Options > Global Settings > Advanced Config > Sandboxie.ini** and find **Config protection**. In Vintage View, start with **Configure > Global Settings**.

- [EditAdminOnly](EditAdminOnly.md) restricts configuration changes to administrators.
- [EditPassword](EditPassword.md) requires a password to make changes.
- [ForceDisableAdminOnly](ForceDisableAdminOnly.md) restricts use of **Pause Forcing Programs** to administrators. This controls a command, not editing of the file.
- **Clear password when main window becomes hidden** clears the remembered password, not the configured password. See [ForgetPassword](ForgetPassword.md).

These choices can be combined. Configuration editing restrictions cover global, sandbox and template sections in `Sandboxie.ini`, not per-user preference sections.

> [!IMPORTANT]
> These controls do not protect separate configuration files for portable boxes. This distinction concerns where the box configuration is stored, not whether you launched SandMan in portable mode.

## Sandboxie Classic

In [Sandboxie Control](SandboxieControl.md), use [Configure > Lock Configuration](ConfigureMenu.md#lock-configuration).

## File access

Configuration protection in the manager does not replace Windows file permissions. Check which [configuration file](SandboxieIni.md#location) is active and who can modify it. Changing which file is loaded can also change the protections in effect.
