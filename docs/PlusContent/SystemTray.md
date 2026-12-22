# System Tray Menu

Right-click the Sandboxie Plus icon in the Windows notification area to work with a sandbox without opening the [SandMan main window](SandMan.md). Choose **Show/Hide** to bring the window back or hide it.

## Show the icon and choose a click action

Open **Options > Global Settings > Shell Integration > System Tray**. In Vintage View, start with **Configure > Global Settings**.

1. Choose **Show Plus icon** or **Show Classic icon**. The Classic icon changes the picture, not the manager. **Don't show any icon** removes this way of opening the menu.
2. By default, double-click the icon to show or hide SandMan. Select **Open/Close from/to tray with a single click** if you prefer one click.
3. Choose **Apply** and check the notification area, including the hidden icons.

To keep SandMan available when you close its main window, see [Shell Integration](ShellIntegration.md). Hiding the window is different from choosing **Exit**.

## Choose which sandboxes appear

On the **System Tray** page, choose a list filter:

| Filter | Sandboxes shown |
| --- | --- |
| All Boxes | All enabled sandboxes |
| Active + Pinned | Active sandboxes and those you pinned |
| Pinned Only | Only sandboxes you pinned |

To keep a frequently used sandbox available when it is idle, open [Sandbox Options](SandboxOptions.md) and go to **General Options > Box Options**. Select **Always show this sandbox in the systray list (Pinned)** and apply the change. Reopen the tray menu to check the result. [Pinning](../Content/PinToTray.md) does not enable a disabled sandbox.

## Work with one sandbox

In the normal menu, point to a sandbox name to open its commands. If **Use Compact Box List** is selected, right-click a sandbox in the tree instead. Enable **Show search box in tray menu** to find a box by name in a long list.

Use the selected sandbox's menu to run a program, [browse its files](FileBrowser.md) or [recover a document](FileRecovery.md). In the compact list, double-clicking a sandbox uses its configured [double-click action](../Content/DblClickAction.md). Hold **Ctrl** while double-clicking the sandbox to open its options instead.

## Distinguish one sandbox from all sandboxes

Use a sandbox's own menu to stop programs in that box. **Terminate All Processes** on the main tray menu affects sandboxed programs across boxes. Save your work and close applications normally whenever possible.

**Pause Forcing Programs** affects automatic placement of newly launched programs. It is not a way to pause a program that is already running in a sandbox.

For Sandboxie Control (Classic), see [Tray Icon Menu](../Content/TrayIconMenu.md).
