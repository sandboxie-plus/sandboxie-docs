# Notify Box Protected

<div id="notifyboxprotected"></div>

`NotifyBoxProtected` reports [SBIE1318](SBIE1318.md) when a host process is denied access to a protected sandboxed process.

## Syntax

```ini
NotifyBoxProtected=y|n
```

The default is `n`. Configure this on the protected box. The driver checks the setting at the time of the denial. The SandMan checkbox mentions both 1318 and 1317 but only writes this setting. For protected storage, see [NotifyRootProtected](NotifyRootProtected.md).

## Usage

```ini
[DefaultBox]
NotifyBoxProtected=y
```

A subsequent qualifying denial can generate SBIE1318 without changing the protection policy.

See also: [Notification Settings](NotificationSettings.md).
