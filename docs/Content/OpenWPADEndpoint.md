# Open WPAD Endpoint

<div id="openwpadendpoint"></div>

`OpenWPADEndpoint` relaxes Sandboxie's Web Proxy Auto-Discovery (WPAD) request filtering for compatibility. Introduced in 1.15.0 / 5.70.0.

## Syntax

```ini
OpenWPADEndpoint=(y|n)
```

This box-wide setting defaults to `n` and has no executable selector. When the Windows `WinHttpAutoProxySvc` endpoint is resolved, SbieSvc normally submits the shipped [`RpcPortFilter`](RpcPortFilter.md) list for proxy settings, policy and saved credentials. With `y` it omits that list. The driver stores filters at initial registration, not every time a port name is refreshed.

> [!WARNING]
> Omitting the filter can allow changes to host proxy settings that Sandboxie would otherwise deny.

## Usage

```ini
[DefaultBox]
OpenWPADEndpoint=y
```

This requests registration without the WPAD filter. It does not grant Internet access, set a proxy or bypass IPC policy. Configure it before starting affected programs. Restarting one application may not rebuild a shared registration.

See [System Endpoints](SystemEndpoints.md).
