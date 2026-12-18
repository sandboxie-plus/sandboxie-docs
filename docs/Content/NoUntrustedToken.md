# No Untrusted Token

<div id="nountrustedtoken"></div>

`NoUntrustedToken` uses Low integrity instead of Untrusted for the lowered token.

## Syntax

```ini
NoUntrustedToken=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `NoUntrustedToken=n`.

## Usage

```ini
[DefaultBox]
NoUntrustedToken=y
```

The normal restricted sandbox token uses the Windows **Untrusted** integrity level. When *NoUntrustedToken* is enabled, Sandboxie uses **Low** integrity instead.

This setting does not disable token replacement or restriction, preserve the source integrity level, or disable security isolation. It changes the sandbox token's lowered integrity level from Untrusted to Low while leaving the remaining token-isolation steps active.

If *KeepTokenIntegrity* is enabled, the normal integrity reduction is skipped, making the Untrusted-versus-Low choice irrelevant. The setting is also redundant when [`NoSecurityIsolation=y`](NoSecurityIsolation.md) bypasses normal primary-token replacement.

SandMan exposes this setting at:

**Sandbox Options > Security Options > Advanced Security**

The checkbox is labeled **Use LOW integrity token instead of UNTRUSTED (reduces isolation)**.

[OpenWndStation](OpenWndStation.md) also selects Low integrity. Clearing the SandMan checkbox removes the box override, so an inherited value can still apply.

## Version history

- **Changed in 1.17.0 / 5.72.0:** SandMan added the box option for this setting.

See [Advanced Token Settings](AdvancedTokenSettings.md).
