# Alert Start Run Access Denied

<div id="alertstartrunaccessdenied"></div>

`AlertStartRunAccessDenied` reports [SBIE1308](SBIE1308.md) when the global program-alert policy blocks a start.

## Syntax

```ini
AlertStartRunAccessDenied=y|n
```

The default is `y`. The driver checks this global switch when [StartRunAlertDenied](StartRunAlertDenied.md) blocks an alert-list match. Box Start/Run denials use [NotifyStartRunAccessDenied](NotifyStartRunAccessDenied.md) independently.

## Usage

```ini
[GlobalSettings]
AlertStartRunAccessDenied=n
```

Global alert-list denials remain in effect but no longer issue SBIE1308 through this path.

See also: [Notification Settings](NotificationSettings.md).
