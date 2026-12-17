# Advanced Token Settings

The settings on this page alter how Sandboxie filters or reconstructs Windows access tokens. Most are advanced compatibility or debugging options that preserve properties Sandboxie would normally remove or restrict. They should generally be used only when required for compatibility or specialized testing.

These settings affect token-based isolation only. File-system and registry virtualization, IPC controls, network restrictions, GUI isolation, and other independent Sandboxie mechanisms remain separate.

## Token processing stages

The relevant part of token processing can be simplified as follows:

```text
original primary token
    |
    v
preliminary filtering
    |
    |-- UnfilteredToken can skip this stage
    |
    v
restriction / reconstruction
    |
    |-- UnrestrictedToken can skip this stage
    |
    |-- the normal modern path reconstructs the token
    |
    v
sandbox primary token
```

The preliminary filter and the later restriction or reconstruction stage are separate. Consequently, *UnfilteredToken* does not mean that the token is unrestricted, and *UnrestrictedToken* does not restore properties removed by preliminary filtering. Enabling both preserves substantially more characteristics of the source token than enabling either one alone.

Sandboxie has a modern token-construction path and a legacy filtering path. Current normal configurations commonly use the modern `Token_CreateToken` path because [SandboxieAllGroup](SandboxieAllGroup.md) has a runtime default of enabled; [UseCreateToken](UseCreateToken.md) can also select that path. This distinction is particularly important for *UnstrippedToken*, whose behavior differs between the two paths.

This is a conceptual outline of token processing, not the complete Sandboxie isolation model.

## Common syntax and scope

All settings on this page are box-wide Boolean settings:

```ini
SettingName=y
SettingName=n
```

Current runtime lookups are not executable-qualified, so syntax such as `SettingName=program.exe,y` is not supported for these settings. Normal Sandboxie configuration and template inheritance can still affect the effective configuration of a box.

## NoUntrustedToken

[NoUntrustedToken](NoUntrustedToken.md) uses Low integrity instead of Untrusted for the lowered token.

## UnfilteredToken

[UnfilteredToken](UnfilteredToken.md) skips preliminary filtering, including the initial administrator-rights filter.

## UnrestrictedToken

[UnrestrictedToken](UnrestrictedToken.md) duplicates the preliminary token instead of restricting or reconstructing it.

## UnfilteredToken versus UnrestrictedToken

| Configuration | Preliminary filter | Restriction/reconstruction |
|---|---|---|
| Normal | Applied | Applied |
| `UnfilteredToken=y` | Skipped | Still applied |
| `UnrestrictedToken=y` | Still applied | Skipped |
| Both enabled | Skipped | Skipped |

Using both options preserves substantially more characteristics of the source token than either option alone. It does not completely disable Sandboxie because the other isolation layers remain independent.

## ReplicateToken

[ReplicateToken](ReplicateToken.md) reconstructs a token with more of its source properties, without reversing earlier filtering.

## CopyDeviceGroups

[CopyDeviceGroups](CopyDeviceGroups.md) requests device groups during reconstruction when the token constructor supports them.

## CopyTokenAttributes

[CopyTokenAttributes](CopyTokenAttributes.md) copies token security attributes during reconstruction by default.

## KeepTokenIntegrity

[KeepTokenIntegrity](KeepTokenIntegrity.md) preserves the source integrity level without restoring removed privileges.

## KeepUserGroup

[KeepUserGroup](KeepUserGroup.md) preserves the group matching the source user SID, not the token user itself.

## UnstrippedToken

[UnstrippedToken](UnstrippedToken.md) skips selected group restrictions. Whether it also preserves integrity depends on the construction path.

### Modern token-construction path

Group restriction and integrity replacement are skipped, but user substitution and privilege reduction still apply.

### Legacy filtering path

Integrity handling precedes the early return, so the lowered integrity level can remain.

## Interaction with NoSecurityIsolation

