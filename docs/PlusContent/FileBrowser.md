# File Browser

Use SandMan's file browser to see what a sandbox has stored. If you want to see the files **as a program inside the sandbox sees them**, run Windows Explorer in that sandbox instead. The two views need not contain the same files.

## Browse files in SandMan

Select one sandbox in the [main window](SandMan.md), then choose how to browse it:

| View | Panel in the main window | Separate browser for one sandbox |
| --- | --- | --- |
| Simple or Advanced | View > Show File Panel (`Ctrl+D`) | Right-click the sandbox > Box Content > Browse Files |
| Vintage | View > Files and Folders | Right-click the sandbox > Sandbox Tools > Browse Content |

The panel follows the selected sandbox. Use a separate browser if you want to keep one sandbox open while selecting another in the main window. Choosing the separate browser again for the same sandbox brings its existing window forward.

## Recover selected files

Select the files or folders you want to keep and right-click the selection.

- **Recover to Same Folder** moves the files to their corresponding locations outside the sandbox.
- **Recover to Any Folder** lets you choose a destination. Use this if you want to compare a sandboxed document with the original without replacing it.

A selected folder includes its contents. Check the destination and any overwrite prompt before proceeding. Verify the recovered files outside the sandbox before deleting anything.

If file checkers are configured, **Run Recovery Checks** lets you check selected files without moving them. To scan the folders you normally save to instead of browsing the whole sandbox, see [File Recovery](FileRecovery.md).

## Choose the right Explorer command

Right-click the sandbox name in SandMan:

- **Box Content > Explore Content** opens the sandbox storage folder in Windows Explorer. In Vintage View, choose **Explore Content** directly. An empty sandbox may have no folder to open.
- **Run > Standard Applications > Windows Explorer** starts Explorer inside the sandbox. In Vintage View, choose **Run > Run Windows Explorer**. This view can include files from the host that have never been copied into sandbox storage.

For example, an existing document may be visible to sandboxed Explorer but absent from the file panel until the sandboxed application changes it. See [File Migration](../Content/FileMigrationSettings.md) for how files are copied into a sandbox.

> [!WARNING]
> Double-clicking a file in SandMan's browser asks Windows to open its stored path. It is not an explicit **Run** command for the selected sandbox. Do not use double-click to test whether an unfamiliar program runs sandboxed.

## Delete selected items

Delete only files or folders you no longer need. Deleting a selection in the browser is different from [clearing the entire sandbox](SandboxManagement.md). Do not rely on being able to undo a deletion.

For Sandboxie Control (Classic), see [Files and Folders View](../Content/FilesAndFoldersView.md).
