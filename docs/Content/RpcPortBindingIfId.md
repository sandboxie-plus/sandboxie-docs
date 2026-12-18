# RPC Port Binding If ID

<div id="rpcportbindingifid"></div>

`RpcPortBindingIfId` maps a logical port identifier to an RPC interface UUID for dynamic endpoint lookup. Introduced in 0.7.3 / 5.49.5.

## Syntax

```ini
RpcPortBindingIfId=<port-id>,{<interface-uuid>}
```

The identifier must match `Resolve=` in [`RpcPortBinding`](RpcPortBinding.md). The service uses the first matching mapping for that identifier, ignoring case. [`RpcPortBindingIfId`](RpcPortBindingIfId.md) takes precedence over [`RpcPortBindingSvc`](RpcPortBindingSvc.md); a failed interface lookup does not trigger a second lookup by service name.

## Usage

```ini
[DefaultBox]
RpcPortBindingIfId=GamePort,{88ABCBC3-34EA-76AE-8215-767520655A23}
```

SbieSvc asks the Windows endpoint mapper for this interface across versions and selects the first suitable `LRPC-` endpoint. This UUID identifies an interface, not the object UUID matched by the binding preset. This is an example from the shipped template, not an extra entry needed for normal operation. Without a mapping, an ordinary custom identifier cannot be resolved. Prefer maintained templates because Windows endpoints can change.

See [RPC Compatibility](RpcCompatibility.md).
