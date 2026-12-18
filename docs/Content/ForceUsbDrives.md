# Force USB Drives

<div id="forceusbdrives"></div>

`ForceUsbDrives` tells SandMan to maintain forced folders for USB storage. This global option is off by default. Introduced in 1.12.0 / 5.67.0.

## Syntax

```ini
ForceUsbDrives=(y|n)
```

Set `y` in `[GlobalSettings]` to include mount points of volumes backed by at least one `USBSTOR` disk. SandMan must be running with an active [Support Certificate](../PlusContent/supporter-certificate.md) to update the list.

## Usage

```ini
[GlobalSettings]
ForceUsbDrives=y
UsbSandbox=USB_Box
```

SandMan refreshes the direct [`ForceFolder`](ForceFolder.md) list in the box named by [`UsbSandbox`](UsbSandbox.md) when it updates drive information. Programs launched from those locations are subject to forcing. Merely accessing a USB file does not sandbox a host application. Use [`DisabledForceVolume`](DisabledForceVolume.md) for exceptions.

> [!WARNING]
> A refresh replaces the box's direct forced-folder list, including unrelated manual entries. Setting `n` or losing the certificate stops refreshes without clearing earlier rules. Review stale entries manually.

See [USB Drive Sandboxing](../PlusContent/USBSandboxing.md).
