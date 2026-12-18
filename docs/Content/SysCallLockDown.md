# System Call Lock Down

<div id="syscalllockdown"></div>

`SysCallLockDown` limits original-token use for intercepted calls to entries on the approval maps. It was introduced in 1.3.0 / 5.58.0.

## Syntax

```ini
SysCallLockDown=(y|n)
```

This box-wide switch defaults to `n`. An explicit `n` cannot turn off lockdown imposed by `UseSecurityMode=y`.

## Usage

```ini
[DefaultBox]
SysCallLockDown=y
```

`SysCallLockDown=y` places the process's intercepted system calls in lockdown mode. `UseSecurityMode=y`, which enables Security Hardened mode, also causes the process to use this lockdown behavior.

Without lockdown, Sandboxie's mediation path can temporarily use the original or full token when required to process an intercepted call. With lockdown enabled:

- an approved intercepted call may use that original/full-token execution path;
- an unapproved intercepted call does not receive that path and continues under the restricted sandbox token;
- the call can still execute, but it may fail if the restricted token lacks a required right.

`SysCallLockDown` is therefore not a simple list that blocks every unapproved system call. It controls the token-selection decision within the intercepted paths that Sandboxie mediates.

Security Hardened mode and direct use of `SysCallLockDown` require a valid [Supporter Certificate](../PlusContent/supporter-certificate.md).

Restart affected sandboxed processes after a change.

See [System Call Settings](SyscallSettings.md).
