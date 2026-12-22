# Sandbox Options

To change the rules for one sandbox in Sandboxie Plus, right-click its name in [SandMan](SandMan.md) and choose **Sandbox Options**. In Vintage View, choose **Sandbox Settings**. Check the sandbox name in the window before making changes.

For manager preferences such as the display language, tray icon or notification presentation, use [Global Settings](GlobalSettings.md) instead.

## Find the right page

| What you want to change | Where to look |
| --- | --- |
| Which folders to scan and when to offer files for recovery | File Options > [File Recovery](FileRecovery.md) |
| How existing files are copied into the sandbox | File Options > [File Migration](../Content/FileMigrationSettings.md) |
| Which programs belong to a named group | Program Control > [Grouping](../Content/ProcessGroup.md) |
| Which programs may start | Program Control > [Start Restrictions](../Content/ClosedIpcPath.md) |
| Which programs keep a sandbox active or close with it | Program Control > Stop Behaviour: [leader](../Content/LeaderProcess.md) and [lingering](../Content/LingerProcess.md) programs |
| Access to files, registry keys and other resources | [Resource Access](../Content/ResourceAccess.md) |
| Network access for individual programs | Network Options > [Process Restrictions](ProcessRestrictions.md) |
| Commands to run on sandbox events | Advanced Options > [Triggers](Triggers.md) |

## If a page looks different or is missing

- **Tree or tabs:** The [User Interface](UserInterface.md) settings let you choose a page tree or nested tabs. This changes how you navigate the dialog.
- **Grouped or separate pages:** With the grouped layout, expand **Program Control**. With separate pages, look for **Program Groups**, **Start Restrictions** and **Stop Behaviour** directly. To try the other layout without changing your preference, close the dialog and hold **Alt** while reopening it.
- **Advanced pages:** If **Advanced Options** or **Security Isolation** is missing, switch to **View > Advanced View** in the main window or hold **Ctrl** while opening the dialog.

## Apply and check a change

For example, to include a working folder in recovery scans:

1. Open **File Options > File Recovery**. Under **Quick Recovery**, choose **Add Folder** and select the folder.
2. Choose **Apply** to save without closing the dialog. Check that the folder appears in the list.
3. Choose **OK** to save and close. Reopen **Recover Files** for that sandbox to scan the new location. Only files stored in the sandbox are candidates for recovery.

**Cancel** discards unapplied edits. It does not undo an earlier **Apply**. To reverse the example, remove the folder you added and apply the change again. Removing the recovery rule does not delete the folder.

Some changes affect only newly started programs. Check the relevant setting page before testing a change in a program that was already running.

For the separate Sandboxie Control application, see [Sandbox Settings](../Content/SandboxSettings.md).