When [`NoSecurityIsolation=y`](NoSecurityIsolation.md), Sandboxie normally bypasses primary-token replacement. The settings described on this page are therefore generally redundant or not reached for the normal primary token:

- *NoUntrustedToken*
- *ReplicateToken*
- *CopyDeviceGroups*
- *CopyTokenAttributes*
- *UnfilteredToken*
- *UnrestrictedToken*
- *KeepTokenIntegrity*
- *KeepUserGroup*
- *UnstrippedToken*

See [No Security Isolation](NoSecurityIsolation.md) for the wider effects of that mode.

## Interaction with administrative-rights settings

[`DropAdminRights`](DropAdminRights.md) performs real token filtering, including disabling administrator-related groups and removing selected privileges. *UnfilteredToken* can bypass its preliminary filtering stage, while *UnrestrictedToken* alone does not restore properties already removed there. *KeepTokenIntegrity* can preserve a High integrity level without restoring administrative groups or privileges.

[`FakeAdminRights`](FakeAdminRights.md) is different: its current implementation primarily uses compatibility hooks to make selected administrator checks appear successful. It does not restore real administrator groups or privileges removed by token filtering.

## SandMan configuration

SandMan exposes [NoUntrustedToken](NoUntrustedToken.md) under:

**Sandbox Options > Security Options > Advanced Security > Use LOW integrity token instead of UNTRUSTED (reduces isolation)**

The token-creation checkbox combines [UseCreateToken](UseCreateToken.md) and [SandboxieAllGroup](SandboxieAllGroup.md). The other filtering switches are advanced manual [`Sandboxie.ini`](SandboxieIni.md) options. For *CopyDeviceGroups*, use **Sandbox Options > Edit ini Section > Edit ini**; there is no dedicated checkbox.

## Sandboxie Plus and Classic

Token processing is implemented in shared Sandboxie components. Current source does not contain equivalent dedicated Sandboxie Control Classic controls, but compatible manual INI settings can be consumed by the shared runtime where applicable. Classic provides manual editing through **Configure > Edit Configuration**.

## Applying configuration changes

These settings are primarily consulted while Sandboxie prepares, filters, or creates a process token. Changing them does not retroactively rebuild an already assigned primary token. Restart affected sandboxed processes after changing the settings; recreating the sandboxed process tree provides consistent behavior. A SandMan, service, or driver restart is not normally required.

*UnfilteredToken* is also consulted during relevant later impersonation-token handling, but this does not remove the need to restart processes when changing primary-token policy.

The *CopyDeviceGroups* decision is evaluated when modern token construction is reached, including relevant later impersonation-token handling; it is not a separate process-start-only cache. A later configuration read does not rebuild an existing primary token.

## Failure behavior

Essential token-filtering, construction, or assignment failures cause process initialization to fail rather than deliberately falling back to a less-restricted host token. Exact errors depend on the failed operation.

Optional *CopyDeviceGroups* retrieval failures are different: an unavailable source-token handle, failed information queries, or allocation failure can leave construction to continue without the optional device-group information. This does not guarantee that token creation or assignment will succeed, and a constructor failure does not automatically trigger a retry without device groups.

The optional *CopyTokenAttributes* step is different: failure to copy `TokenSecurityAttributes` does not invalidate an otherwise successfully created token.

## Version history

- The setting metadata records *NoUntrustedToken*, *ReplicateToken*, and *CopyTokenAttributes* as added in Sandboxie Plus 1.14.1.
- The dedicated *NoUntrustedToken* SandMan control was documented in the 1.17.0 / 5.72.0 changes.

## Related pages

- [Isolation Mechanism](IsolationMechanism.md)
- [No Security Isolation](NoSecurityIsolation.md)
- [Drop Admin Rights](DropAdminRights.md)
- [Fake Admin Rights](FakeAdminRights.md)
- [Sandboxie Ini](SandboxieIni.md)
