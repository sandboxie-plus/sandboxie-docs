# Open LSA Endpoint

<div id="openlsaendpoint"></div>

`OpenLsaEndpoint` relaxes Sandboxie's Local Security Authority (LSA) request filtering for compatibility. Introduced in 0.5.4 / 5.46.0.

## Syntax

```ini
OpenLsaEndpoint=(y|n)
```

This box-wide setting defaults to `n` and has no executable selector. The driver normally filters selected requests on `\RPC Control\LSARPC_ENDPOINT`. It restricts changes to policy, auditing, accounts, trusted domains, rights, privileges, quotas and private data. It does not block all queries or enumeration.

## Usage

```ini
[DefaultBox]
OpenLsaEndpoint=y
```

This disables the specialized LSA filter for the box. It does not make a closed IPC path reachable or bypass Windows permission checks. Restart affected sandboxed processes after changing the option.

The separate [`BlockPassword`](BlockPassword.md) setting is not an alias for this filter.

> [!WARNING]
> This allows requests Sandboxie would otherwise deny. Leave the default in place unless the application needs this exception.

See [System Endpoints](SystemEndpoints.md).
