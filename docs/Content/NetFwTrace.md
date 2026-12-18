# Net Fw Trace

<div id="netfwtrace"></div>

`NetFwTrace` enables selected DLL firewall and BindIP diagnostics in sandboxed programs. It was introduced in 0.9.0 / 5.51.0.

## Syntax

```ini
NetFwTrace=<nonempty value>
```

The option is off when absent. The DLL tests the first value for nonempty text in a four-character buffer, not for a Boolean or an access filter. Even `n` enables it. Remove the entry to turn it off and check for inherited values.

## Usage

```ini
[DefaultBox]
NetFwTrace=*
```

SandMan writes this value for **Network Firewall** tracing. The DLL can log network-rule decisions with the address, port and protocol, and `BindIP;` messages about address selection when binding sockets.

> [!NOTE]
> The driver reads the trace flags, but its WFP traffic logging block is disabled. This is not packet capture or a complete log of firewall decisions.

See also: [Sandboxie Trace](SandboxieTrace.md).
