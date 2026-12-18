# Use Object Name For Keys

<div id="useobjectnameforkeys"></div>

`UseObjectNameForKeys` changes how Sandboxie resolves the root key of a relative registry path. Introduced in 0.8.8 / 5.50.8.

## Syntax

```ini
UseObjectNameForKeys=(y|n)
```

This box-wide workaround defaults to `n`. It can be inherited from global settings or a template. When a registry operation supplies a `RootDirectory` key handle and a relative name, Sandboxie obtains the root key's full name before appending the relative part. By default, `Key_GetName` obtains that root name through `NtQueryKey(KeyNameInformation)`. `UseObjectNameForKeys=y` instead sends this root-handle lookup through `Obj_GetObjectName`.

## Usage

```ini
[DefaultBox]
UseObjectNameForKeys=y
```

The option does not replace all `NtQueryKey` calls or change registry access rules. When an operation has no root handle, this choice is not involved in constructing its path.

The alternative was retained for compatibility after an earlier `NtQueryObject`-based root lookup was reverted: it had addressed a case where `NtQueryKey` could fail for some keys, but caused problems on Windows 10 version 1803 and older. That is historical context, not a recommendation to enable it on a particular Windows version today.

If [`UseDriverObjLookup`](UseDriverObjLookup.md) is also enabled in a standard sandbox, the helper uses the driver. Restart affected programs after changes.

See [Object Lookup Compatibility](ObjectLookupCompatibility.md).
