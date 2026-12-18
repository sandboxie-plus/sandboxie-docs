# Disable Boxed WinSxS

<div id="disableboxedwinsxs"></div>

`DisableBoxedWinSxS` uses the system activation-context path instead of the boxed SxS service.

## Syntax

```ini
DisableBoxedWinSxS=(y|n)
DisableBoxedWinSxS=<program>,(y|n)
```

The default is `n`. Only the DLL lookup supports a program name.

## Usage

```ini
[DefaultBox]
DisableBoxedWinSxS=explorer.exe,y
```

Sandboxie's normal `CreateActCtxW` handling can ask its boxed RpcSs SxS service to generate activation-context data. `DisableBoxedWinSxS=y` is a compatibility alternative to that route, **not** a switch that turns off WinSxS assemblies. For matching processes, SbieDll instead calls the system `CreateActCtxW` path, translating a sandboxed source-file path when needed.

The SbieDll choice is image-aware, even though the setting metadata describes only a box-wide boolean. Shipped ARM64 compatibility templates use executable-qualified values. The alternate path is also selected automatically inside SandboxieRpcSs itself and for processes with an AppContainer token.

There is a second consumer in boxed RpcSs. At startup it reads an ordinary effective boolean for `DisableBoxedWinSxS`; a box-wide `y` prevents its `RPCSS_SXS` service thread from initializing. This lookup does **not** perform the same executable-name matching as SbieDll. A process-qualified entry should therefore be understood as selecting the alternate path for matching processes, not as a reliable way to disable the boxed SxS service for the entire box.

The `DisableBoxedWinSxS` alternate-path decision is made during SbieDll initialization. Restart affected sandboxed processes after changing it. For a box-wide change that controls the boxed RpcSs SxS thread, recreate the sandbox process tree so RpcSs starts with the new value.

See [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md).
