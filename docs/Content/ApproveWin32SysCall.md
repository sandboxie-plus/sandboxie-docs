# Approve Win32 System Call

<div id="approvewin32syscall"></div>

`ApproveWin32SysCall` marks matching intercepted Win32k calls as eligible for original-token processing under [SysCallLockDown](SysCallLockDown.md). It was introduced in 1.3.0 / 5.58.0.

## Syntax

```ini
ApproveWin32SysCall=<name-or-pattern>
```

Repeat entries for additional names. Match the export spelling, including case, without the `Nt` prefix. Patterns can use `*` and `?`. The driver reads `[SysCallPresets]` and then global entries, including globally enabled templates. A box-only entry does not contribute. Unmatched calls are not approved.

## Usage

```ini
[GlobalSettings]
ApproveWin32SysCall=GdiDdDDI*
```

The example illustrates shipped approvals. There is no need to repeat them. Custom entries affect every box using lockdown, so keep them narrow. Approval does not bypass handlers or independent file, registry or object filtering. It only matters for a process with active [Win32k hooks](Win32kHooks.md).

Reload the configuration to refresh the maps. This does not reinstall process hooks or replace an existing token.

See [System Call Settings](SyscallSettings.md).
