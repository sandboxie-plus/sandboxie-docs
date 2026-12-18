# Use Volume Guid When No Letter

<div id="usevolumeguidwhennoletter"></div>

`UseVolumeGuidWhenNoLetter` selects a GUID-based sandbox folder for volumes without drive letters. This option was introduced in 1.13.1 / 5.68.1.

## Syntax

```ini
UseVolumeGuidWhenNoLetter=(y|n)
```

This is a box-wide switch, off by default. Set it before starting sandboxed programs. Sandboxie reads it when initializing file handling.

## Usage

```ini
[DefaultBox]
UseVolumeGuidWhenNoLetter=y
```

For a volume mounted in directories but not assigned a drive letter, the default layout uses the first mounted directory as the box location for that volume and maps its other mount points there. With `y`, Sandboxie can instead use a folder of the form `drive\{volume-guid}` and map the mounted directories to it. A normal drive-letter mapping still takes precedence; the GUID setting is not a new layout for all drives. Its result depends on the volume and mount points Windows exposes.

> [!WARNING]
> Use an empty sandbox. Changing the layout does not move existing files. Restart affected processes so they agree on the layout.

See [Sandbox Roots and Volume Layout](SandboxRootsVolumeLayout.md).
