# Enable Verbose Checks

<div id="enableverbosechecks"></div>

`EnableVerboseChecks` requests the service's optional 8.3 short-name check at hive mount. It does not normally produce a warning in current builds. This option was introduced in 1.7.2 / 5.62.2.

## Syntax

```ini
EnableVerboseChecks=(y|n)
```

This is a box-wide switch, off by default. It is not a general logging level.

> [!NOTE]
> Its metadata and historical changelog describe an optional warning ([`SBIE2227`](SBIE2227.md)) about short-name (8.3) creation on the containing volume. In the current implementation, the hive-mounted handler passes the **registry** root, not the file root, to a DOS-path conversion before the volume check. The normal `KeyRootPath` cannot pass that conversion, so the 8.3 test and warning are not reached for ordinary boxes even with `EnableVerboseChecks=y`.[^1] Do not rely on this option as a working check of the file-container volume. If the test is reached through an unusual configuration, it queries the volume's short-name-creation state, not whether particular 8.3 names already exist.

See [Sandbox Roots and Volume Layout](SandboxRootsVolumeLayout.md).

[^1]: [Service volume check after mounting the hive](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/svc/DriverAssist.cpp#L690-L715).
