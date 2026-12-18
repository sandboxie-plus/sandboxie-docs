# Copy Token Attributes

<div id="copytokenattributes"></div>

`CopyTokenAttributes` copies token security attributes during reconstruction by default.

## Syntax

```ini
CopyTokenAttributes=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `CopyTokenAttributes=y`. This requests copying; success is not guaranteed.

## Usage

```ini
[DefaultBox]
CopyTokenAttributes=n
```

*CopyTokenAttributes* applies to the modern `Token_CreateToken` path and refers specifically to `TokenSecurityAttributes`. Sandboxie reads these security attributes from the source token and adds them to the newly created token. The setting does not copy every token information class and does not mean that AppContainer capabilities are copied.

There is an important difference between the metadata and current runtime defaults:

- The setting metadata lists a default of `n`.
- The current `Token_CreateToken` implementation uses `true` as the runtime default when the setting is absent.

As a result, token security attributes are copied by default on that path in the current implementation. Setting `CopyTokenAttributes=n` explicitly disables this optional copy. Enabling *ReplicateToken* forces the copy behavior regardless of the explicit *CopyTokenAttributes* value.

Attribute copying occurs after the new token is created and is best effort. Failure while querying, allocating, or applying `TokenSecurityAttributes` does not invalidate an otherwise successfully created token.

## Version history

- **Changed in 1.17.0 / 5.72.0:** Copying became the default for reconstructed tokens.

See [Advanced Token Settings](AdvancedTokenSettings.md).
