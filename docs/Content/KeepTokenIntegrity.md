# Keep Token Integrity

<div id="keeptokenintegrity"></div>

`KeepTokenIntegrity` preserves the source integrity level without restoring removed privileges. It was introduced in 0.3 / 5.42.

## Syntax

```ini
KeepTokenIntegrity=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `KeepTokenIntegrity=n`.

## Usage

```ini
[DefaultBox]
KeepTokenIntegrity=y
```

Sandboxie normally replaces the source integrity SID with a lowered sandbox integrity level. Enabling this setting preserves the source token's integrity level instead, so a token that begins at High integrity can remain at High integrity.

Integrity level, group membership, and privileges are separate token properties. *KeepTokenIntegrity* preserves the source integrity level; token groups and privileges are filtered independently. It does not undo *DropAdminRights* and does not change the compatibility behavior of [`FakeAdminRights`](FakeAdminRights.md).

Enabling this setting makes *NoUntrustedToken* irrelevant. It is also redundant when normal primary-token replacement is bypassed by *NoSecurityIsolation*.

See [Advanced Token Settings](AdvancedTokenSettings.md).
