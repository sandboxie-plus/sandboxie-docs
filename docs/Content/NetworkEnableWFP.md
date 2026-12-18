# Network Enable WFP

<div id="networkenablewfp"></div>

`NetworkEnableWFP` switches on Sandboxie's Windows Filtering Platform (WFP) component for the system. Set it only in `[GlobalSettings]`. The 0.9.0 / 5.51.0 pre-release introduced this option.

## Syntax

```ini
NetworkEnableWFP=(y|n)
```

The default is `n`. Without WFP, Sandboxie can still apply [`NetworkAccess`](NetworkAccess.md) rules through supported user-mode Winsock hooks. Those hooks do not provide the driver's inbound filtering coverage.

## Usage

```ini
[GlobalSettings]
NetworkEnableWFP=y
```

The driver registers IPv4 and IPv6 connection and receive/accept callouts. Each tracked sandboxed process still uses its own policy. Enabling WFP alone does not block all traffic. See [`AllowNetworkAccess`](AllowNetworkAccess.md) for the blanket block.

Current builds can load or unload the WFP component during configuration reconfiguration, so a Windows reboot or driver reload is not required solely to toggle `NetworkEnableWFP`. Restart affected sandboxed processes after changing this global mode so their SbieDll network path is initialized consistently for either WFP or user-mode filtering. Do not assume already-running processes automatically switch enforcement paths completely.

See [WFP Support](../PlusContent/WFPSupport.md).
