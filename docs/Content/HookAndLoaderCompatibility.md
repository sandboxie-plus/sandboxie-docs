# Hook and Loader Compatibility

These advanced settings change selected Sandboxie hook or Windows loader initialization paths. They are intended for targeted compatibility troubleshooting, not as general switches to disable sandboxing. Skipping an interception path can also change the mediation or compatibility behavior that depends on it.

## Hooking layers

Sandboxie does not use one universal hook. The driver maintains information about selected native system calls; an injected low-level path can prepare syscall stubs in a newly started process. SbieDll separately installs Nt and Win32 API hooks, and its loader callbacks initialize hooks and workarounds for particular loaded modules. A setting that skips one of these paths does not necessarily skip the others.

## NoSysCallHooks

[NoSysCallHooks](NoSysCallHooks.md) skips low-level syscall-stub setup for new processes in the box.

## DisableWinNtHook

[DisableWinNtHook](DisableWinNtHook.md) omits selected NT calls from the global low-level hook map.

### How the two syscall settings differ

`NoSysCallHooks=y` skips a broader low-level syscall-stub initialization path for processes in a box. `DisableWinNtHook` instead selects named entries in a driver-wide NT syscall map used by that path. The first is a box-level Boolean; the second is a repeatable map pattern. Neither setting disables all Sandboxie hooks.

## NoParallelLoading

[NoParallelLoading](NoParallelLoading.md) sets the process loader thread count to zero for troubleshooting DLL initialization.

## DllSkipHook

[DllSkipHook](DllSkipHook.md) skips the Sandboxie initialization callback for a known DLL.

## Templates and presets

Sandboxie's current `[SysCallPresets]` contains several `DisableWinNtHook` entries maintained for its syscall map. The Proxifier template provides the `DllSkipHook=ws2_32.dll` compatibility example. These are current maintained presets, not a recommendation to copy every entry or a promise that template contents will remain unchanged. `DllSkipHook` can also come from applicable enabled templates in the effective sandbox configuration.

## Applying changes

`NoSysCallHooks`, `NoParallelLoading`, and `DllSkipHook` are read during process or SbieDll initialization. Start new sandboxed processes after changing them; existing processes do not rebuild their installed hooks or loader state. The driver can refresh `DisableWinNtHook` map flags when its configuration is reloaded, but already initialized process stubs are not retroactively rebuilt. Reload the configuration and restart affected sandboxed processes when testing a map change. A driver restart or Windows reboot is not normally required for that update.

The current SandMan options source has no dedicated controls for these four settings. Configure them in [Sandboxie Ini](SandboxieIni.md) or through an applicable preset or template.

## Version history

The driver has supported changes to `DisableWinNtHook` without a driver reload since 1.15.9 / 5.70.9. See the individual references for introduction versions.

## Related settings

- [System Call Settings](SyscallSettings.md) explains syscall mediation, approvals, and lockdown separately from hook-map exclusions.
- [Win32k Hooks](Win32kHooks.md) covers the distinct Win32k hook path.
- [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md) covers other loader and process-start workarounds.
