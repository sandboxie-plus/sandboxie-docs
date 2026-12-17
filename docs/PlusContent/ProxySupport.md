# Proxy Support

## Overview

For matching processes, Sandboxie redirects supported Winsock TCP connection paths through a selected SOCKS5 proxy. Standard intercepted paths include `connect`, `WSAConnect`, and `ConnectEx`, although this list should not be treated as an exhaustive API contract.

The feature implements the SOCKS5 `CONNECT` command for IPv4 and IPv6 TCP destinations. It supports SOCKS5 connections without authentication and with username/password authentication.

It does not provide SOCKS4, SOCKS4a, HTTP `CONNECT`, generic HTTP or HTTPS proxying, SOCKS5 `BIND`, SOCKS5 `UDP ASSOCIATE`, or UDP proxying. UDP send and receive paths are not routed through SOCKS5. The feature is not a VPN and does not transparently cover networking mechanisms that bypass the intercepted Winsock paths.

## SandMan configuration

In Sandboxie Plus, open **Sandbox Options > Network Options > Internet Proxy**. There is no single master checkbox. Proxy rules can be added, removed, enabled or disabled, and reordered.

The rule list contains fields for the program, proxy address, port, authentication mode, login, password, and bypass addresses. The proxy-address column is currently labelled **IP**, but it also accepts a hostname.

## NetworkUseProxy syntax

[`NetworkUseProxy`](../Content/NetworkUseProxy.md) defines a SOCKS5 server, optional authentication and destination exceptions. It requires an active certificate with advanced network support. Use the setting reference for complete syntax and examples.

## Application matching

Sandboxie selects a proxy per program and address family. Program-specific choices outrank box-wide defaults; repeated entries are not a failover list.

## IPv4 and IPv6

Sandboxie needs a matching proxy endpoint for each destination family. A dual-stack hostname can supply both. A missing family does not trigger a direct retry when a valid rule was selected.

## Authentication and credentials

Each proxy rule can use SOCKS5 without authentication or SOCKS5 username/password authentication. SandMan accepts the login and password and handles their serialization into the sandbox configuration.

Proxy credentials stored in Sandboxie configuration should be treated as configuration secrets and protected accordingly. The configuration is not a secure credential vault and may contain either an encoded/encrypted password representation or a plaintext fallback. For manually written entries, do not assume that arbitrary delimiter or quote characters are safely escaped, and do not rely on arbitrary credential characters being encoded as UTF-8.

## Bypass addresses

Localhost and destinations listed in `Bypass` connect directly, subject to separate network policy. See [`NetworkUseProxy`](../Content/NetworkUseProxy.md) for address and range examples.

## Failure behavior

After proxy selection, a failed connection, authentication or negotiation is reported to the application rather than retried directly. In contrast, if no valid rule matches, proxying may never start. Apply independent network restrictions when direct traffic must be prevented.

## Security and privacy limitations

SOCKS proxying is implemented through user-mode interception in SbieDll. It reduces direct TCP connections for matching applications that use the supported intercepted Winsock paths, but it is not a firewall and does not automatically create Windows Filtering Platform (WFP) rules.

Applications or components that bypass those paths, including code using other low-level networking mechanisms, may not be redirected. Proxying should also not be treated as a guarantee that application or proxy-related DNS lookups occur remotely.

For stronger control over direct traffic, combine proxy configuration with appropriate [WFP and network-access rules](WFPSupport.md). A network-layer filter observes the actual connection to the proxy endpoint, not the final destination carried inside the SOCKS session.

## Advanced and experimental settings

### NetworkProxyResolveHostnames

[`NetworkProxyResolveHostnames`](../Content/NetworkProxyResolveHostnames.md) is inactive in standard builds. Do not rely on it for remote DNS.

### UseProxyThreads

[`UseProxyThreads`](../Content/UseProxyThreads.md) is an experimental local relay for rare compatibility cases. It requires a Developer or Eternal certificate and may change source-address binding behavior.

## Interaction with binding and network policy

Source-address or adapter binding is evaluated before the normal SOCKS proxy connection. An unavailable strict binding can therefore prevent connection to the proxy. Detailed binding behavior is documented under [Bind Adapter](../Content/BindAdapter.md) and [Bind Adapter IP](../Content/BindAdapterIP.md).

Without WFP enforcement, Sandboxie's user-mode destination policy evaluates the original destination before proxy redirection. With WFP enforcement, the network stack observes the actual connection to the proxy endpoint rather than the destination encapsulated in the SOCKS session. Enabling a proxy does not automatically add WFP rules that block direct connections.

## Applying configuration changes

`NetworkUseProxy` rules are initialized when a sandboxed process initializes Winsock. After changing proxy rules, restart affected sandboxed processes to ensure that the new configuration is used. Changes to `UseProxyThreads` also require restarting the affected process. A SandMan or Sandboxie service restart should not normally be necessary.

## Sandboxie Plus and Classic

The proxy runtime is implemented in shared SbieDll code. SandMan provides the current proxy configuration interface. Sandboxie Control Classic can consume compatible manually configured settings through the shared runtime where the feature is available, but it does not provide the equivalent modern proxy interface.

See [Feature Comparison](../Content/FeatureComparison.md) for the project's current feature-availability overview.

## Version history

- **1.14.0 / 5.69.0:** Added SOCKS5 proxy support and authentication.
- **1.14.5 / 5.69.5:** Added destination bypass/exclusion support.
- **1.15.9 / 5.70.9:** Changed address-family handling so a missing IPv4 or IPv6 proxy endpoint does not fall back to a direct connection for that family.
- **1.15.12 / 5.70.12:** Added proxy-server hostname support and the experimental relay-thread mode.
- **1.18.1 / 5.73.1:** Fixed additional SOCKS5 credential encoding, length validation, encrypted credential decoding, and data-transfer issues.

## Related pages

- [SBIE2360: SOCKS5 proxy injection failure](../Content/SBIE2360.md)

- [WFP Support](WFPSupport.md)
- [Bind Adapter](../Content/BindAdapter.md)
- [Bind Adapter IP](../Content/BindAdapterIP.md)
- [Feature Comparison](../Content/FeatureComparison.md)
