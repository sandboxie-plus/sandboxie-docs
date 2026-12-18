# Disabled Force Volume

<div id="disabledforcevolume"></div>

`DisabledForceVolume` excludes one volume from SandMan's automatic USB forced folders. This is a repeatable global setting. Introduced in 1.12.0 / 5.67.0.

## Syntax

```ini
DisabledForceVolume=<volume-serial>
```

Each value is the Windows volume serial number formatted by SandMan as `XXXX-XXXX` in uppercase hexadecimal. It is not a drive letter, volume GUID path, USB hardware ID, or physical drive firmware serial number.

Because an exclusion follows the Windows volume serial, changing a drive letter normally does not invalidate it. Reformatting or recreating the filesystem can change that serial, so the stored exclusion might no longer match. No volumes are excluded by this list by default.

## Usage

```ini
[GlobalSettings]
DisabledForceVolume=1234-ABCD
DisabledForceVolume=5678-EF90
```

When [`ForceUsbDrives`](ForceUsbDrives.md) is active, SandMan omits the mount points of both volumes on refresh. Clearing a volume's checkbox in USB Drive Sandboxing records its exclusion. This does not override separate manual or inherited forcing rules.

See [USB Drive Sandboxing](../PlusContent/USBSandboxing.md).
