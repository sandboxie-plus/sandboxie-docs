# Keep User Group

<div id="keepusergroup"></div>

`KeepUserGroup` preserves the group matching the source user SID, not the token user itself. It was introduced in 1.0.6 / 5.55.6.

## Syntax

```ini
KeepUserGroup=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `KeepUserGroup=n`.

## Usage

```ini
[DefaultBox]
KeepUserGroup=y
```

Here, "user group" means the token group entry whose SID matches the token's `TokenUser`. It does not specifically mean `BUILTIN\Users`, the *SandboxieAll* group, or the logon SID.

During normal group restriction, Sandboxie can disable groups or convert them to deny-only. With *KeepUserGroup* enabled, the group matching the token user SID is preserved instead of receiving that normal treatment. The `TokenUser` identity itself can still be substituted later by the normal Anonymous Logon or Sandboxie SID path.

See [Advanced Token Settings](AdvancedTokenSettings.md).
