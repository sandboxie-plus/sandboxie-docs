# Use File Delete V2

<div id="usefiledeletev2"></div>

`UseFileDeleteV2` selects how Sandboxie tracks deletion and relocation of files and folders. Version 2 was introduced in 1.1.0 / 5.56.0.

## Syntax

```ini
UseFileDeleteV2=(y|n)
```

Set `y` for V2 or `n` for V1. A box can override `[GlobalSettings]`. Without an effective value, the filesystem uses V1. SandMan's New Box Wizard initially selects V2 for both subsystems, but can remember a different choice.

## Usage

```ini
[DefaultBox]
UseFileDeleteV2=y
UseRegDeleteV2=y
```

This selects V2 for both subsystems. The filesystem choice is independent of [`UseRegDeleteV2`](UseRegDeleteV2.md), although SandMan changes both together.

For the filesystem, `FilePaths.dat` records deleted-path state and relocation mappings. A deletion can mark a path in this metadata, and path lookups can recognize a deleted parent. Relocation mappings help Sandboxie continue to present underlying host content at a renamed sandbox-visible location, notably when a host-backed folder is renamed inside the box. Not every rename needs such a mapping.

V1 instead marks sandbox-side placeholders with a special creation time. Direct file access rules can still allow writes to host files.

> [!WARNING]
> Change the scheme only in an empty sandbox and restart its programs. Switching the setting does not convert existing data. Do not edit or remove `FilePaths.dat` to reset individual deletions.

See [Virtualization Scheme V1 and V2](Delete-V2.md).
