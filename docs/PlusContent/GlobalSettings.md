# Global Settings

Open **Options > Global Settings** in Sandboxie Manager (SandMan). Use this window to change how the manager works or to configure features shared by multiple sandboxes. For a rule that should apply to just one sandbox, open that sandbox's **Sandbox Options** instead.

## Choose where to make a change

The window name does not mean that every option is a rule in the `[GlobalSettings]` section of Sandboxie.ini. For example, a change to the manager's appearance affects what you see, while a global [RunCommand](../Content/RunCommand.md) entry adds a command to every sandbox's Run menu.

| I want to... | Where to look |
| --- | --- |
| Change the manager language or show disk usage for each sandbox | **General Config > General Options** |
| Control message popups and file migration notifications | **General Config > Notifications** |
| Start the manager automatically, add Explorer commands or change the tray and Run menus | [Shell Integration](ShellIntegration.md) |
| Change the theme, list appearance or layout of Sandbox Options | [User Interface](UserInterface.md) |
| Choose where sandbox contents are stored | [Sandbox storage locations](SandboxStorageLocations.md) |
| Configure templates for installed programs | [Software compatibility](SoftwareCompatibility.md) |
| Choose how Sandboxie checks for new versions | [Updates](Updates.md) |
| Install or remove optional components | [Add-ons Manager](AddOnsManager.md) |

## Keep messages available without popups

Under **General Config > Notifications**, use **Add Entry** to hide popups for a particular [SBIE message](../Content/SBIEMessages.md). Enter its message ID and, if needed, text to narrow the match. Use **Delete Entry** to remove the filter later.

To stop all SBIE message popups instead, select **Disable SBIE messages popups (they will still be logged to the Messages tab)**. Select **Apply** to save the change. When troubleshooting, check the Messages tab even if no popup appeared.
