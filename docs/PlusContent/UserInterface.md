# User Interface

Open **Options > Global Settings > Interface Config > User Interface** to change how Sandboxie Manager displays sandboxes and processes. These options change the manager, not the appearance of programs running inside a sandbox.

## Make lists easier to read

1. Select **Use Dark Theme** for a darker interface or **Alternate row background in lists** to help follow a row across columns.
2. To distinguish sandboxes by color, select **Make Box Icons match the Border Color**. To enlarge the icons, fully check **Use large icons in box list**.
3. Select **Apply** and inspect the sandbox list. If you chose alternating rows, compare adjacent entries in the message log.

**Hide Sandboxie's own processes from the task list** filters what the manager displays. Clear it when you need to see those processes. Hiding them does not terminate them.

## Choose a tree or tabs for Sandbox Options

Find **Use a Page Tree in the Box Options instead of Nested Tabs**. Fully check it for a tree of pages or clear it for nested tabs. Select **OK**, then open **Sandbox Options** for a sandbox to check the layout.

For options marked with an asterisk, a partially checked box lets the current view mode decide. Return the option to this state if you want it to follow the view mode instead of keeping a fixed preference.

## Choose fonts and an editor {#interface-options}

Open **Interface Config > Interface Options**. Change **UI Font** or **Font Scaling** if text throughout SandMan is hard to read. To change only the text you edit in the built-in INI editor, choose **Ini Editor Font**. Use **External Ini Editor** to specify a separate editor.

Select **Apply**. Restart the manager for changes marked as requiring a restart.

## Choose a monitor for each window {#window-options}

Under **Interface Config > Window Options**, choose **Main** for the manager window and **Non-main** for other windows. You can override the second choice for **File Recovery**, **Notifications**, **Support Dialog** and **Documentation Browser**. For example, choose a second monitor for **Documentation Browser** to read help alongside the settings window. Apply the change and reopen the browser. Following settings or opening another article leaves an open browser in place.

If you sometimes disconnect a display, choose a **Fallback** monitor. With **Fallback** set to **Disabled**, each window uses its usual current-monitor behavior when its target is unavailable. Select **Apply** and reopen the window to check its placement.

## Find other display settings

- To change the manager language, open [Global Settings](GlobalSettings.md) and select **General Config > General Options > UI Language**.
- To change the tray icon or what happens when you close the window, see [Shell Integration](ShellIntegration.md).
- To revisit the initial choice of view mode, see [Setup Wizard: User Interface](setup-user-interface.md).
