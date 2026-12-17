# Object Lookup Compatibility

`UseDriverObjLookup` and `UseObjectNameForKeys` are advanced compatibility settings for how Sandboxie obtains names from existing object and registry-key handles. Both are disabled by default. They change name resolution inside Sandboxie, not the rules that grant or deny access to files, registry keys, or named objects.

## Object-name lookup in Sandboxie

Some Sandboxie path-processing operations need the name associated with an open handle. Sandboxie's internal `Obj_GetObjectName` helper normally asks Windows for `ObjectNameInformation` through `NtQueryObject`. Other internal file, IPC, and selected security-object paths also use this helper. This is distinct from Sandboxie's hook for an application's own `NtQueryObject` calls: enabling `UseDriverObjLookup` does not reroute every such call through the driver.

## UseDriverObjLookup

[`UseDriverObjLookup`](UseDriverObjLookup.md) switches the internal name helper to a driver lookup in standard sandboxes, not in Application Compartment.

## UseObjectNameForKeys

[`UseObjectNameForKeys`](UseObjectNameForKeys.md) selects the object-name helper instead of the native registry query for a root key handle.

## How the settings interact

| `UseObjectNameForKeys` | `UseDriverObjLookup` | Registry root-handle name lookup |
| --- | --- | --- |
| `n` | Either value | `NtQueryKey(KeyNameInformation)`. The driver setting can still affect other internal `Obj_GetObjectName` callers. |
| `y` | `n` | `Obj_GetObjectName`, using native `NtQueryObject(ObjectNameInformation)`. |
| `y` | `y`, standard sandbox | `Obj_GetObjectName`, using the driver-assisted lookup. |
| `y` | `y`, Application Compartment | `Obj_GetObjectName`, using native `NtQueryObject`; the driver-assisted helper path remains disabled in this mode. |

Neither setting requires the other to be enabled. A failed selected lookup is returned as a failure to its caller rather than automatically switching to the other lookup method.

## Applying changes

These are box-wide yes/no settings, not executable-qualified or process-group rules. The effective value can come from the box, `[GlobalSettings]`, or an applicable enabled template. Sandboxie reads each value while initializing its DLL in a sandboxed process, so restart affected sandboxed processes after changing it. A driver, service, or Windows restart is not normally required for the new process to read the changed configuration.

SandMan has no dedicated checkbox for either setting and does not list them among the built-in advanced-option suggestions. Its **Sandbox Options > Advanced Options > Miscellaneous > Add Option** field accepts a manually entered option name; the setting references show the direct `Sandboxie.ini` forms.

## Version history

- `UseObjectNameForKeys` was added as an opt-in compatibility setting in Sandboxie Plus 0.8.8 / Classic 5.50.8.
- `UseDriverObjLookup` was added for the rare object-name-query hang scenario in Sandboxie Plus 1.10.3 / Classic 5.65.3.

## Related pages

- [Sandboxie Ini](SandboxieIni.md) explains box configuration and inheritance.
- [Key Root Path](KeyRootPath.md) describes where a sandbox registry hive is mounted; it does not select a root-handle lookup method.
- [NT Namespace Isolation](NtNamespaceIsolation.md) concerns isolation of named-object directories, not lookup of an existing handle's name.
