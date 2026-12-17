# System Call Settings

## Overview

Sandboxie mediates selected native system calls as part of its isolation and compatibility architecture. This mediation can involve both a Sandboxie handler for the call and a temporary choice of security token while the call is processed. These are separate decisions.

Sandboxie does not intercept every Windows system call, and system-call mediation is not its only isolation layer. File and registry filtering, kernel-object filtering, virtualization, network policy, and other controls operate separately. For background on Sandboxie's token architecture, see [Token and Syscall Internals](TokenMagic.md).

## SysCallLockDown

[SysCallLockDown](SysCallLockDown.md) limits original-token use for intercepted calls to entries on the approval maps. Unapproved calls can still execute with the restricted token. Security Hardened mode implies lockdown. Both require a valid [Supporter Certificate](../PlusContent/supporter-certificate.md).

## Approved system calls

Approval marks an intercepted system-call entry as eligible for original/full-token execution while lockdown is active. It does not disable Sandboxie interception, bypass an associated Sandboxie handler, or execute the call outside the sandbox. File, registry, object, and other independent filtering also remain in effect.

`ApproveWinNtSysCall` and `ApproveWin32SysCall` populate global approval maps; Sandboxie does not maintain separate maps for individual sandboxes. Built-in approvals come from the `[SysCallPresets]` section in `Templates.ini`. Custom approvals can be written directly in `[GlobalSettings]` or supplied by a custom template enabled through `[GlobalSettings]`.

Approval entries in an individual sandbox section, or in a template enabled only for a particular sandbox, are not consulted when these global maps are built. Syscall approval is therefore not a per-box mechanism. Keep custom approvals narrow: every approved entry restores eligibility for the original/full-token path for that call under lockdown. The built-in approvals are maintained for supported scenarios and should not be copied wholesale into a custom configuration.

### NT system calls

[ApproveWinNtSysCall](ApproveWinNtSysCall.md) marks matching intercepted NT calls as eligible for original-token processing under [SysCallLockDown](SysCallLockDown.md).

### Win32k system calls

[ApproveWin32SysCall](ApproveWin32SysCall.md) marks matching intercepted Win32k calls as eligible for original-token processing under [SysCallLockDown](SysCallLockDown.md).

## Configuration reload

Current Sandboxie versions reload the NT and Win32k approval maps when the driver configuration is reconfigured. After editing approval entries, use **Options > Reload configuration** so the new maps are applied. A driver restart is not normally required solely for these approval-list changes.

This updates the approval maps. It does not rebuild tokens already assigned to running processes or change which system-call hooks were installed when a process started. Restart affected sandboxed processes when testing broader system-call configuration changes.

## OpenAllSysCalls

[OpenAllSysCalls](OpenAllSysCalls.md) bypasses first-stage NT system-call handlers for debugging. This insecure option does not override the lockdown token decision or turn off independent controls.

## Security considerations

- Approve only the specific calls required by a confirmed compatibility problem.
- Treat the built-in `[SysCallPresets]` approvals as maintained implementation policy, not as a general list to copy.
- Approval changes the temporary token context; it does not remove the normal handler for the call.
- `OpenAllSysCalls` removes more mediation than an approval and should not be used as a routine compatibility switch.
- A working application is not evidence that a broad approval or debug bypass preserves the intended isolation boundary.

## Version history

| Setting or change | Introduced |
| --- | --- |
| Security Hardened mode, `SysCallLockDown`, `ApproveWinNtSysCall`, and `ApproveWin32SysCall` | Sandboxie Plus 1.3.0 / Classic 5.58.0 |
| `OpenAllSysCalls` insecure debug option | Sandboxie Plus 1.15.9 / Classic 5.70.9 |

## Related pages

- [Security Hardened Mode](../PlusContent/security-mode.md)
- [Token and Syscall Internals](TokenMagic.md)
- [Sandboxie Ini](SandboxieIni.md)
