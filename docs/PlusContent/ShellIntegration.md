# Shell Integration

Open **Options > Global Settings > Shell Integration** in Sandboxie Manager. Choose **Windows Shell** for startup and File Explorer commands, **System Tray** for window behavior, or **Run Menu** for shortcuts shared by all sandboxes.

## Choose when the manager starts

Under **Windows Shell**, the two startup options work independently:

- **Start UI with Windows** starts the manager when you sign in.
- **Start UI when a sandboxed process is started** lets Sandboxie start the manager on demand. To use this option instead of starting at every sign-in, clear the first option and fully check the second.

Select **Apply**. If the second option is unavailable, check that SandMan is connected to the Sandboxie service. A partially checked box means automatic startup is enabled but the configured agent does not start with `SandMan.exe`. Leaving it partially checked preserves that choice.[^1]

The second option uses two per-user Sandboxie.ini settings. Fully checking it sets `SbieCtrl_EnableAutoStart` to `y` and `SbieCtrl_AutoStartAgent` to `SandMan.exe -autorun`. Clearing it sets `SbieCtrl_EnableAutoStart` to `n` without deleting the agent command. The service checks whether a manager is already registered for the session before starting one.[^2]

## Add a File Explorer command

Select **Add 'Run Sandboxed' to the explorer context menu** under **Windows Shell**, then select **Apply**. Right-click a program in File Explorer and look for **Run Sandboxed**. This gives you a choice at launch, not a rule that forces every launch into a sandbox. Clear the option and apply the change to remove the command.

## Keep the manager in the tray

Under **System Tray**, make sure the tray icon is visible and set **On main window close** to **Close to Tray**. Select **Apply**, then close the main window and reopen it from the tray. **Minimize to tray** controls the minimize button separately.

See [System Tray Menu](SystemTray.md) to pin sandboxes, filter the list or change the icon's click behavior.

## Add a command for all sandboxes

Under **Run Menu**, select **Add program**, choose the program and check its name and command line. Select **Apply**, then open a sandbox's Run menu to check the entry. To undo the change, select the entry in the global editor and choose **Remove**, then apply again. For an entry specific to one sandbox, use the [RunCommand](../Content/RunCommand.md) instructions instead.

Return to [Global Settings](GlobalSettings.md).

[^1]: [SandMan reads the startup options](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L1405-L1418) and [saves the selected state](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2090-L2098).
[^2]: [Service startup checks](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/Sandboxie/core/svc/sbieiniserver.cpp#L1561-L1618) and [agent selection](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/Sandboxie/core/svc/sbieiniserver.cpp#L1695-L1715).
