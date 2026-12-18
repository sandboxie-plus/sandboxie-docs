# Notify MSI Installer

<div id="notifymsiinstaller"></div>

`NotifyMsiInstaller` reports [SBIE2194](SBIE2194.md) when an MSI installer starts without [MsiInstallerExemptions](MsiInstallerExemptions.md) enabled. Introduced in 1.15.2 / 5.70.2.

## Syntax

```ini
NotifyMsiInstaller=y|n
```

The default is `y`. The check runs during sandboxed installer startup. The separate open-COM failure path can report [SBIE2196](SBIE2196.md) and exit before this check. There is no dedicated SandMan checkbox.

## Usage

```ini
[DefaultBox]
NotifyMsiInstaller=n
```

This suppresses the warning on subsequent installer starts without granting any installer exemptions.

See also: [Notification Settings](NotificationSettings.md).
