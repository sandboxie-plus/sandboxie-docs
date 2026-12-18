# Notify Image Load Denied

<div id="notifyimageloaddenied"></div>

`NotifyImageLoadDenied` reports [SBIE1305](SBIE1305.md) when [Protect Host Images](ProtectHostImages.md) blocks mapping a boxed executable image or DLL into a protected process.

## Syntax

```ini
NotifyImageLoadDenied=y|n
```

The default is `y`. The driver checks the option at the denied mapping. The SandMan image protection checkbox can override the global notification default for a box. This is not a general DLL load failure report.

## Usage

```ini
[DefaultBox]
NotifyImageLoadDenied=n
```

This silences SBIE1305 for the box. Image protection still blocks the mapping.

See also: [Notification Settings](NotificationSettings.md).
