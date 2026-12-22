# Sandbox Storage Locations

In SandMan, open **Options > Global Settings > Advanced Config**. Use **Sandboxie Config** to choose the default sandbox and storage locations. Use **Sandboxie.ini** to load sandbox definitions from external files.

## Choose the default sandbox

On **Sandboxie Config**, select an existing sandbox under **Default sandbox** and click **Apply**. This changes the [default selection](../Content/DefaultBox.md) when no other sandbox is specified. It does not change where any sandbox stores its files.

## Change where Sandboxie looks for sandbox data

> [!WARNING]
> Changing the file system root does not move existing content. A sandbox that uses the new location may appear empty. Record the original path before changing it so you can restore it if necessary.[^1]

1. On **Sandboxie Config**, find **Sandbox file system root**. Change the drive or parent folder, keeping `%USER%` and `%SANDBOX%` in the path to separate users and sandboxes.
2. Leave the registry and IPC roots unchanged if you only want to change the storage drive. These are names in Windows object namespaces, not folders on that drive.
3. Click **Apply** and review the confirmation. Check the sandbox folder before using the sandbox again. If files are missing, restore the original root and check the old location before creating new content.

The global paths apply to sandboxes that inherit them. If one sandbox still uses a different location, check its own settings. For path formats, see [FileRootPath](../Content/FileRootPath.md), [KeyRootPath](../Content/KeyRootPath.md) and [IpcRootPath](../Content/IpcRootPath.md).

## Load a portable sandbox configuration

On **Sandboxie.ini**, choose how to populate the **Import Path** list:

- **Add Portable Box** selects an existing INI file.
- **Create Portable Box** writes a new INI file with an enabled sandbox named after the file. For example, `Test Box.ini` creates a section named `Test_Box`. Choose an unused filename.
- **Add Portable Root** adds a folder to search for portable configurations. Choose a dedicated folder rather than a folder shared with unrelated files.

Click **Apply** to save the [ImportBox](../Content/ImportBox.md) entries. To stop importing from a path, select it, click **Remove Entry** and apply the change. Removing the entry does not delete the external file.[^2]

> [!IMPORTANT]
> [Configuration protection](../Content/ConfigurationProtection.md) for Sandboxie.ini does not protect the external configuration files. Use files and folders that only trusted users can modify.

[^1]: [SandMan's file root change confirmation](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2467-L2492).
[^2]: [Portable box and folder actions](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2772-L2832).
