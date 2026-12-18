# Use Alternate IPC Naming

<div id="usealternateipcnaming"></div>

`UseAlternateIpcNaming` gives redirected named kernel objects a sandbox-specific suffix instead of placing them in a separate NT directory-object namespace. This advanced Application Compartment option was introduced in 1.17.0 / 5.72.0.

## Syntax

```ini
UseAlternateIpcNaming=(y|n)
```

The default is `n`. With `y`, SbieDll derives the suffix from the sandbox IPC root, replacing backslashes with underscores. It skips the usual directory-object hooks. This does not rename every IPC mechanism and is not equivalent to disabling [`NtNamespaceIsolation`](NtNamespaceIsolation.md).

## Usage

```ini
[DefaultBox]
NoSecurityIsolation=y
UseAlternateIpcNaming=y
```

This example is for an existing [Application Compartment](../PlusContent/compartment-mode.md). Restart the sandboxed process tree so participants use consistent names.

> [!WARNING]
> In a standard isolated sandbox the driver can block access to the alternate names.[^1] Do not disable security isolation just to change object naming.

See [NT Namespace Isolation](NtNamespaceIsolation.md).

[^1]: [Application Compartment restriction](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L550-L551).
