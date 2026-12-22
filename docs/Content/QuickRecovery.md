# Quick Recovery

Quick Recovery lets you choose which files to move out of a sandbox before you delete its contents. It works even when [Immediate Recovery](ImmediateRecovery.md) is off.

## Sandboxie Plus

1. In SandMan, right-click the sandbox and choose **Recover Files**.
2. Select the files you want to keep. Choose **Refresh** if a program has saved more files since you opened the window.
3. Under **Recover target**, choose **Original location** to use the corresponding folder outside the sandbox, or **Browse for location** to choose another folder. For files on a network share, choose a local destination.
4. Click **Recover**. If prompted, check the destination before replacing an existing file. Confirm that the files arrived before deleting the sandbox contents.

If a file is missing, select **Show All Files** to look beyond the [configured folders](RecoverFolder.md). Use **Add Folder** to include a location in future scans. To change which files SandMan normally lists, see [File Recovery](../PlusContent/FileRecovery.md).

If [Quick Recovery filtering](UseAutoRecoverIgnoreForQuick.md) is enabled, **Show Ignored** reveals files hidden by [exclusions](AutoRecoverIgnore.md). This does not change [automatic detection](AutoRecover.md). See [File Recovery Architecture](RecoveryArchitecture.md) for how scanning and detection differ.

## Sandboxie Classic

[Sandboxie Control](SandboxieControl.md) > [Sandbox Menu](SandboxMenu.md) > Quick Recovery

[Sandboxie Control](SandboxieControl.md) > [Tray Icon Menu](TrayIconMenu.md) > Quick Recovery

![](../Media/QuickRecoverSandbox.png)

Sandboxed programs create files and folders inside the sandbox. It may be desirable to move some of these created files out of the sandbox. For instance, a document file downloaded by a sandboxed browser is saved into the sandbox, but that file should be extracted and placed in the _Documents_ folder outside the sandbox.

The rudimentary approach is to use the regular, non-sandboxed Windows Explorer to navigate inside the folders that make up the sandbox. By using the [Sandbox Menu > Sandbox > Explore Contents](SandboxMenu.md#sandbox-menu) command, you can open a folder window (unsandboxed) with a view into the sandbox. You can then navigate in the depth of the sandbox folder, and _cut_ sandboxed files in order to _paste_ them somewhere else.

Quick Recovery lists files and folders in the configured recovery locations. You can move selected items to their corresponding locations outside the sandbox or choose a different destination.

To invoke the Quick Recovery window, use the [Sandbox Menu > Sandbox > Quick Recovery](SandboxMenu.md#sandbox-menu) command (or the corresponding command from the [Tray Icon Menu](TrayIconMenu.md)). Quick Recovery also appears as part of the [Delete Sandbox](DeleteSandbox.md) window.

**The Quick Recovery Window**

The central area which extends to the lower right corner of the window shows the quick-recoverable files and folders in a particular sandbox. Select a file or folder, and then click one of the two _Recover to_ buttons on the left:

*   _Recover to Same Folder_ moves the file (or folder) from the sandbox to a corresponding location outside the sandbox. For example, the picture above shows the file _favicon.ico_ in the sandboxed _Desktop_ folder. Clicking this command on the file will move it to the real desktop folder.
*   _Recover to Any Folder_ first displays a _Browse For Folder_ dialog box, then moves the file (or folder) to the folder selected in the dialog box.

These commands are also available if you invoke the context menu on a file or folder, typically by clicking the right mouse button on it.

**Adding Folders to Quick Recovery**

As noted, configured literal folders provide the normal Quick Recovery scan roots. Current new-box defaults include _Desktop_ and _Documents_ (_Personal_), plus _Downloads_ where available; _Favorites_ is not a current default. These are box-creation settings, not intrinsic scan roots for every box. Enabled templates can also supply effective `RecoverFolder` entries.

*   You can add more folders using the _Add Folder_ button.
*   You can use [Sandbox Settings > Recovery > Quick Recovery](RecoverySettings.md#quick-recovery) to add and remove folders.
*   When [Sandboxie Control](SandboxieControl.md) is in [Files And Folders View](FilesAndFoldersView.md) view, you can right-click a folder and select _Add Folder to Quick Recovery_.

* * *

Go to [Delete Sandbox](DeleteSandbox.md), [Immediate Recovery](ImmediateRecovery.md), [Sandboxie Control](SandboxieControl.md), [Help Topics](HelpTopics.md).
