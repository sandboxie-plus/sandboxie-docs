# Prefer External Manifest

<div id="preferexternalmanifest"></div>

`PreferExternalManifest` selects Sandboxie's dummy-manifest workaround by the child executable being created. It was introduced in 0.4.5 / 5.44.1.

## Syntax

```ini
PreferExternalManifest=(y|n)
PreferExternalManifest=<program>,(y|n)
```

Use a bare value for the box or a [program name prefix](ProgramNamePrefix.md) for the child.

## Usage

```ini
[DefaultBox]
PreferExternalManifest=legacyapp.exe,y
```

`PreferExternalManifest` is disabled by default. Despite its name, it does not simply tell Windows to prefer an application's own external `.manifest` file. When enabled for a child executable, Sandboxie can intercept opens of that child's manifest or configuration file during process creation and substitute files shipped with Sandboxie. It can also redirect relevant SxS registry access to Sandboxie's service-side compatibility key. The application's actual manifest is not edited.

When Sandboxie's process-creation path marks the child as `asInvoker`, for example when the application's manifest explicitly requests `asInvoker`, the substituted files are a small `asInvoker` manifest and a minimal configuration file. Otherwise Sandboxie substitutes an empty file so that Windows can still apply its UAC elevation heuristics. These substitutions are specific to the process-creation compatibility path, not a general replacement of all application manifests.

The optional executable selector refers to the **child being created**. A box-wide `PreferExternalManifest=y` enables the workaround generally; a more specific `legacyapp.exe,n` can turn it off for that child. Normal box, global, and enabled-template configuration lookup applies. An enabled [ExternalManifestHack](ExternalManifestHack.md) rule for the parent wins before this check.

The box-wide `PreferExternalManifest` checkbox is under **Sandbox Options > Various Options > Compatibility**, labeled **Force usage of custom dummy Manifest files (legacy behaviour)**. It is unchecked by default. Clearing it removes the box override. Use the advanced Add Option editor for individual programs. Changes apply to subsequent child launches after a configuration reload.

## Version history

- **Changed in 0.7.5 / 5.49.8:** Individual child executables can select the workaround.
- **Changed in 1.1.1 / 5.56.1:** Manifest handling was improved for compatibility.

See [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md).
