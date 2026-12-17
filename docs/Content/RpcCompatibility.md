# RPC Compatibility

Sandboxie includes compatibility handling for applications that use Windows Remote Procedure Call (RPC). This handling helps sandboxed processes construct suitable bindings, resolve dynamic local endpoints, apply communication-timeout adjustments, and connect to selected host services without replacing the Windows RPC runtime.

These mechanisms are not a general RPC firewall. Generic IPC reachability, Windows access checks, endpoint-specific request filtering, and the identity of sandboxed service processes are separate parts of the overall model.

## Architecture overview

RPC compatibility spans several Sandboxie components:

```text
sandboxed application
        |
        v
SbieDll RPC binding interception
        |
        +-- optional binding preset and timeout decision
        |
        +-- optional dynamic endpoint request
                    |
                    v
             SbieSvc endpoint mapper helper
                    |
                    +-- Windows endpoint mapper or service process lookup
                    |
                    v
             SbieDrv dynamic-port registration and optional filter
                    |
                    v
             Windows RPC endpoint
```

Built-in templates provide the maintained mappings required by supported compatibility cases. Endpoint-specific security behavior for LSA, SAM, WPAD, and related services is documented under [System Endpoints](SystemEndpoints.md).

## RPC binding presets

[`RpcPortBinding`](RpcPortBinding.md) matches a calling module and either an object UUID or a complete string binding. A preset can supply an endpoint, adjust the timeout, or both. An unmatched preset does not deny access.

In short: **object UUID = which object; interface UUID = which operations; string binding = how to reach it.**

### Dynamic endpoint mappings

For `Resolve=`, SbieSvc looks for [`RpcPortBindingIfId`](RpcPortBindingIfId.md) first (Windows endpoint mapper) or, if absent, [`RpcPortBindingSvc`](RpcPortBindingSvc.md) (service process lookup). Prefer the maintained mappings.

## Dynamic-port filtering

[`RpcPortFilter`](RpcPortFilter.md) identifies requests to deny when a dynamic port is registered globally. The label is informational. Prefer maintained templates because these numbers depend on the protocol and version. See [System Endpoints](SystemEndpoints.md) for filter exceptions.

## RPC communication timeout

[`RpcMgmtSetComTimeout`](RpcMgmtSetComTimeout.md) sets the process default, normally enabled. Adjusting the timeout changes compatibility and timing, not endpoint access.

### Calling-module override

[`UseRpcMgmtSetComTimeout`](UseRpcMgmtSetComTimeout.md) overrides the process default for an identified caller. A matching binding preset wins only if it specifies `TimeOut=`.

## Sandboxed RpcSs startup

Sandboxie normally starts its sandbox-associated RpcSs when a process needs the sandboxed endpoint mapper. That RpcSs can in turn start the sandboxed DcomLaunch process through the special server-start flow. These are Sandboxie service executables associated with the box, not the unsandboxed host service instances.

[`NoSandboxieRpcSs`](NoSandboxieRpcSs.md) suppresses this special startup path. It does not disable Windows RPC.

The identity used to launch sandboxed RpcSs is controlled separately. See [Sandboxed Services](SandboxedServices.md#runrpcssassystem).

## Applying changes

RPC timeout defaults are initialized in each sandboxed process, while module-specific binding decisions are made as bindings are created. Dynamic endpoints are also resolved and registered as needed. Restart affected sandboxed processes, or recreate the sandboxed process tree, after changing these settings so existing bindings and cached endpoint information are not reused.

Changes to the RpcSs launch identity require restarting the sandboxed RpcSs process. A SandMan, SbieSvc, or driver restart is not normally required solely for these configuration changes.

## Version history

| Setting or mechanism | Introduced |
| --- | --- |
| `RpcMgmtSetComTimeout` | 0.6.7 / 5.47.1 |
| `UseRpcMgmtSetComTimeout` | 0.7.1 / 5.48.5 |
| `RpcPortBinding`, `RpcPortBindingIfId`, and `RpcPortBindingSvc` | 0.7.3 / 5.49.5 |
| `NoSandboxieRpcSs` | 1.5.0 / 5.60.0 (catalog date) |
| `RpcPortFilter` | 1.14.2 / 5.69.2 |

## Related pages

- [System Endpoints](SystemEndpoints.md)
- [Sandboxed Services](SandboxedServices.md)
- [Open IPC Path](OpenIpcPath.md)
- [Closed IPC Path](ClosedIpcPath.md)
- [Sandboxie Ini](SandboxieIni.md)
