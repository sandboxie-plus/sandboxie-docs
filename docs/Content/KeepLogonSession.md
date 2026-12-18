# Keep Logon Session

<div id="keeplogonsession"></div>

`KeepLogonSession` preserves the logon SID group, not the entire Windows logon session.

## Syntax

```ini
KeepLogonSession=(y|n)
```

The default is `KeepLogonSession=n`.

## Usage

```ini
[DefaultBox]
KeepLogonSession=y
```

*KeepLogonSession* is a box-wide Boolean setting and has no dedicated SandMan control. It does not support executable-qualified matching at runtime.

Despite its name, this setting does not preserve every property of the original Windows logon session. Sandboxie normally restricts token groups during token construction. With *KeepLogonSession* enabled, Sandboxie preserves the token group marked with `SE_GROUP_LOGON_ID` instead of applying the normal disabling or deny-only treatment to that logon SID group.

The implementation has not been shown to preserve or restore the token's `AuthenticationId`, `TokenOrigin`, `TokenSessionId`, LSA credentials, DPAPI state, SSPI context, or network credentials.

[OpenWndStation](OpenWndStation.md) also preserves this group. The token user can still be changed by [AnonymousLogon](AnonymousLogon.md) or [SandboxieLogon](SandboxieLogon.md).

Restart the affected sandboxed processes. The setting does not rebuild existing primary tokens.

See [Sandboxie Logon](SandboxieLogon.md).
