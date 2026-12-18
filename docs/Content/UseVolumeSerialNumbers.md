# Use Volume Serial Numbers

<div id="usevolumeserialnumbers"></div>

`UseVolumeSerialNumbers` distinguishes different volumes that use the same letter by adding the filesystem serial to the sandbox's drive folder. This option was introduced in 0.8.0 / 5.50.0.

## Syntax

```ini
UseVolumeSerialNumbers=(y|n)
```

This is a box-wide switch, off by default. Set it before starting sandboxed programs. Sandboxie reads it when initializing file handling.

## Usage

```ini
[DefaultBox]
UseVolumeSerialNumbers=y
```

A known drive letter is followed by the Windows filesystem volume serial when one can be read: `drive\C` becomes, for example, `drive\C~1234-ABCD`. The letter remains part of the name; if the serial is unavailable or zero, no suffix is added. This helps distinguish removable volumes that reuse a letter, but is not a guarantee against every collision or a security boundary. It does not use a physical disk's firmware serial, hide disk identity, or change the `share` layout.

> [!WARNING]
> Use an empty sandbox. Changing the layout does not move existing files. Restart affected processes so they agree on the layout.

See [Sandbox Roots and Volume Layout](SandboxRootsVolumeLayout.md).
