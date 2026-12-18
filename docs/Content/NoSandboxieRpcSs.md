# No Sandboxie RPCSS

<div id="nosandboxierpcss"></div>

`NoSandboxieRpcSs` suppresses the special startup path for the sandbox's RpcSs and DcomLaunch processes. The setting catalog lists it from 1.5.0 / 5.60.0.[^1]

## Syntax

```ini
NoSandboxieRpcSs=(y|n)
```

This internal compatibility setting defaults to `n`. With `y`, the helper returns before starting RpcSs for the endpoint mapper or DcomLaunch for the activation request from RpcSs. It does not stop existing services, disable host RPC, or disable [`RpcPortBinding`](RpcPortBinding.md).

Applications that need these sandboxed services may fail to initialize. This is not a general RPC blocking option or a supported way to change service identity. See [Sandboxed Services](SandboxedServices.md).

See [RPC Compatibility](RpcCompatibility.md).

[^1]: [Upstream setting catalog](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/install/SbieSettings.ini#L3641-L3651).
