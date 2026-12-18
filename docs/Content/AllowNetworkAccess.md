# Allow Network Access

<div id="allownetworkaccess"></div>

`AllowNetworkAccess` controls the blanket network block for a program or sandbox. It defaults to `y` and can also be set globally. The 0.9.0 / 5.51.0 pre-release introduced this option.

## Syntax

```ini
AllowNetworkAccess=[<program>,](y|n)
```

Use `n` to request a blanket block under [`NetworkEnableWFP`](NetworkEnableWFP.md). A matching `y` avoids that block but does not override [`NetworkAccess`](NetworkAccess.md) rules, network-device restrictions or other filters. Without WFP, the Winsock rule engine does not apply the same blanket gate. The setting is also consulted separately for some IP Helper requests.

## Usage

```ini
[GlobalSettings]
AllowNetworkAccess=n

[DefaultBox]
AllowNetworkAccess=program.exe,y
```

With WFP active, the global rule requests a blanket block. The executable exception lets `program.exe` in DefaultBox use the ordinary rules instead. Use an unqualified `AllowNetworkAccess=y` for a box-wide exception, or `AllowNetworkAccess=program.exe,n` to restrict one program in an otherwise allowed box.

Under WFP, a tracked process without a runtime Internet-access exemption gets a blanket BlockInternet state when its effective `AllowNetworkAccess` value is `n`. That blanket state is applied instead of evaluating its normal `NetworkAccess` rule list. Thus `AllowNetworkAccess=n` is not equivalent to `NetworkAccess=*,Block`, and a `NetworkAccess=program.exe,Allow` rule does not necessarily lift it. An applicable `AllowNetworkAccess=...,y` choice or runtime exemption is the relevant way to avoid the blanket gate.

SandMan may generate process-group configuration for its Internet Access choices. Interactive decisions described in [Prompt For Internet Access](PromptForInternetAccess.md) can grant a process-instance runtime exception; that approval is not a persistent `NetworkAccess` rule.

See [WFP Support](../PlusContent/WFPSupport.md).
