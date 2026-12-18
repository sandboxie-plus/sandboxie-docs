# RPC Management Set COM Timeout

<div id="rpcmgmtsetcomtimeout"></div>

`RpcMgmtSetComTimeout` sets the default for Sandboxie's RPC communication-timeout adjustment in a sandboxed process. Introduced in 0.6.7 / 5.47.1.

## Syntax

```ini
RpcMgmtSetComTimeout=[<program>,](y|n)
```

With `y` (the default), Sandboxie requests RPC timeout level 4 on supported bindings. This is a yes/no choice, not a duration in seconds. Omit the program for a box-wide default.

## Usage

```ini
[DefaultBox]
RpcMgmtSetComTimeout=n
RpcMgmtSetComTimeout=fdm.exe,y
```

This turns the adjustment off except for `fdm.exe`. Use the first line alone to disable the default for the whole box. [`UseRpcMgmtSetComTimeout`](UseRpcMgmtSetComTimeout.md) can override it for a calling module, and an explicit `TimeOut=` in [`RpcPortBinding`](RpcPortBinding.md) takes precedence over both. Restart affected processes after changing the default.

This setting changes compatibility and timing behavior. It does not grant endpoint access, block an endpoint, or provide a firewall.

In SandMan, the control is under **Sandbox Options > Various Options > Compatibility** and is labeled:

> Disable the use of RpcMgmtSetComTimeout by default (this may resolve compatibility issues)

The checkbox is inverted relative to the setting:

- selected writes `RpcMgmtSetComTimeout=n`;
- cleared removes the unqualified box override, so an inherited value can apply. Program-specific entries are preserved.

## Version history

- **Changed in 0.7.0 / 5.48.0:** The default became `n`.
- **Changed in 0.7.1 / 5.48.5:** The default returned to `y`.

See [RPC Compatibility](RpcCompatibility.md).
