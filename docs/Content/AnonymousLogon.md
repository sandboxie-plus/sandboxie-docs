# Anonymous Logon

<div id="anonymouslogon"></div>

`AnonymousLogon` uses the Windows anonymous SID for the sandbox token user when no sandbox-specific SID is supplied.

## Syntax

```ini
AnonymousLogon=(y|n)
```

The default is `AnonymousLogon=y`. With `AnonymousLogon=n`, the driver does not substitute the anonymous user. This does not turn off a configured box-specific SID.

## Usage

```ini
[DefaultBox]
SandboxieLogon=n
AnonymousLogon=y
```

*AnonymousLogon* is a box-wide Boolean setting. There is no dedicated SandMan control for it, so it is an advanced manual configuration setting. It does not support executable-qualified matching at runtime.

When the anonymous identity path is active and no sandbox-specific SID is used, Sandboxie substitutes the Windows **ANONYMOUS LOGON** SID (`S-1-5-7`) as the token user. On relevant current Windows paths, Sandboxie may also use the anonymous authentication LUID as part of token construction.

Enabling *SandboxieLogon* causes the box-specific Sandboxie SID to be used in place of the normal anonymous user identity. These are therefore alternative roles in the normal token-construction path, rather than two independent user-identity substitutions applied one after the other.

*AnonymousLogon* changes the identity represented in the sandbox token. It does not by itself guarantee anonymous network authentication. SSPI, stored or explicitly supplied credentials, SMB, browsers, Windows Credential Manager, and other application or Windows authentication mechanisms can have behavior beyond this token-user substitution.

Restart the affected sandboxed processes. The setting does not rebuild existing primary tokens.

See [Sandboxie Logon](SandboxieLogon.md).
