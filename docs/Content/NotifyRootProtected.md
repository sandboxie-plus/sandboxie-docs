# Notify Root Protected

<div id="notifyrootprotected"></div>

`NotifyRootProtected` reports [SBIE1317](SBIE1317.md) when Sandboxie denies another process or box access to a protected sandbox root.

## Syntax

```ini
NotifyRootProtected=y|n
```

The default is `n`. The driver reads this global setting at the denial. It does not enable root protection or report access to process objects. The SandMan box protection checkbox only writes [NotifyBoxProtected](NotifyBoxProtected.md), so configure this separately.

## Usage

```ini
[GlobalSettings]
NotifyRootProtected=y
```

A subsequent protected-root denial can generate SBIE1317. Access remains denied whether this message is enabled or not.

See also: [Notification Settings](NotificationSettings.md).
