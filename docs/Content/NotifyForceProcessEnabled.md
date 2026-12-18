# Notify Force Process Enabled

<div id="notifyforceprocessenabled"></div>

`NotifyForceProcessEnabled` reports [SBIE1321](SBIE1321.md) when the driver selects a destination sandbox during force evaluation. Introduced in 1.15.3 / 5.70.3.

## Syntax

```ini
NotifyForceProcessEnabled=y|n
```

The default is `n`. The global check runs at process start and reports the image and destination sandbox. It does not confirm that application initialization succeeded. For skipped matches, see [NotifyForceProcessDisabled](NotifyForceProcessDisabled.md).

## Usage

```ini
[GlobalSettings]
NotifyForceProcessEnabled=y
```

Later forced assignments can generate a message. No force rules are added.

See also: [Notification Settings](NotificationSettings.md).
