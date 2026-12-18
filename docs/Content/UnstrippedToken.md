# Unstripped Token

<div id="unstrippedtoken"></div>

`UnstrippedToken` skips selected group restrictions. Whether it also preserves integrity depends on the construction path. It was introduced in 1.0.6 / 5.55.6.

## Syntax

```ini
UnstrippedToken=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `UnstrippedToken=n`.

## Usage

```ini
[DefaultBox]
UnstrippedToken=y
```

The example skips selected stripping operations, but the exact preserved properties depend on the token-construction path.

### Modern token-construction path

On the modern `Token_CreateToken` path, enabling *UnstrippedToken* skips the normal group-restriction transformations and integrity-level replacement. Normal token-user substitution still occurs, and privileges are still reduced to the modern path's restricted privilege set, which normally retains `SeChangeNotifyPrivilege`.

It therefore does not preserve every token component.

### Legacy filtering path

On the legacy path, integrity handling occurs before the *UnstrippedToken* early return. Later group stripping and restriction steps are skipped. Consequently, the setting does not imply *KeepTokenIntegrity* uniformly across both implementations.

*UnstrippedToken* acts later and more narrowly than *UnfilteredToken*, is less comprehensive than *UnrestrictedToken*, and is not an alias for either one. The modern behavior is the most relevant to current normal configurations, but the legacy distinction still exists under other configurations or platform conditions.

See [Advanced Token Settings](AdvancedTokenSettings.md).
