# Delay Load DLL

<div id="delayloaddll"></div>

`DelayLoadDll` hides a named DLL during early process initialization and records its path.

## Syntax

```ini
DelayLoadDll=<dll-name>
```

Enter an exact DLL basename. Matching ignores case but does not accept paths or wildcards. Repeat the key for additional names.

## Usage

```ini
[DefaultBox]
DelayLoadDll=guard64.dll
```

Before SbieDll has initialized in a newly starting process, a matching DLL open is made to appear as though the file does not exist. The driver records the DLL's full path in a per-process queue, and an API exists to retrieve queued paths. However, no current in-tree caller of that API, or other current in-tree path that completes the intended later DLL load, was found. Do not rely on `DelayLoadDll` as a guarantee that the DLL will subsequently be loaded. Existing compatibility templates still contain entries for products such as Comodo, ThreatFire, and Logitech Process Monitor; their presence does not establish that a later-load path remains active.

Restart the affected programs after reloading the configuration. Existing processes are not changed.

See [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md).
