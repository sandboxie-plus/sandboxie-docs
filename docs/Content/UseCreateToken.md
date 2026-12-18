# Use Create Token

<div id="usecreatetoken"></div>

`UseCreateToken` selects the modern token constructor even when the shared Sandboxie group is disabled. It was introduced in 1.14.1 / 5.69.1.

## Syntax

```ini
UseCreateToken=(y|n)
```

This is a box-wide choice made when Sandboxie prepares the process token.

## Usage

```ini
[DefaultBox]
SandboxieAllGroup=n
UseCreateToken=y
```

Sandboxie builds a new restricted token without adding the shared group. The fallback for `UseCreateToken` is `n`, but [SandboxieAllGroup](SandboxieAllGroup.md) defaults to `y` and independently selects this constructor. Even with both options off, the driver reconstructs the token if its legacy filter is unavailable.

SandMan represents this combination with the partially checked token-creation control. The fully checked state selects the shared group and clears the separate `UseCreateToken` override. Clearing both requests the legacy path where available.

[UnrestrictedToken](UnrestrictedToken.md) selects duplication before this decision. [NoSecurityIsolation](NoSecurityIsolation.md) normally bypasses primary-token replacement altogether.

See [Advanced Token Settings](AdvancedTokenSettings.md).
