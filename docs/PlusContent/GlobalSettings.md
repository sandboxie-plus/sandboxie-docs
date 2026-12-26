# Global Settings

Open **Options > Global Settings** in Sandboxie Manager (SandMan). Use this window to change how the manager works or to configure features shared by multiple sandboxes. For a rule that should apply to just one sandbox, open that sandbox's **Sandbox Options** instead.

## Choose where to make a change

The window name does not mean that every option is a rule in the `[GlobalSettings]` section of Sandboxie.ini. For example, a change to the manager's appearance affects what you see, while a global [RunCommand](../Content/RunCommand.md) entry adds a command to every sandbox's Run menu.

| I want to... | Where to look |
| --- | --- |
| Change the manager language or show disk usage for each sandbox | **General Config > General Options** |
| Set up the [offline documentation browser](OfflineDocumentation.md) | **General Config > Documentation** |
| Control message popups and file migration notifications | **General Config > Notifications** |
| Start the manager automatically, add Explorer commands or change the tray and Run menus | [Shell Integration](ShellIntegration.md) |
| Change the theme, list appearance or layout of Sandbox Options | [User Interface](UserInterface.md) |
| Choose where sandbox contents are stored | [Sandbox storage locations](SandboxStorageLocations.md) |
| Configure templates for installed programs | [Software compatibility](SoftwareCompatibility.md) |
| Choose how Sandboxie checks for new versions | [Updates](Updates.md) |
| Install or remove optional components | [Add-ons Manager](AddOnsManager.md) |

## Choose which notifications to show {#notifications}

Under **General Config > Notifications**, you can suppress popups during games or presentations, show progress when large files are copied into a sandbox and show recoverable files as notifications. Select **Apply** to save your choices. To change which files qualify for recovery, open [File Recovery](FileRecovery.md) in that sandbox's options.

## Keep messages available without popups

Under **General Config > Notifications**, use **Add Entry** to hide popups for a particular [SBIE message](../Content/SBIEMessages.md). Enter its message ID and, if needed, text to narrow the match. Use **Delete Entry** to remove the filter later.

To stop all SBIE message popups instead, select **Disable SBIE messages popups (they will still be logged to the Messages tab)**. Select **Apply** to save the change. When troubleshooting, check the Messages tab even if no popup appeared.

## Set sandbox defaults and shared features {#sandboxie-config}

Open **Advanced Config > Sandboxie Config** and choose **Default sandbox** to change the [default selection](../Content/DefaultBox.md) for launches that use it. To change where sandboxes store files, see [Sandbox storage locations](SandboxStorageLocations.md).

Review **Sandboxing features** separately. For example, the [Windows Filtering Platform option](../Content/NetworkEnableWFP.md) controls network filtering across sandboxes. To choose which programs in one sandbox can connect, open that sandbox's [Process Restrictions](ProcessRestrictions.md).
