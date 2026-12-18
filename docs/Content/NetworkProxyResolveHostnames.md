# Network Proxy Resolve Hostnames

<div id="networkproxyresolvehostnames"></div>

`NetworkProxyResolveHostnames` is a build-dependent switch for tracking hostname lookups in a sandboxed process using [`NetworkUseProxy`](NetworkUseProxy.md). It does not provide remote DNS in the standard build.

## Syntax

```ini
NetworkProxyResolveHostnames=(y|n)
```

> [!NOTE]
> The `PROXY_RESOLVE_HOST_NAMES` build flag is not enabled in the standard upstream build. SandMan does not expose this option.

The guarded code defaults to `n`. With `y` and proxying active, it hooks `GetAddrInfoW`, calls the normal resolver and records a hostname for the returned address.[^1] This is not a guarantee that DNS queries go through the proxy. The proxy server's own hostname is also resolved locally.

See [Proxy Support](../PlusContent/ProxySupport.md).

[^1]: [Guarded resolver hook](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/net.c#L3135-L3165).
