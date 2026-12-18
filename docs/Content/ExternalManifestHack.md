# External Manifest Hack

<div id="externalmanifesthack"></div>

`ExternalManifestHack` selects the dummy-manifest workaround by the sandboxed parent creating a process.

## Syntax

```ini
ExternalManifestHack=(y|n)
ExternalManifestHack=<program>,(y|n)
```

Omit the program for a box-wide value. A matching parent rule set to `n` still lets Sandboxie check the child rule.

## Usage

```ini
[DefaultBox]
ExternalManifestHack=parent.exe,y
```

The workaround is off by default. Here the selector refers to the **already-running sandboxed parent** that creates the child, not to the child. If the parent matches an enabled `ExternalManifestHack` rule, the workaround is selected before the child-oriented [PreferExternalManifest](PreferExternalManifest.md) check. Therefore these two executable-qualified settings are not interchangeable. The parent-oriented option was added for an Edge compatibility case following Windows 11 KB5014019; the old Edge template entries are currently commented out and should not be treated as active defaults.

The current image-aware lookup also accepts wildcard patterns and configured process groups. Use executable-qualified rules only for applications that need the workaround; a specific matching value can take precedence over a general value.

The workaround can substitute an `asInvoker` manifest and minimal configuration or empty files during child creation. It does not edit the original manifest. After reloading the configuration, the change affects subsequent launches only.

In SandMan, use **Sandbox Options > Advanced Options > Miscellaneous > Add Option**. There is no dedicated checkbox.

See [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md).
