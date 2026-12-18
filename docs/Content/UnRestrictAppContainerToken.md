# Un Restrict App Container Token

<div id="unrestrictappcontainertoken"></div>

`UnRestrictAppContainerToken` selects a duplicate of the supplied token instead of the restricted compatibility token.

## Syntax

```ini
UnRestrictAppContainerToken=(y|n)
UnRestrictAppContainerToken=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
UnRestrictAppContainerToken=program.exe,y
```

This image-aware setting controls the standard-box `CreateAppContainerToken` substitute path. Since 1.18.8 / 5.73.8, its runtime default is `n` for all images, including `msedge.exe`, so Sandboxie creates the restricted compatibility substitute. With `y`, Sandboxie instead calls `NtDuplicateToken` and returns a primary-token duplicate of the `TokenHandle` supplied to that hook. The supplied token may already be restricted; `y` does not guarantee a full or unrestricted user token. It preserves more of that supplied token than Sandboxie's restricted substitute path.

Earlier compatibility handling gave `msedge.exe` a runtime default of `y`. The 1.18.8 / 5.73.8 broad-group change made the restricted substitute usable for Edge again, and this default exception was removed. An explicit `UnRestrictAppContainerToken=msedge.exe,y` still selects the duplicate path. Application Compartment does not install the substitute hook, so this setting is not a normal control for that mode.

See [AppContainer Token Compatibility](AppContainerTokens.md).
