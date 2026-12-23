# File Recovery

In Sandboxie Plus, open **Sandbox Options > File Options > File Recovery** to choose where SandMan looks for files and when it offers to recover them. Adding a folder does not save files to the host automatically.

## Choose where to look

Under **Quick Recovery**, choose **Add Folder** to add the [folders](../Content/RecoverFolder.md) where your sandboxed programs save files. For example, add **Downloads** if you want to recover browser downloads. SandMan also checks subfolders.

## Choose when to recover files

- **[Quick Recovery](../Content/QuickRecovery.md):** Right-click the sandbox and choose **Recover Files** when you are ready to review saved files. This works even if Immediate Recovery is off.
- **[Immediate Recovery](../Content/ImmediateRecovery.md):** Enable the [recovery prompt](../Content/AutoRecover.md) to receive offers as programs save eligible files in the configured folders. [Exclude folders or file extensions](../Content/AutoRecoverIgnore.md) to avoid prompts for temporary files.

Restart affected sandboxed programs after changing the folders, prompts or exclusions so that automatic detection uses the new settings.

## Recover a file

1. Select the files in the recovery window.
2. Under **Recover target**, choose **Original location** or **Browse for location**. For files on a network share, select a local folder.
3. Click **Recover**. Check any overwrite prompt carefully. SandMan moves the selected files out of the sandbox rather than keeping a second copy inside it.
4. Check the destination before deleting the sandbox contents.

## Recovery Log {#recovery-log}

Use the **Recovery Log** to check where a recovered file went. In **Advanced View**, select the **Recovery Log** tab in the main window. In **Simple View** or **Vintage View**, choose **View > Recovery Log** to open a separate window. SandMan records recoveries even when the log is hidden.

Each entry shows the **Time** of recovery, the source sandbox under **Box Name** and the destination under **File Path**. In the separate window, double-click an entry to select the recovered file in File Explorer.

Select one or more entries and right-click. Choose **Copy Cell** to copy the current column for the selected entries, **Copy Row** to copy the selected rows or **Copy Panel** to copy the whole log. Use **Auto Scroll** to follow new entries.

To clear all entries, right-click the log and choose **Cleanup Recovery Log**. This leaves the recovered files in place.

## If a file is missing

Choose **Refresh** to rescan. If the file was saved outside the configured folders, select **Show All Files**. If the file is in a configured folder, check whether Immediate Recovery is set to [apply the same exclusions to Quick Recovery](../Content/UseAutoRecoverIgnoreForQuick.md).

See [File Recovery Architecture](../Content/RecoveryArchitecture.md) for details on detection, scanning and recovery.
