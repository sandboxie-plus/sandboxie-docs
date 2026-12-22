# Add-Ons Manager

Open **Global Settings > Add-Ons Manager > Optional Add-Ons** to install or remove components for Sandboxie-Plus. For example, if you need RAM disks or disk images, you can install the ImDisk driver here. Some installations require administrator privileges.

## Install or update an add-on

1. If the list is empty or a component is missing, click **update add-on list now** if the link is available. Wait for the list to refresh.
2. Select the component and read its **Description**. Check **Status** and **Version** before installing. **Update Available** means the installed version differs from the one in the list.[^1]
3. Click **Install** and confirm the download and installation. The operation starts without waiting for you to click **Apply**.
4. When the list refreshes, check for **Installed** in the **Status** column.

If SandMan reports that an add-on is unavailable for your platform, refreshing the list does not make the component compatible.

To refresh the catalog automatically, select **Keep add-on list up to date** in the [Sandboxie Updater](Updates.md). This updates the list, not the installed components.

## Configure ImDisk

To create a RAM disk, open **Add-On Configuration**, select **Enable Ram Disk creation**, and review the **RAM Limit** in kilobytes. You can also assign a drive letter. Click **Apply**.

Settings marked as taking effect on disk creation do not change a mounted RAM disk. Save any files you need elsewhere before unmounting it.

## Remove an add-on

Select the installed component under **Optional Add-Ons**, click **Remove** and confirm. After the list refreshes, check that the component is no longer marked as installed. Its name may still appear because the list also shows components available to install. SandMan does not allow removal of mandatory components.

[^1]: [How SandMan compares installed and catalog versions](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/AddonManager.cpp#L59-L97)
