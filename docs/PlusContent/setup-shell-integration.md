# Setup Wizard: Shell Integration

The first three options start checked. Choose the Windows shortcuts you want before selecting **Next**. The last option controls who can edit the configuration and is independent of the shortcuts.

## Choose how to start Sandboxie-Plus

| Option | Effect when you finish setup |
| --- | --- |
| **Start UI with Windows** | Starts the Sandboxie-Plus manager when you sign in. Clear this option to disable automatic startup of the manager. |
| **Add 'Run Sandboxed' to the explorer context menu** | Adds a command to File Explorer so you can choose to run a program inside a sandbox. It does not force the program to run sandboxed on every launch. |
| **Add desktop shortcut for starting Web browser under Sandboxie** | Adds a desktop shortcut for launching your web browser sandboxed. It does not change how your existing browser shortcut works. |

Clearing the Explorer or desktop option skips adding that integration. It does not remove an existing menu entry or shortcut. After setup, check the context menu of an executable or look for the new desktop shortcut.

## Restrict configuration changes

Before selecting **Only applications with admin rights can change configuration**, make sure you can run Sandboxie Manager as an administrator. This option enables [EditAdminOnly](../Content/EditAdminOnly.md) globally. A manager running without elevation can then be unable to save changes to Sandboxie.ini.

If that happens, choose **Sandbox > Restart As Admin** in the Advanced interface and approve the elevation prompt before editing the configuration. Clearing the checkbox when you rerun the wizard does not turn off an existing restriction.

Continue to [Update Settings](setup-update-settings.md) or return to the [Setup Wizard overview](setup-wizard.md).
