# USB Sandbox

<div id="usbsandbox"></div>

`UsbSandbox` selects the target sandbox for SandMan's global USB drive rules. Introduced in 1.12.0 / 5.67.0.

## Syntax

```ini
UsbSandbox=<box-name>
```

Use a sandbox name in `[GlobalSettings]`. If omitted, SandMan uses `USB_Box`. This choice has no effect unless [`ForceUsbDrives`](ForceUsbDrives.md) is enabled and the certificate is active.

## Usage

```ini
[GlobalSettings]
ForceUsbDrives=y
UsbSandbox=USB_Box
```

If the designated sandbox does not exist, SandMan attempts to create it. A sandbox created by this operation is a normal sandbox, not a special USB security type. SandMan currently adds these settings to a sandbox that it creates successfully:

```ini
UseFileDeleteV2=y
UseRegDeleteV2=y
UseVolumeSerialNumbers=y
```

If creation fails, SandMan cannot update the missing sandbox's forced-folder rules. [`UseVolumeSerialNumbers`](UseVolumeSerialNumbers.md) controls how that sandbox stores paths and is separate from the volume serial numbers used for USB exclusions.

> [!WARNING]
> Choose a dedicated box. SandMan replaces its direct `ForceFolder` list on refresh. Changing the target does not remove generated rules from the former box.

See [USB Drive Sandboxing](../PlusContent/USBSandboxing.md).
