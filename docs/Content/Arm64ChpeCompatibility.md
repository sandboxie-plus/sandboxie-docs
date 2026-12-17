# ARM64 and CHPE Compatibility

Sandboxie supports several process architectures on Windows on ARM64, but they do not all use the same injection path. Its CHPE workaround is primarily about making x86 processes, including programs selected by force rules, compatible with Sandboxie's x86 hooks. It is not a security-hardening setting.

## Supported architectures

| Process on Windows on ARM64 | Current Sandboxie behavior |
| --- | --- |
| Native ARM64 | Supported by the ARM64 driver, low-level injection, syscall hooks, and SbieDll build. |
| x64 process on ARM64 | Detected as an AMD64 target and handled by Sandboxie through its ARM64EC-specific low-level injection path and ARM64EC SbieDll build. This is distinct from native ARM64 and does not guarantee every application is compatible. |
| Emulated x86 without CHPE binaries | Supported through the x86/WoW64 path and x86 SbieDll. |
| ARM32 | Not implemented; an attempted sandbox injection reports [`SBIE2338`](SBIE2338.md) and the process cannot start in the sandbox. ARM32 is not x86. |

Sandboxie detects the target process architecture during injection. For an x64 target on ARM64, Sandboxie uses its internal ARM64EC-specific injection data and ARM64EC SbieDll build. This describes Sandboxie's implementation path; it should not be read as saying that x64 emulation and ARM64EC are interchangeable architecture terms. Users do not select a separate ARM64EC mode in Sandbox Options. This path is also distinct from the x86 CHPE workaround below.

## Why x86 CHPE matters

CHPE uses hybrid system binaries for some x86 processes on Windows on ARM64. Sandboxie's current x86 injection path expects the ordinary x86 `ntdll.dll` from `SysWOW64`, not a CHPE-only `ntdll.dll` from `SyChpe32`. When the ordinary x86 module is absent, injection fails with the CHPE form of `SBIE2338`.

For this reason, Sandboxie normally arranges for new x86 processes to use non-CHPE system binaries. This matters especially to [forced programs](ForceProcess.md) and [forced folders](ForceFolder.md): a host process selected for forcing may already have begun with CHPE binaries before Sandboxie attempts injection.

## DisableCHPE and its global scope

[DisableCHPE](DisableCHPE.md) defaults to `y` on ARM64 and affects new x86 processes across the host, not just the sandbox.

### Backup, restoration, and failures

The service attempts to restore the host registry value on normal shutdown. A crash or registry failure can leave the change in place. See [backup and restoration](DisableCHPE.md#backup-restoration-and-failures).

## What happens with `DisableCHPE=n`

Opting out leaves host CHPE policy alone but does not disable per-process handling. An x86 process already using CHPE can fail injection with `SBIE2338 (CHPE)` instead of being forced into a box.

## Architecture failures and `SBIE2338`

The current ARM64 injection path emits `SBIE2338` for two distinct conditions: an unsupported ARM32 target (`ARM32`) and an x86 target whose ordinary `SysWOW64` `ntdll.dll` cannot be found (`CHPE`). In either case the failed injection is reported to the driver, which marks the process for termination. The ARM64EC path is implemented separately; its other initialization failures are not these two `SBIE2338` cases.

## Applying changes

Restart SbieSvc and start new x86 processes after changing the global setting. Reloading the configuration alone is not enough.

## Version history

Sandboxie Plus 1.5.0 / Classic 5.60.0 introduced Windows on ARM64 support, including ARM64/ARM64EC injection and hooks, the CHPE workaround, and the ARM32 limitation. Later releases fixed specific ARM64 compatibility problems, including an ARM64 FFS-hook issue and x64-process startup on ARM64. The 1.18.5 source change hardens ARM64 hook-target scanning for Chromium/Firefox-style interceptors; it does not change `DisableCHPE` configuration or the CHPE lifecycle described here.

## Related pages

- [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md) covers the separate ARM64 template use of `DisableBoxedWinSxS`.
- [Host Injection](HostInjection.md) covers the separate `HostInjectDllARM64` list.
- [Feature Comparison](FeatureComparison.md) summarizes product availability rather than per-architecture injection details.
