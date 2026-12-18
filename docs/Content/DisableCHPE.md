# Disable CHPE

<div id="disablechpe"></div>

`DisableCHPE` controls a host-wide x86 compatibility workaround on ARM64. It was introduced in 1.5.0 / 5.60.0.

## Syntax

```ini
DisableCHPE=(y|n)
```

On an ARM64 build, SbieSvc reads the Boolean `DisableCHPE` from global configuration during startup. Its default is `y`. When enabled and the service's driver-assist startup succeeds, SbieSvc sets `LoadCHPEBinaries=0` under this **host** registry key:

```text
HKLM\SOFTWARE\Microsoft\Wow64\x86\xtajit
```

That key is global to x86 process creation on the host. The default workaround can therefore affect new x86 processes **outside** sandboxes while SbieSvc runs; it is not a per-box setting or a change to one application's image options. It does not retroactively change processes that are already running.

## Usage

```ini
[GlobalSettings]
DisableCHPE=n
```

This is an advanced compatibility trade-off, not a recommended general configuration. A value in an individual sandbox section does not control the service's global lookup. The setting is not an independent ARM64EC toggle.

### Backup, restoration, and failures

When enabling the workaround, SbieSvc opens or creates the host key. If `LoadCHPEBinaries_old` is absent and an existing `LoadCHPEBinaries` value can be read, it saves that value as `LoadCHPEBinaries_old`; it does not overwrite an existing backup. It then attempts to write `LoadCHPEBinaries=0`. If the original value was absent, there is no old value to save.

On a normal service stop or shutdown with the workaround enabled, SbieSvc attempts to restore the saved value and deletes the backup. If no backup exists, it deletes `LoadCHPEBinaries` instead. These operations are attempted, not guaranteed: failure to open the key prevents the change or restoration, and the code does not check every read, write, or delete result. Partial registry failures or an abnormal shutdown can leave the host CHPE configuration different from its original state, including leaving `LoadCHPEBinaries=0`. A later start with the workaround still enabled preserves an existing backup and can restore it on a later normal stop; starting with `DisableCHPE=n` does not run that restoration path. Do not assume automatic recovery after a crash.

## What happens with `DisableCHPE=n`

`DisableCHPE=n` stops SbieSvc from applying its startup-wide `xtajit` write. Ordinary new x86 host processes can then use CHPE when Windows and their other configuration permit it. If such a process matches `ForceProcess` or `ForceFolder` and starts with CHPE binaries, Sandboxie's injection cannot find the expected ordinary x86 `ntdll.dll`: it reports [`SBIE2338 (CHPE)`](SBIE2338.md) and the driver marks the process for termination instead of successfully forcing it into the box. The same injection failure is possible for any x86 target that reaches Sandboxie's injection step with the CHPE `ntdll.dll` already loaded; the error is not exclusive to force rules.

This opt-out does **not** disable Sandboxie's per-process CHPE handling. Separate from the host-wide registry write, SbieSvc installs SbieDll's image-option hook in the service process, SbieDll installs the corresponding hook during process initialization, and the ARM64 low-level x86 path installs its own equivalent handling. These paths report `LoadCHPEBinaries=0` for the relevant process-creation queries and are not gated by the `DisableCHPE` configuration value. Consequently, a sandboxed process or child may still be created without CHPE; `DisableCHPE=n` does not promise that every x86 process will use it.

## Applying changes

The global `DisableCHPE` value is read during SbieSvc driver-assist startup. Reloading Sandboxie.ini while SbieSvc remains running does not reapply or undo the host registry change. Restart SbieSvc after changing the global value, and start new affected x86 processes to observe the changed process-creation behavior. The code does not require a Windows reboot or a separate driver restart solely for this setting. Changing the value cannot rebuild an already running process's architecture or injected hooks.

SandMan has no dedicated `DisableCHPE` control in its current options interface. Configure it manually in the global section of [Sandboxie Ini](SandboxieIni.md).

See [ARM64 and CHPE Compatibility](Arm64ChpeCompatibility.md).
