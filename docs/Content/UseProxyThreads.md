# Use Proxy Threads

<div id="useproxythreads"></div>

`UseProxyThreads` switches supported SOCKS5 connections to an experimental in-process TCP relay. Introduced in 1.15.12 / 5.70.12, this compatibility mode is off by default.

## Syntax

```ini
UseProxyThreads=(y|n)
```

The box-wide setting applies only after [`NetworkUseProxy`](NetworkUseProxy.md) has initialized proxying. Sandboxie checks for a Developer or Eternal certificate before reading it. SandMan limits the checkbox to those types as well.

## Usage

```ini
[DefaultBox]
UseProxyThreads=y
```

The application connects to a local relay for each proxied connection. A worker thread connects to the SOCKS server and relays data. Set `n` to return to the normal socket path. Restart affected processes after changing the option.

Use this only for compatibility, not to improve performance or privacy. The worker opens a separate connection; do not assume the same source-address binding as on the normal path.

See [Proxy Support](../PlusContent/ProxySupport.md).
