# Force Disable Seconds

`ForceDisableSeconds` sets how long Sandboxie pauses forced-program and forced-folder rules. It is a global setting in [Sandboxie.ini](SandboxieIni.md). It does not pause programs that are already running.

## Syntax

```ini
ForceDisableSeconds=<seconds>
```

A positive number specifies the pause duration. If the setting is absent, the driver uses **10 seconds**. An explicit `ForceDisableSeconds=0` prevents the pause from taking effect while that value remains configured.

## Configuration

In Sandboxie Plus, choose **Options > Pause Forcing Programs**. In Vintage View, use **File > Pause Forcing Programs**.

- The dialog initially suggests the configured duration, or **60 seconds** if no value is set. This is a suggested value, not the driver's default.
- Confirming a positive duration saves it as the global setting and requests a pause.
- Entering **0** in the dialog requests a pause without changing the saved duration. It does **not** write `ForceDisableSeconds=0`.
- The [System Tray Menu](../PlusContent/SystemTray.md) requests a pause without asking for a new duration.

In [Sandboxie Control](SandboxieControl.md), use [File > Disable Forced Programs](FileMenu.md#disable-forced-programs) or the [Tray Icon Menu](TrayIconMenu.md).

## Usage

```ini
[GlobalSettings]
ForceDisableSeconds=25
```

This sets the pause duration to 25 seconds. Saving the value does not start a pause.

During a pause, a program that would normally be forced into a sandbox may start outside it. Sandboxie can report [SBIE1301](SBIE1301.md) for such a launch. See [ForceDisableAdminOnly](ForceDisableAdminOnly.md) to restrict who can request a pause.
