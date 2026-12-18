# Keep Broad Groups In AppContainer Token

<div id="keepbroadgroupsinappcontainertoken"></div>

`KeepBroadGroupsInAppContainerToken` keeps four common groups out of the list Sandboxie disables in its AppContainer substitute. It was introduced in 1.18.8 / 5.73.8.

## Syntax

```ini
KeepBroadGroupsInAppContainerToken=(y|n)
KeepBroadGroupsInAppContainerToken=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
KeepBroadGroupsInAppContainerToken=program.exe,n
```

This image-aware setting defaults to `y`. It applies when the standard-box `CreateAppContainerToken` hook constructs its restricted substitute (`UnRestrictAppContainerToken=n`). Sandboxie leaves Everyone, Users, Authenticated Users, and INTERACTIVE out of the list of groups to disable. Their existing state in the source token is retained; the setting does not re-enable groups that were already disabled there. Other groups are passed to the restriction operation, and `DISABLE_MAX_PRIVILEGE` still applies.

Setting it to `n` restores the earlier behavior of passing every queried group to `CreateRestrictedToken` for disabling. That behavior could prevent a child from opening resources such as `\KnownDlls`. This is a compatibility/debugging choice, not a general recommendation to change the default. It does not control the duplicate path selected by `UnRestrictAppContainerToken=y` or the separate direct LowBox-token hook.

See [AppContainer Token Compatibility](AppContainerTokens.md).
