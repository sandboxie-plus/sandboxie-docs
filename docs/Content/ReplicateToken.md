# Replicate Token

<div id="replicatetoken"></div>

`ReplicateToken` reconstructs a token with more of its source properties, without reversing earlier filtering.

## Syntax

```ini
ReplicateToken=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `ReplicateToken=n`.

## Usage

```ini
[DefaultBox]
ReplicateToken=y
```

This switch applies specifically to the modern `Token_CreateToken` reconstruction path. It creates a new token while preserving substantially more properties from the source token; it does not simply duplicate the original token object.

The reconstructed token preserves or reuses the source token user, groups, privileges, token type, impersonation level, authentication ID, expiration, owner, primary group, default DACL, and token source. It also avoids several normal transformations, including Sandboxie or Anonymous token-user substitution, conversion of groups to deny-only, normal privilege reduction, and normal addition of the *SandboxieAll* group.

*ReplicateToken* additionally enables optional device-group retrieval and token security-attribute copying, regardless of explicit `CopyDeviceGroups=n` or `CopyTokenAttributes=n` values. Neither optional operation guarantees successful preservation; see [CopyDeviceGroups](CopyDeviceGroups.md) and [CopyTokenAttributes](CopyTokenAttributes.md) for their separate behavior and limitations.

The source token passed to this stage may already have undergone preliminary filtering unless *UnfilteredToken* is also enabled. *ReplicateToken* therefore does not necessarily restore groups or privileges removed earlier.

The implementation does not explicitly copy every token information class. Research did not establish explicit copying of `TokenRestrictedSids`, `TokenOrigin`, `TokenSessionId`, or AppContainer capabilities. *ReplicateToken* reconstructs the sandbox token while preserving substantially more properties of its source token; it should not be treated as an exact clone of every token field.

See [Advanced Token Settings](AdvancedTokenSettings.md).
