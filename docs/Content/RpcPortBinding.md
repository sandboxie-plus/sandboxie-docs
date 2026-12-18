# RPC Port Binding

<div id="rpcportbinding"></div>

`RpcPortBinding` selects an RPC endpoint or timeout preset by calling module and binding identifier. Introduced in 0.7.3 / 5.49.5.

## Syntax

```ini
RpcPortBinding=<module>,<identifier>[,Resolve=<port-id>][,IpcPort=<endpoint>][,TimeOut=(y|n)]
```

Supply at least one option. For `RpcBindingCreateW`, match the object UUID in braces. Endpoint substitution requires a local RPC binding without an existing endpoint. For `RpcBindingFromStringBindingW`, match the complete binding string, using single quotes around a pattern containing commas. A later matching preset of equal module specificity replaces the earlier preset. With no match, normal binding continues.

`Resolve` requests a lookup through [`RpcPortBindingIfId`](RpcPortBindingIfId.md) or [`RpcPortBindingSvc`](RpcPortBindingSvc.md). `IpcPort` supplies an endpoint directly if none was obtained. `TimeOut` overrides [`UseRpcMgmtSetComTimeout`](UseRpcMgmtSetComTimeout.md); omit it to retain the existing decision.

## Usage

```ini
[DefaultBox]
RpcPortBinding=WinHttp.dll,'ncalrpc:',Resolve=WPAD,TimeOut=y
RpcPortBinding=resourcepolicyclient.dll,{00000000-0000-0000-0000-000000000000},Resolve=GamePort
RpcPortBinding=wdmaud2.drv,ncalrpc:,IpcPort=MidiSrvClientRpc
```

These maintained presets illustrate string matching, object matching and a fixed endpoint. The first asks for WPAD and enables the timeout adjustment. The second requests GamePort without changing that adjustment. The third supplies a MIDI endpoint directly. Prefer the shipped templates over copying version-sensitive endpoint details.

See [RPC Compatibility](RpcCompatibility.md).
