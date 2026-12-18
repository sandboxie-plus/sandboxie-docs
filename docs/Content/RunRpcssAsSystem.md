# Run Rpcss As System

<div id="runrpcssassystem"></div>

`RunRpcssAsSystem` starts the sandbox-associated RpcSs process from a SYSTEM source token. It was introduced in 0.9.7 / 5.52.1.

## Syntax

```ini
RunRpcssAsSystem=(y|n)
```

The box-wide switch defaults to `n`.

## Usage

```ini
[DefaultBox]
RunRpcssAsSystem=y
```

The default is `n`. An explicit `y` makes SbieSvc duplicate its SYSTEM source token for the sandboxed RpcSs launch. The resulting `SandboxieRpcSs` process remains associated with the sandbox; this setting does not start or adopt the unsandboxed host RpcSs service.

> [!WARNING]
> Starting sandboxed RpcSs from a SYSTEM source token increases the consequences of access that remains open to that process. Use this compatibility option only when required. It does not, by itself, remove RpcSs from the sandbox.

### Application Compartment and OriginalToken

Current service-launch logic can select the same SYSTEM-source path automatically when both of the following are true:

1. the caller is in Application Compartment mode or `OriginalToken=y` is configured; and
2. either `MsiInstallerExemptions=y` or `RunServicesAsSystem=y` is enabled.

Application Compartment alone therefore does not automatically make sandboxed RpcSs use a SYSTEM source token.

Sandboxed DcomLaunch is started through the sandboxed RpcSs/server flow. The explicit token-source decision above is made for the RpcSs launch; it should not be generalized into a separate, identical DcomLaunch token-selection rule.

### SandMan control

The control is under **Sandbox Options > Security Options > Advanced Security** with the label:

> Start the sandboxed RpcSs as a SYSTEM process (not recommended)

SandMan loads this checkbox from the explicit `RunRpcssAsSystem` value. In Application Compartment mode, it disables the direct control when either broad `RunServicesAsSystem` behavior or `MsiInstallerExemptions` already causes the automatic runtime condition described above.

For binding resolution, endpoint filtering, timeout behavior, and sandboxed RpcSs startup architecture, see [RPC Compatibility](RpcCompatibility.md).

Checking the control writes `y`; clearing it removes the box override. Restart the sandboxed process tree to apply the choice to a new RpcSs instance.

See [Sandboxed Services](SandboxedServices.md).
