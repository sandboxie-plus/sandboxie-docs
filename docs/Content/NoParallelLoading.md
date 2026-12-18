# No Parallel Loading

<div id="noparallelloading"></div>

`NoParallelLoading` sets the process loader thread count to zero for troubleshooting DLL initialization. It was introduced in 1.7.0 / 5.62.0.

## Syntax

```ini
NoParallelLoading=(y|n)
```

## Usage

```ini
[DefaultBox]
NoParallelLoading=y
```

`NoParallelLoading` is a box-wide Boolean option, disabled by default. During SbieDll loader initialization in a newly started sandboxed process, it sets that process's `LoaderThreads` parameter to `0`. This targets Windows loader parallel-loading behavior for debugging loader compatibility issues. It does not disable application multithreading or serialize all process activity.

Reload the configuration and restart affected programs. Existing hooks and loader state are not rebuilt.

See [Hook and Loader Compatibility](HookAndLoaderCompatibility.md).
