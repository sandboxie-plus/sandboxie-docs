# DLL Skip Hook

<div id="dllskiphook"></div>

`DllSkipHook` skips the Sandboxie initialization callback for a known DLL. It was introduced in 0.9.1 / 5.51.1.

## Syntax

```ini
DllSkipHook=<dll-name>
```

Repeat the key for each exact DLL basename. With no matching entry the normal callback remains eligible.

## Usage

```ini
[DefaultBox]
DllSkipHook=ws2_32.dll
```

The Proxifier compatibility template uses this entry.

At SbieDll loader initialization, each value is compared case-insensitively with the exact DLL basenames in Sandboxie's known module-initializer table. A match skips that module's Sandboxie-specific initialization callback when the DLL is loaded. It does **not** prevent Windows from loading the DLL. Other, separate tracing or hook paths are not universally disabled by this setting.

An unknown name, a full path, or a wildcard pattern does not match that table and has no effect. There is no executable-selector, process-group, or negation parser for these values. Unlike [Skip Hook](SkipHook.md) and [Function Skip Hook](FuncSkipHook.md), this option selects known module callbacks rather than individual hook identifiers or exported functions.

`NoParallelLoading` and `DllSkipHook` address different problems: the former changes loader concurrency for a process, while the latter skips a selected Sandboxie callback for a known module. Neither is a general DLL-blocking or sandbox-disable mechanism.

Reload the configuration and restart affected programs. Existing hooks and loader state are not rebuilt.

See [Hook and Loader Compatibility](HookAndLoaderCompatibility.md).
