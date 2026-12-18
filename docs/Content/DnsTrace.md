# DNS Trace

<div id="dnstrace"></div>

`DnsTrace` records intercepted Winsock service lookups for sandboxed processes. It was introduced in 1.14.0 / 5.69.0.

## Syntax

```ini
DnsTrace=<nonempty value>
```

The option is off when absent. The DLL tests the first value for nonempty text in a four-character buffer, not for a Boolean or an access filter. Even `n` enables it. Remove the entry to turn it off and check for inherited values.

## Usage

```ini
[DefaultBox]
DnsTrace=y
```

Trace Logging can show request names, IPv4 and IPv6 results, errors, completion and responses affected by `NetworkDnsFilter`.

It does not trace every DNS API, capture DNS packets, or cover applications that use their own direct resolver. Queried hostnames and returned addresses may appear in the Trace Log, so review trace output before sharing it. `DnsTrace` does not enable `NetworkDnsFilter`.

See also: [Sandboxie Trace](SandboxieTrace.md).
