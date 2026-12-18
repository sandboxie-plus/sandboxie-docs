# RPC Port Filter

<div id="rpcportfilter"></div>

`RpcPortFilter` asks Sandboxie to deny selected request IDs on a dynamically registered RPC port. Introduced in 1.14.2 / 5.69.2.

## Syntax

```ini
RpcPortFilter=<port-id>,<message-id>[,<function-name>]
```

Repeat the setting for multiple requests. Use the logical port ID from [`RpcPortBinding`](RpcPortBinding.md) and a decimal message ID stored as a byte (0 to 255). The optional function name is only a label. Without applicable entries, this list supplies no filter.

## Usage

```ini
[DefaultBox]
RpcPortFilter=WPAD,2,AutoProxySaveProxyCredentials
```

This shipped entry asks the driver to deny request 2 on the resolved WPAD port. [`OpenWPADEndpoint`](OpenWPADEndpoint.md) can suppress submission of the WPAD list. SbieSvc registers these ports globally. The driver stores the filter when it creates the registration; a subsequent lookup of the same ID updates the name without replacing that list.[^1] Do not assume a box-local edit immediately changes an existing registration.

> [!WARNING]
> The request identifiers used by `RpcPortFilter` are protocol- and version-sensitive implementation details. Incorrect values can block legitimate RPC activity. Prefer Sandboxie's maintained templates instead of inventing entries or copying message identifiers as though they were a stable RPC authorization API.

See [RPC Compatibility](RpcCompatibility.md).

[^1]: [Driver registration of dynamic ports](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/ipc_port.c#L673-L719).
