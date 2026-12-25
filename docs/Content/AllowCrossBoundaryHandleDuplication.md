# Allow Cross-Boundary Handle Duplication

`AllowCrossBoundaryHandleDuplication` enables Sandboxie's driver-assisted fallback for duplicating certain unnamed object handles between a sandboxed program and an unsandboxed process. It is a box-wide setting in [Sandboxie.ini](SandboxieIni.md), disabled by default in the development code for 1.20.0 / 5.75.0. These versions are unreleased at the documented source revision.[^1]

## Syntax

```ini
AllowCrossBoundaryHandleDuplication=y
AllowCrossBoundaryHandleDuplication=n
```

`y` enables the broker, subject to its remaining checks. `n`, the default when no effective value is configured, disables it. The value applies to the sandbox as a whole; this Boolean setting does not accept a program selector.[^2]

## Usage

Leave the setting disabled unless a trusted application requires this compatibility fallback. A blocked fallback can produce [SBIE2340](SBIE2340.md), which names the source and target processes and distinguishes a disabled broker from a policy denial. This setting controls the fallback reached after an ordinary handle-duplication attempt returns access denied; it does not disable every Windows handle-duplication operation.[^3]

To enable the broker while permitting unnamed shared-memory sections only for a specific unsandboxed peer:

```ini
[DefaultBox]
AllowCrossBoundaryHandleDuplication=y
OpenIpcPath=$:TrustedPeer.exe
```

With [AllowUnnamedSectionDuplication](AllowUnnamedSectionDuplication.md) left at its default `n`, a matching `OpenIpcPath` process rule is required for section requests involving write or execute access. Requests that preserve the original handle's access or request maximum allowed access also need an Open rule. A read-only request can use `ReadIpcPath=$:TrustedPeer.exe` instead. A matching `ClosedIpcPath` process rule denies section duplication before Open and Read rules are considered.[^4]

> [!WARNING]
> Enabling this broker widens the sandbox boundary. Shared sections can expose memory to the other process, and an `OpenIpcPath=$:...` rule also grants broader process access. Permit only a trusted peer when required; do not enable this setting merely to hide a diagnostic message.

The broker still rejects sandboxed peers, unsupported or named object types, and peers above the sandboxed caller's driver-recorded integrity ceiling. Enabling it does not grant unrestricted access or guarantee that the duplication succeeds. Unnamed synchronization objects use the broker's type and process checks without the additional section-specific IPC policy.[^2]

## Related settings

- [Allow Unnamed Section Duplication](AllowUnnamedSectionDuplication.md)
- [Open IPC Path](OpenIpcPath.md)
- [Read IPC Path](ReadIpcPath.md)
- [SBIE2340](SBIE2340.md)

[^1]: [Development changelog](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/CHANGELOG.md#L8-L22).
[^2]: [Driver broker and its checks](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1308-L1450), [allowed unnamed object types](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1749-L1781).
[^3]: [DLL fallback and diagnostic](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/dll/secure.c#L827-L961).
[^4]: [Section policy](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1796-L1872).
