# Disable COM Proxy

<div id="disablecomproxy"></div>

`DisableComProxy` disables Sandboxie's COM proxy path for sandboxed programs. Introduced in 0.9.7 / 5.52.1.

## Syntax

```ini
DisableComProxy=(y|n)
```

The box-wide default is `n`. This allows normal proxy handling where applicable. Open-COM mode can already skip that handling independently.

## Usage

```ini
[DefaultBox]
DisableComProxy=y
```

Sandboxie skips the proxy path for affected COM activations. Applications relying on the proxy may fail to create objects. The OLE initialization path also skips the drag-and-drop hooks used by [`UseDragDropHack`](UseDragDropHack.md). Restart sandboxed programs to reinitialize COM handling.

This option does not add IPC access rules or grant Windows permissions. It is not a general way to allow or deny COM.

See [RPC Compatibility](RpcCompatibility.md).
