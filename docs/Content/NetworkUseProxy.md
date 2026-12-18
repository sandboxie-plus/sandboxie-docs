# Network Use Proxy

<div id="networkuseproxy"></div>

`NetworkUseProxy` routes supported Winsock TCP connections through a SOCKS5 proxy. Introduced in 1.14.0 / 5.69.0, it requires an active certificate with the advanced network feature. No proxy is selected by default.

## Syntax

```ini
NetworkUseProxy=[<program>,]Address=<proxy-address>;Port=<port>[;Auth=(Yes|No)][;Login=<user>][;(Password=<password>|EncryptedPW=<value>)][;Bypass=<address-or-range>[,<address-or-range>...]]
```

Specify the proxy server's listening TCP port (normally 1 to 65535). The proxy address may be an IPv4 address, an IPv6 address, or a hostname. When a hostname identifies the SOCKS server, Sandboxie resolves it locally while initializing the proxy configuration. Using a hostname for the proxy server does not hide that DNS lookup.

Use `*` for all programs. If you omit the selector, the rule must contain no commas: the parser treats everything before the first comma as a program selector, even inside a bypass list. Use positive program selectors; proxy selection skips the negated match level.

An exact executable match takes priority over a global rule. For the same address family and specificity, the first applicable valid rule is used.

Repeated rules do not provide failover, round-robin selection, or load balancing. Use separate executable-specific rules when different applications in the same sandbox need different proxies.

Authentication defaults to off. With `Auth=Yes`, `Password` takes precedence over `EncryptedPW`. The parser rejects a login or plaintext password longer than 255 characters. Protect the configuration as a secret; let SandMan serialize credentials rather than relying on arbitrary delimiters or character encodings.

## Usage

```ini
[DefaultBox]
NetworkUseProxy=*,Address=192.0.2.10;Port=1080;Auth=No
```

This sends supported TCP connections from all programs through the example proxy. Replace the address with your server. For authenticated access from one browser, the stored form looks like this:

```ini
[DefaultBox]
NetworkUseProxy=browser.exe,Address=proxy.example;Port=1080;Auth=Yes;Login=user;EncryptedPW=<value>
```

SandMan normally creates and serializes these entries, including the stored password value. Users generally do not need to construct `EncryptedPW` manually.

The optional `Bypass` field accepts destination IP addresses and IP ranges separated by commas:

```ini
[DefaultBox]
NetworkUseProxy=*,Address=192.0.2.10;Port=1080;Auth=No;Bypass=127.0.0.1,192.168.0.0-192.168.255.255
```

Destinations matching a bypass entry are connected without using the SOCKS proxy. Localhost destinations are also not redirected through the proxy. This intentional direct-routing behavior matters when proxy-only connectivity is expected.

Bypass handling does not override independent Sandboxie network-blocking rules. A separately blocked destination remains subject to that policy.

## Limits

Proxy selection is address-family aware:

- An IPv4 destination requires an applicable IPv4 proxy endpoint.
- An IPv6 destination requires an applicable IPv6 proxy endpoint.

An IPv4 proxy endpoint is not automatically used for IPv6 destinations, or vice versa. If a valid proxy configuration exists but no proxy endpoint is available for the destination's address family, Sandboxie fails the connection instead of connecting directly to the original destination.

A proxy hostname that resolves to both IPv4 and IPv6 addresses can provide an endpoint for each family.

After Sandboxie selects a valid proxy rule, failure to connect to the proxy, authentication or SOCKS negotiation failure, destination rejection, or absence of a proxy endpoint for the required address family does not cause it to retry the original destination directly. The application receives a connection failure; the exact Winsock error can vary by failure path.

However, an entirely invalid proxy configuration may result in proxying not being enabled, allowing connections to continue normally. Proxy configuration alone must therefore not be treated as an unconditional fail-closed privacy mechanism. If direct connections must be prevented, apply separate network-layer restrictions in addition to the proxy rules.

If the required certificate feature is missing after a valid rule is selected, Sandboxie reports `SBIE6009` and clears the proxy endpoints. This differs from having no matching valid rule.[^1] Restart affected programs after edits. UDP is not proxied, and DNS lookups may remain local.

See [Proxy Support](../PlusContent/ProxySupport.md).

[^1]: [Proxy selection and certificate check](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/net.c#L2194-L2254).
