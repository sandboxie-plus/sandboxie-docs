# Enabled

`Enabled` determines whether a sandbox is available for launching programs and can restrict it to specific Windows users or groups. Restricting a sandbox to administrators does not give a program administrator rights.

## Syntax

```ini
Enabled=y
Enabled=y,<user-or-group>[,<user-or-group>...]
Enabled=n
```

Use `y` without a list to allow all users, or specify Windows account or group names after `y`. Use `n` to disable the sandbox. See [Yes Or No Settings](YesOrNoSettings.md).

## Configuration

**Sandboxie Plus:** Open **Sandbox Options > Advanced Options > Users** and choose **Add User**. Saving an empty user list writes `Enabled=y`, not `Enabled=n`. Removing the last user therefore removes the restriction rather than disabling the sandbox.

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

**Sandboxie Classic:** In [Sandboxie Control](SandboxieControl.md), open [Sandbox Settings > User Accounts](UserAccountsSettings.md). The [Reveal Hidden Sandbox](SandboxMenu.md#reveal-hidden-sandbox) command concerns visibility, not permission to use the sandbox.

## Usage

To restrict `InstallBox` to the Administrators group, use this entry in [Sandboxie.ini](SandboxieIni.md):

```ini
[InstallBox]
Enabled=y,Administrators
```

Users outside the permitted list cannot start programs in this sandbox. Its [Force Process](ForceProcess.md) and [Force Folder](ForceFolder.md) rules do not apply to them.
