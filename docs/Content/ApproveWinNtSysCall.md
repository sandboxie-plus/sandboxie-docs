# Approve Win Nt System Call

<div id="approvewinntsyscall"></div>

`ApproveWinNtSysCall` marks matching intercepted NT calls as eligible for original-token processing under [SysCallLockDown](SysCallLockDown.md). It was introduced in 1.3.0 / 5.58.0.

## Syntax

```ini
ApproveWinNtSysCall=<name-or-pattern>
```

Repeat entries for additional names. Match the export spelling, including case, without the `Nt` or `Zw` prefix. Patterns can use `*` and `?`. The driver reads `[SysCallPresets]` and then global entries, including globally enabled templates. A box-only entry does not contribute. Unmatched calls are not approved.

## Usage

```ini
[GlobalSettings]
ApproveWinNtSysCall=OpenFile
ApproveWinNtSysCall=CreateFile
```

The example illustrates shipped approvals. There is no need to repeat them. Custom entries affect every box using lockdown, so keep them narrow. Approval does not bypass handlers or independent file, registry or object filtering.

Reload the configuration to refresh the maps. This does not reinstall process hooks or replace an existing token.

See [System Call Settings](SyscallSettings.md).
