# Sandbox Management

Use the sandbox list in [SandMan](SandMan.md) to create a sandbox, organize existing ones or copy a configuration. Right-click the sandbox name rather than a program running beneath it.

## Create a sandbox

1. If the new sandbox belongs in an existing group, select the group first.
2. Choose **Sandbox > Create New Box**. In Vintage View, choose **Sandbox > Create New Sandbox**.
3. Enter a unique name and choose a [sandbox preset](box-preset-comparison.md). For a first test, choose **Standard Sandbox**. To keep files after the last program closes, select **Configure advanced options** and make sure **Auto delete content when last process terminates** is unchecked.
4. Complete the wizard and choose **Finish**. Find the new name in the list and open [Sandbox Options](SandboxOptions.md) to review its settings.

To try the sandbox with a document you can recover afterward, follow [Getting Started with Sandboxie Plus](GettingStartedPlus.md).

## Organize sandboxes into groups

Choose **Sandbox > Create Box Group** or, in Vintage View, **Sandbox > Create New Group**. Give the group a name, then right-click an existing sandbox, choose **Move Sandbox** and select the group.

Moving a sandbox into a [box group](../Content/BoxGrouping.md) changes where it appears in the list. It does not move its files to another drive or give it the settings of other group members. To change where files are stored, see [Sandbox Storage Locations](SandboxStorageLocations.md).

Right-click a group to choose **Rename Group** or **Remove Group**. Removing a group moves its members up one level. It does not delete the sandboxes.

## Rename a sandbox or change its displayed name

Select one sandbox and choose **Rename Sandbox** from its context menu. If you only want a friendlier label, use a [box alias](../Content/BoxAlias.md). An alias leaves the actual sandbox name unchanged, which is useful when a shortcut or script refers to that name.

If you change the actual name, check any shortcuts or scripts that use the old one. The rename command is unavailable while an image-backed sandbox is mounted.

## Duplicate a sandbox

Close programs in the source sandbox first, then right-click it and open **Sandbox Tools**. Choose what the new sandbox should contain:

| What you want | Simple or Advanced View | Vintage View |
| --- | --- | --- |
| The same settings without the source files | Duplicate Box Config | Duplicate Sandbox Config |
| The settings and sandbox contents | Duplicate Box with Content | Duplicate Sandbox with Content |

Give the copy a new name. For example, use the configuration-only option to test an application without bringing across an existing browser profile. If you copy the contents, check the new sandbox in the [File Browser](FileBrowser.md) before relying on it. A new configuration can appear even if copying the files did not finish.

## Empty or remove a sandbox

Close its programs, [recover any files you need](FileRecovery.md) and verify them outside the sandbox. Check the selected name before confirming either command.

- **Delete Content** clears the contents while keeping the sandbox definition for reuse.
- **Remove Sandbox** removes the definition and can also delete the remaining contents. It is not the same as **Remove Group**.

If an action is blocked, check [deletion and removal protection](../Content/NeverDelete.md). See [Sandbox Deletion and Removal Lifecycle](../Content/SandboxRemoval.md) for automatic cleanup and snapshots.

For Sandboxie Control (Classic), see [Sandbox Menu](../Content/SandboxMenu.md).
