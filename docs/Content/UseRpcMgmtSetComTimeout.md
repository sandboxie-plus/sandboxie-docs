# Use RPC Management Set COM Timeout

<div id="userpcmgmtsetcomtimeout"></div>

`UseRpcMgmtSetComTimeout` overrides the RPC timeout adjustment by calling module rather than by executable. Introduced in 0.7.1 / 5.48.5.

## Syntax

```ini
UseRpcMgmtSetComTimeout=[<module>,](y|n)
```

Use `y` to request the adjustment or `n` to skip it. Without a matching entry Sandboxie keeps the process default from [`RpcMgmtSetComTimeout`](RpcMgmtSetComTimeout.md). An unqualified value applies to all identified callers.

## Usage

```ini
[DefaultBox]
UseRpcMgmtSetComTimeout=WINNSI.DLL,n
```

This shipped template rule disables the adjustment for calls from `WINNSI.DLL`, unless a matching [`RpcPortBinding`](RpcPortBinding.md) supplies an explicit `TimeOut=`. A preset without that field leaves the module decision intact. Existing binding handles are not reconfigured.

## Version history

- **Deprecated in 0.7.3 / 5.49.5:** Binding presets became the preferred alternative.
- **Re-added in 0.9.8 / 5.53.0:** Module overrides became available again.

See [RPC Compatibility](RpcCompatibility.md).
