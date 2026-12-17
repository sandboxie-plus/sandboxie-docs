# Advanced Loader and SxS Compatibility

These advanced settings address specific process-creation, Side-by-Side (SxS) activation-context, early DLL-loading, and Windows-version compatibility problems. They are troubleshooting controls, not general security improvements or a way to reproduce a different Windows installation.

| Setting | Current scope |
| --- | --- |
| [PreferExternalManifest](PreferExternalManifest.md) | Selects Sandboxie's dummy-manifest workaround by the **child executable** being created. |
| [ExternalManifestHack](ExternalManifestHack.md) | Selects that workaround by the **sandboxed parent** creating the child. |
| [DisableBoxedWinSxS](DisableBoxedWinSxS.md) | Uses an alternate activation-context path instead of Sandboxie's boxed SxS service for matching processes. |
| [DelayLoadDll](DelayLoadDll.md) | Makes a named DLL unavailable during early process initialization and records its path. |
| [OverrideOsBuild](OverrideOsBuild.md) | Changes results from selected version-query APIs in a sandboxed process. |

## Manifest compatibility during process creation

Sandboxie checks [ExternalManifestHack](ExternalManifestHack.md) against the parent first. If that does not enable the workaround, it checks [PreferExternalManifest](PreferExternalManifest.md) against the child. Neither changes the original manifest or enables general preference for external manifests.

## `DisableBoxedWinSxS`

[DisableBoxedWinSxS](DisableBoxedWinSxS.md) uses the system activation-context path instead of the boxed SxS service.

## `DelayLoadDll`

[DelayLoadDll](DelayLoadDll.md) hides a named DLL during early process initialization and records its path.

## `OverrideOsBuild`

[OverrideOsBuild](OverrideOsBuild.md) changes the Windows build reported by selected version APIs.

## SandMan configuration

The box-wide `PreferExternalManifest` checkbox is under **Sandbox Options > Various Options > Compatibility**, labeled **Force usage of custom dummy Manifest files (legacy behaviour)**. It is unchecked by default.

Executable-qualified `PreferExternalManifest` entries and general or executable-qualified `ExternalManifestHack` entries are available in **Sandbox Options > Advanced Options > Miscellaneous** through the advanced **Add Option** editor. `ExternalManifestHack` has no dedicated checkbox. That editor can show entries inherited from templates separately.

The current SandMan special-options list has no dedicated controls for `DisableBoxedWinSxS`, `DelayLoadDll`, or `OverrideOsBuild`; configure them in [Sandboxie Ini](SandboxieIni.md) or through an applicable compatibility template. A template's presence does not mean the setting applies unless that template is enabled.

## Applying changes

The manifest workaround is queried during child-process creation. After a configuration reload, a running sandboxed parent can use changed `PreferExternalManifest` or `ExternalManifestHack` rules for later children; an already created child is unaffected.

The `DisableBoxedWinSxS` alternate-path decision is made during SbieDll initialization. Restart affected sandboxed processes after changing it. For a box-wide change that controls the boxed RpcSs SxS thread, recreate the sandbox process tree so RpcSs starts with the new value.

`DelayLoadDll` is checked by the driver only on qualifying DLL opens before SbieDll initialization, so changes chiefly matter to newly starting processes. `OverrideOsBuild` installs its hooks during process initialization; restart affected processes after changing it. Neither setting retroactively changes an already loaded DLL or an already initialized process.

## Version history

The legacy workaround became opt-in in 0.4.5 / 5.44.1. The 1.1.1 / 5.56.1 release addressed Edge compatibility after KB5014019. The catalog dates `ExternalManifestHack` to 1.1.2; it does not establish when `DisableBoxedWinSxS` or `DelayLoadDll` first shipped.

## Related pages

- [Sandboxie Ini](SandboxieIni.md)
- [RPC Compatibility](RpcCompatibility.md)
- [Code Injection](CodeInjection.md)
