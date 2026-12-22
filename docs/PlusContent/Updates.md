# Sandboxie Updater

Use **Help > Check for Updates** to check once. To choose which releases SandMan looks for and what it does when one is available, open **Global Settings > Support & Updates > Sandboxie Updater**.

## Choose a channel and schedule

1. Select **Check periodically for new Sandboxie-Plus versions** and set **Update Check Interval**. For example, choose **Every Week** for weekly checks.
2. Choose **Stable** for regular releases, **Preview** to try GitHub pre-releases, or **Insider** for early access to selected features and fixes. Insider requires a [supporter certificate](supporter-certificate.md) with Insider access.
3. Set the action separately for **Incremental Updates** (hotpatches, compatibility templates and translations for the installed version) and **Full Upgrades** (a new installer from the selected channel).
4. Click **Apply** to save your choices.

On Stable without an active, unexpired supporter certificate, SandMan sets incremental updates to **Ignore** and disables automatic downloads and installation for full upgrades. You can still choose **Notify** for full upgrades.[^1]

## Decide when to install

- **Notify** lets you decide whether to download.
- **Download & Notify** downloads the files but leaves the decision to install to you.
- **Download & Install** lets SandMan install automatically. If installation is pending, SandMan waits for the computer to be idle and all sandboxed programs to exit.[^2]
- **Ignore** skips incremental updates during periodic checks. It is not a full upgrade option.

To stop periodic version checks, clear **Check periodically for new Sandboxie-Plus versions**. Review **Keep Troubleshooting scripts up to date** and **Keep add-on list up to date** separately. Refreshing the list does not install [optional add-ons](AddOnsManager.md).

## Check and install now

Choose **Help > Check for Updates**. SandMan reports if there is nothing new. If it offers a download, review the version and confirm whether to download it.

> [!WARNING]
> Save your work and close sandboxed programs before confirming installation. Applying an update or starting the installer can terminate programs still running in any sandbox.

After installation, reopen SandMan and check the version under **Support & Updates**.

[^1]: [Channel and certificate restrictions in SandMan](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L1960-L2000)
[^2]: [Conditions for applying pending updates](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/OnlineUpdater.cpp#L554-L568)
