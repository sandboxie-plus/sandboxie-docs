# RPC Port Binding Svc

<div id="rpcportbindingsvc"></div>

`RpcPortBindingSvc` maps a logical port identifier to a Windows service for dynamic endpoint lookup. Introduced in 0.7.3 / 5.49.5.

## Syntax

```ini
RpcPortBindingSvc=<port-id>,<service-name>
```

The identifier must match `Resolve=` in [`RpcPortBinding`](RpcPortBinding.md). The service uses the first matching mapping for that identifier, ignoring case. [`RpcPortBindingIfId`](RpcPortBindingIfId.md) takes precedence over [`RpcPortBindingSvc`](RpcPortBindingSvc.md); a failed interface lookup does not trigger a second lookup by service name.

## Usage

```ini
[DefaultBox]
RpcPortBindingSvc=WPAD,WinHttpAutoProxySvc
```

SbieSvc queries the running `WinHttpAutoProxySvc` process and asks the driver for its current dynamic RPC port. Use the service name, not its display name or executable. This mapping does not start the service. This is an example from the shipped template, not an extra entry needed for normal operation. Without a mapping, an ordinary custom identifier cannot be resolved. Prefer maintained templates because Windows endpoints can change.

See [RPC Compatibility](RpcCompatibility.md).
