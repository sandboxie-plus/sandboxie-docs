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

## Decide what happens to sandbox files {#file-options}

In **File Options**, check **Box Delete options** before enabling [automatic deletion](../Content/AutoDelete.md). Recover files you want to keep before closing the last sandboxed process. To keep changes between sessions, leave automatic deletion off.

Use **File Migration** to control copying existing files into the sandbox and **File Recovery** to choose which files to offer for copying out.

## Limit printing and clipboard access {#restrictions}

Under **General Options > Restrictions**, choose whether programs can use the print spooler or print to files outside the sandbox. If you select **Block read access to the clipboard**, test both copy and paste. The [clipboard restriction](../Content/OpenClipboard.md) also affects writes and clearing the clipboard.

## Review access to Windows services {#isolation}

Use **General Options > Isolation** to review exceptions for [Windows security and proxy services](../Content/SystemEndpoints.md) and [device management](../Content/OpenDevCMApi.md). Each exception relaxes a specific filter for the whole sandbox. If troubleshooting a compatibility problem, change only the relevant option and undo it if the problem persists.

## Limit administrative rights {#security-hardening}

Under **Security Hardening**, select **Drop rights from Administrators and Power Users groups** to [limit the rights available to programs](../Content/DropAdminRights.md). An installer that needs those rights may fail. If the option is checked and unavailable, check whether **Enable all security enhancements** already selects it.

## Check the isolation mode {#security-isolation}

Use **Security Isolation** to review process and desktop isolation. Selecting **Disable Security Isolation** switches to [Application Compartment mode](../Content/NoSecurityIsolation.md), which relaxes several protections for compatibility. If an application has a display problem, check the desktop options separately before changing the isolation mode for the entire sandbox.

## Review service privileges {#advanced-security}

Under **Advanced Security**, check **Do not start sandboxed services using a system token** before troubleshooting a service that needs elevated rights. Clearing it can let [sandboxed services run as SYSTEM](../Content/RunServicesAsSystem.md). Check which other services run in the same sandbox before making that change.

## Choose which programs may start {#start-restrictions}

In **Start Restrictions**, choose whether the list names the only programs allowed to start or the programs to block. Select **Add Program** for each entry. If you allow only selected programs, include any helpers they need. SandMan warns that programs installed inside the sandbox cannot start in this mode.

Select **Issue message 1308 when a program fails to start** to help identify blocked programs. Apply the rule and try starting the application again.

## Resolve overlapping access rules {#access-policies}

Under **Resource Access > Access Policies**, check **Privacy Mode** if a program cannot read a host folder. Privacy Mode limits access to files and registry keys and enables [rule specificity](../Content/UseRuleSpecificity.md). When several rules match, check which programs they name before comparing their paths.

## Control network shares and ports {#network-other}

Under **Network Options > Other Options**, use [network file and folder blocking](../Content/BlockNetworkFiles.md) to restrict access to shared folders. Review **Port Blocking** separately. For example, the DNS option blocks UDP port 53. To restrict a program's Internet access, use [Process Restrictions](ProcessRestrictions.md).

## Test a compatibility workaround {#compatibility}

Under **Various Options > Compatibility**, change one option at a time and restart the affected program. For example, check [Electron and Chromium detection](../Content/UseElectronDetection.md) if a program receives unexpected browser compatibility handling. Restore the previous choice if the change does not help.

## Manage DLLs and extensions {#dlls-extensions}

After installing an extension through the [Add-ons Manager](AddOnsManager.md), open **Dlls & Extensions** to enable it for this sandbox. Start a new instance of the program to try it.

If a host-installed program cannot load a DLL from the sandbox, check [Image Protection](../Content/ProtectHostImages.md). Enable message 1305 to help identify denied loads.

## Choose which processes programs can see {#processes}

Under **Advanced Options > Processes**, use **Add Process** to hide a particular host process from programs in this sandbox. Check the separate options for processes outside all sandboxes and [processes in other sandboxes](../Content/HideOtherBoxes.md). To undo a list entry, select it and choose **Remove**.

## Limit identifying information {#privacy}

Use **Advanced Options > Privacy** to choose which identifiers to hide, such as the [disk serial number](../Content/HideDiskSerialNumber.md) or network adapter MAC address. If a program stops recognizing the device, restore the previous setting and restart the program. For access to personal files, check **Resource Access > Access Policies** instead.

## Correct a template folder {#template-folders}

Open **App Templates > Template Folders** when an application stores its files in a different location from the one its template expects. Enter the actual folder. If SandMan names a missing file, choose the folder containing that file.

The override applies to **all sandboxes for your Windows user**. Clear the custom path and apply the change to return to the default.

## Use a screen reader {#accessibility}

Under **App Templates > Accessibility**, select **Screen Readers** if your screen reader cannot interact with a sandboxed program. Select **Apply**, restart the program and check whether the reader can follow its controls. The template opens additional communication paths, so enable it only in sandboxes that need it.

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
