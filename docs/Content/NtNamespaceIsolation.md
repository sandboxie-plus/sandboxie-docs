# Nt Namespace Isolation

_NtNamespaceIsolation_ controls Sandboxie's isolation of NT directory objects used as containers for named kernel objects. It is enabled by default.

This setting concerns the directory-object namespace used by named objects. It is not a switch for every form of inter-process communication (IPC).

## Usage

To disable the normal namespace-isolation behavior for a box:

```ini
[DefaultBox]
NtNamespaceIsolation=n
```

## Current behavior

With namespace isolation enabled, Sandboxie mediates operations involving NT directory objects, including the directory creation and open paths used by named kernel objects. Sandboxie normally redirects these objects into the sandbox namespace.

When the sandbox copy of a directory is unavailable, the SbieDll `NtOpenDirectoryObject` fallback can open the corresponding host directory. With namespace isolation enabled, that fallback reduces the requested access to query, traversal, and read-control rights. This prevents the normal user-mode fallback from obtaining create or other modification rights on the host directory.

This behavior helps prevent a sandboxed process from creating conflicting names in the host namespace. The Sandboxie Plus 1.8.0 / Classic 5.63.0 release described the protection as improving security and preventing name squatting.

## Disabling namespace isolation

`NtNamespaceIsolation=n` permits less restrictive access to host NT directory objects. This can improve compatibility for unusual named-object namespace scenarios, but it weakens Sandboxie's directory-object virtualization and name-squatting protection.

Disabling this setting does not disable every IPC restriction or every form of IPC isolation. IPC path rules and other Sandboxie controls remain separate.

## Alternate IPC naming

[Use Alternate IPC Naming](UseAlternateIpcNaming.md) uses a sandbox-specific suffix for redirected object names instead of a separate directory-object namespace. It is intended for Application Compartment boxes, not an alias for `NtNamespaceIsolation=n`. Using it in a standard isolated box can result in blocked access.

## Version history

| Setting or change | Version |
| --- | --- |
| NT directory-object namespace virtualization and `NtNamespaceIsolation` | Sandboxie Plus 1.8.0 / Classic 5.63.0 |
| `UseAlternateIpcNaming` | Sandboxie Plus 1.17.0 / Classic 5.72.0 |

## Related pages

- [No Security Isolation](NoSecurityIsolation.md)
- [Application Compartment](../PlusContent/compartment-mode.md)
- [Sandboxie Ini](SandboxieIni.md)
