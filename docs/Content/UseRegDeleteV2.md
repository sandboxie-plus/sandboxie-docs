# Use Reg Delete V2

<div id="useregdeletev2"></div>

`UseRegDeleteV2` selects how Sandboxie tracks deletion and relocation of registry keys and values. Version 2 was introduced in 1.1.0 / 5.56.0.

## Syntax

```ini
UseRegDeleteV2=(y|n)
```

Set `y` for V2 or `n` for V1. A box can override `[GlobalSettings]`. Without an effective value, the registry uses V1. SandMan's New Box Wizard initially selects V2 for both subsystems, but can remember a different choice.

## Usage

```ini
[DefaultBox]
UseRegDeleteV2=y
UseFileDeleteV2=y
```

This selects V2 for both subsystems. The registry choice is independent of [`UseFileDeleteV2`](UseFileDeleteV2.md), although SandMan changes both together.

For the registry, `RegPaths.dat` records deletion state for **both keys and values**, as well as key relocation mappings. Registry V2 provides the relocation handling used by Sandboxie's supported sandboxed `NtRenameKey` path.

V1 instead marks deleted keys by their last-write time and deleted values by a special type. Direct registry access rules can still allow writes to host keys.

> [!WARNING]
> Change the scheme only in an empty sandbox and restart its programs. Switching the setting does not convert existing data. Do not edit or remove `RegPaths.dat` to reset individual deletions.

See [Virtualization Scheme V1 and V2](Delete-V2.md).
