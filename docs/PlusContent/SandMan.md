# SandMan Main Window

SandMan is the manager for Sandboxie Plus. Use the sandbox list to launch a program, check where it is running, recover files or change the settings of one sandbox. For a first exercise, see [Getting Started with Sandboxie Plus](GettingStartedPlus.md).

## Choose a view

Open **View** to change the layout. Switching views changes the manager interface, not the isolation settings of your sandboxes.

- **Simple View** keeps common sandbox and program actions in the foreground.
- **Advanced View** adds diagnostic panels and controls for inspecting hidden boxes and other sessions.
- **Vintage View (like SbieCtrl)** uses menus familiar to [Sandboxie Control](../Content/SandboxieControl.md) users. You are still running SandMan, not Sandboxie Classic.

For appearance, task-list filters and the choice between a page tree and nested tabs, see [User Interface](UserInterface.md).

## Work with a sandbox or a program

Expand a sandbox to see its running programs. Right-click the **sandbox name** for actions that apply to the box. Right-click a **program beneath it** for actions on that process. For example, **Terminate** stops the selected process, whereas **Terminate All Programs** stops programs throughout the selected sandbox. Close programs normally when possible to avoid losing unsaved work.

### Main menu

| Task | Simple or Advanced View | Vintage View |
| --- | --- | --- |
| Create a sandbox | Sandbox > Create New Box | Sandbox > Create New Sandbox |
| Change manager or global settings | Options > Global Settings | Configure > Global Settings |

### Right-click a sandbox

| Task | Simple or Advanced View | Vintage View |
| --- | --- | --- |
| Launch an application | Run > Run Program | Run > Run Any Program |
| Move selected files out | Recover Files | Quick Recover |
| Change one sandbox | Sandbox Options | Sandbox Settings |
| Stop the programs in a sandbox | Terminate All Programs | Terminate Programs |
| Clear sandbox contents | Delete Content | Delete Content |

Use [Sandbox Options](SandboxOptions.md) for rules that belong to the selected box. For example, change its recovery folders there. Use [Global Settings](GlobalSettings.md) for manager preferences such as how SandMan presents notifications.

See [Sandbox Management](SandboxManagement.md) to organize, rename or duplicate boxes. To work with a box without opening the main window, use the [System Tray Menu](SystemTray.md).

## Find a sandbox or process

In Simple or Advanced View, choose **View > Refresh View** or press **F5** to refresh the display. If a sandbox is missing, switch to Advanced View and check **View > Show Hidden Boxes**. If you are looking for a process in another Windows session, check **View > Show All Sessions**. These controls affect what the list displays.

## Inspect and recover files

In Simple or Advanced View, select a sandbox and choose **View > Show File Panel** (`Ctrl+D`) to inspect its files. See [File Browser](FileBrowser.md) for the difference between browsing stored files and running Explorer inside the sandbox. To keep a document outside the sandbox, use [Recover Files](FileRecovery.md) and verify the destination before deleting content.

**Delete Content** clears the contents of a sandbox. **Remove Sandbox** removes the definition itself. Neither is a substitute for recovering files. See [Sandbox Deletion and Removal Lifecycle](../Content/SandboxRemoval.md) for automatic cleanup and protection settings.

## Read the logs

In Advanced View, use the tabs below the sandbox list to answer different questions:

- **Sbie Messages:** What did Sandboxie report? Look up the message number in [SBIE Messages](../Content/SBIEMessages.md).
- **Trace Log:** Which resources did a sandboxed program try to access? See [Trace logging](TraceLog.md) for how to collect and interpret records.
- **Recovery Log:** Which files were recovered? Check the destination itself before clearing a sandbox.

If you are moving from Classic, the [Plus Migration Guide](../Content/PlusMigrationGuide.md) compares the two interfaces.
