# Block Software Updaters

<div id="blocksoftwareupdaters"></div>

`BlockSoftwareUpdaters` controls whether Sandboxie blocks matching updater launches by sandboxed programs. The setting catalog dates this switch to 0.5.5 / 5.46.4.

## Syntax

```ini
BlockSoftwareUpdaters=(y|n)
```

This box-wide gate defaults to `y`. The default template of the same name supplies [`SoftwareUpdater`](SoftwareUpdater.md) patterns independently of the gate.

## Usage

```ini
[DefaultBox]
BlockSoftwareUpdaters=n
```

This stops the updater check in DefaultBox without deleting inherited patterns. Other process restrictions still apply.

With `y`, Sandboxie skips the check when the launching executable is inside the sandbox or its real image path matches an open file rule. Otherwise a matching launch fails with `ERROR_ACCESS_DENIED` and the monitor reports **Blocked start of an updater**. This does not block every installer, download or update mechanism.

## Version history

The catalog records the following changes to the switch, not the template:[^1]

- **Removed in 1.0.11 / 5.55.11.**
- **Re-added in 1.14.4 / 5.69.4.**

See [Template Architecture](TemplateArchitecture.md).

[^1]: [Upstream setting catalog](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/install/SbieSettings.ini#L1234-L1244).
