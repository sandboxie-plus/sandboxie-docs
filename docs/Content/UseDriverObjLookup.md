# Use Driver Obj Lookup

<div id="usedriverobjlookup"></div>

`UseDriverObjLookup` uses the driver to look up object names from handles in a standard sandbox. Introduced in 1.10.3 / 5.65.3.

## Syntax

```ini
UseDriverObjLookup=(y|n)
```

This box-wide workaround defaults to `n`. It can be inherited from global settings or a template. In a standard sandbox, `UseDriverObjLookup=y` makes Sandboxie's internal object-name helper ask the Sandboxie driver to resolve a handle's name instead of using its normal user-mode `NtQueryObject` lookup.

## Usage

```ini
[DefaultBox]
UseDriverObjLookup=y
```

This is an opt-in workaround for specific handle and I/O conditions under which an object-name query can hang, notably a synchronous pipe handle with a pending read. It is not a general performance option or a guarantee against every object-lookup problem. The driver resolves the supplied handle's name using its own object-name path, with special handling for some file objects. If that lookup fails, the helper returns the failure; it does not retry the native `NtQueryObject` path.

Application Compartment does not enable this driver-assisted helper path, even if `UseDriverObjLookup=y` is configured. Its `Obj_GetObjectName` calls continue to use the native path.

For registry root handles, this only applies when [`UseObjectNameForKeys`](UseObjectNameForKeys.md) selects the helper. Restart affected programs after changes.

See [Object Lookup Compatibility](ObjectLookupCompatibility.md).
