# Sandboxie All Group

<div id="sandboxieallgroup"></div>

`SandboxieAllGroup` adds the shared `Sandboxie\All Sandboxes` SID as an enabled group when Sandboxie builds a normal restricted token. It was introduced in 1.14.1 / 5.69.1.

## Syntax

```ini
SandboxieAllGroup=(y|n)
```

The switch applies to the whole box, not individual images.

## Usage

```ini
[DefaultBox]
SandboxieAllGroup=n
UseCreateToken=y
```

The example keeps modern token construction but omits the shared group. Windows access rules for that group no longer apply through this membership. This is not the per-box token user chosen by [SandboxieLogon](SandboxieLogon.md).

The default `y` also selects modern construction independently of [UseCreateToken](UseCreateToken.md). The [ReplicateToken](ReplicateToken.md) branch skips the normal group addition. Restart sandboxed processes after a change.

## Version history

- **Changed in 1.17.0 / 5.72.0:** The shared group became enabled by default.

See [Advanced Token Settings](AdvancedTokenSettings.md).
