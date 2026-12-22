# User Accounts Settings

Use the account list to restrict a sandbox to particular Windows users or groups. This controls who can use the sandbox, not the privileges of programs inside it.

## Sandboxie Plus

1. Right-click the sandbox in SandMan and choose **Sandbox Options > Advanced Options > Users**. If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening the dialog.
2. Choose **Add User** and select a Windows account or group. Repeat for other accounts that should have access.
3. Review the list and choose **Apply**. To remove an entry, select it and choose **Remove**.

An empty list means all users are allowed. Removing the last entry does not disable the sandbox. See [Enabled](Enabled.md) for the stored values.

## Sandboxie Classic

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > User Accounts:

![](../Media/UserAccountsSettings.png)

This settings page can restrict use of this sandbox to specific user accounts. The _Add User_ button opens a standard Windows user account selection dialog box which can be used to find and select specific user accounts. User account groups may also be specified.

A sandbox that has been restricted to specific users is considered hidden to all other user accounts. Those other user accounts will not see the sandbox listed in [Sandboxie Control](SandboxieControl.md), and [Forced Programs](ProgramStartSettings.md#forced-programs) and [Forced Folders](ProgramStartSettings.md#forced-folders) settings will not apply to those user accounts.

A user account to which any sandboxes are hidden will have the [Reveal Hidden Sandbox](SandboxMenu.md#reveal-hidden-sandbox) command appear in the [Sandbox Menu](SandboxMenu.md) in [Sandboxie Control](SandboxieControl.md).

Related [Sandboxie Ini](SandboxieIni.md) setting: [Enabled](Enabled.md)
