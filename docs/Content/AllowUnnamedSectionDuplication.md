# Allow Unnamed Section Duplication

`AllowUnnamedSectionDuplication` bypasses the extra IPC process-rule checks for unnamed shared-memory sections handled by Sandboxie's cross-boundary handle-duplication broker. It is a box-wide setting in [Sandboxie.ini](SandboxieIni.md), disabled by default in the development code for 1.20.0 / 5.75.0. These versions are unreleased at the documented source revision.[^1]

## Syntax

```ini
AllowUnnamedSectionDuplication=y
AllowUnnamedSectionDuplication=n
```

`y` skips the section-specific Open, Read and Closed IPC process-rule checks. `n`, the default when no effective value is configured, applies those checks. This Boolean setting does not accept a program selector.[^2]

## Usage

Prefer leaving this setting disabled and permitting only a required peer with `OpenIpcPath=$:TrustedPeer.exe`, or `ReadIpcPath=$:TrustedPeer.exe` for read-only section requests. Both approaches require the separate [AllowCrossBoundaryHandleDuplication](AllowCrossBoundaryHandleDuplication.md) setting to enable the broker first.

For a trusted compatibility scenario that requires the broader section exception:

```ini
[DefaultBox]
AllowCrossBoundaryHandleDuplication=y
AllowUnnamedSectionDuplication=y
```

`AllowUnnamedSectionDuplication=y` alone cannot enable the broker. With both settings enabled, the section-specific policy returns success before checking `ClosedIpcPath`, `OpenIpcPath` or `ReadIpcPath` process rules. Consequently, a Closed rule is not a way to restrict this exception to selected peers.[^2]

> [!WARNING]
> This exception permits unnamed section duplication without a peer-specific IPC rule, including requests for writable or executable access. Shared sections can expose or modify memory used by an unsandboxed peer. Use the narrower process-rule approach whenever possible.

This setting does not allow every object type or remove the broker's other checks. The other process must still be unsandboxed, its integrity level must not exceed the caller's driver-recorded ceiling, and the object must pass the unnamed-object and type checks. It has no effect on unnamed synchronization objects, which do not receive the section-specific check.[^3]

With the setting disabled, a matching Closed process rule denies section duplication. Write or execute requests, requests preserving the original access, and maximum-allowed requests require Open access to the peer; read-only requests accept either Open or Read access. Denials can produce [SBIE2340](SBIE2340.md), but that message can also identify a different broker safeguard.[^2]

## Related settings

- [Allow Cross-Boundary Handle Duplication](AllowCrossBoundaryHandleDuplication.md)
- [Open IPC Path](OpenIpcPath.md)
- [Read IPC Path](ReadIpcPath.md)
- [SBIE2340](SBIE2340.md)

[^1]: [Unreleased development version](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/CHANGELOG.md#L8-L22).
[^2]: [Section policy and bypass order](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1796-L1872).
[^3]: [Broker enable check, peer checks and integrity guard](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1308-L1450), [allowed unnamed object types](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1749-L1781).
