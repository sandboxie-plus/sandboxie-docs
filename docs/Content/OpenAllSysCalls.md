# Open All Sys Calls

<div id="openallsyscalls"></div>

`OpenAllSysCalls` bypasses first-stage NT system-call handlers for debugging. It was introduced in 1.15.9 / 5.70.9.

## Syntax

```ini
OpenAllSysCalls=(y|n)
```

This box-wide switch defaults to `n`.

## Usage

```ini
[DefaultBox]
OpenAllSysCalls=y
```

Despite its name, `OpenAllSysCalls` does not simply “allow every system call” or disable the complete sandbox. `OpenAllSysCalls=y` causes NT system-call entries with an installed Sandboxie first-stage handler to bypass that handler and invoke the underlying system-call path directly. The same internal gate is present in the Win32k dispatch path, but the current Win32k table does not install first-stage handlers in that path.

The lockdown token decision is independent and occurs before this handler decision. Consequently, `OpenAllSysCalls=y` does not disable `SysCallLockDown` and does not make every call run with the original token. If the process is locked down and an intercepted call is not approved, the restricted-token behavior still applies; enabling `OpenAllSysCalls` does not grant that call original/full-token execution.

> [!WARNING]
> The project explicitly classifies `OpenAllSysCalls` as an insecure debug option. It weakens system-call-level mediation by bypassing installed Sandboxie first-stage handlers that may provide security, virtualization, filtering, or compatibility behavior for hooked entries. It is intended for debugging or highly specific compatibility investigation, not as a normal sandbox configuration.

The setting does not automatically disable unrelated layers such as file and registry filtering, kernel-object callbacks, network policy, or other independent Sandboxie controls.

Restart affected sandboxed processes after a change.

See [System Call Settings](SyscallSettings.md).
