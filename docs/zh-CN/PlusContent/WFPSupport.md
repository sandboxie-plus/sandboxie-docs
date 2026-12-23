# WFP（Windows 过滤平台）支持

Sandboxie 可通过驱动程序中的 Windows 过滤平台（WFP）标注（callout）强制执行网络策略。未启用 WFP 时，SbieDll 的用户态 Winsock 挂钩也能在受支持的路径上应用相同的 [NetworkAccess 规则](../Content/NetworkAccess.md)。WFP 针对绕过用户态挂钩的代码提供了更强的强制隔离边界，而其他 Sandboxie 与 Windows 网络控制机制仍相互独立。

## 启用 WFP {#enabling-wfp}

[`NetworkEnableWFP`](../Content/NetworkEnableWFP.md) 是全局开关，默认关闭。启用该开关会注册驱动标注，但具体放行或拦截策略仍取决于各沙盒与程序配置。

## WFP 强制执行路径

Sandboxie 在 WFP 的 `ALE_AUTH_CONNECT` 和 `ALE_AUTH_RECV_ACCEPT` 授权层同时注册 IPv4 与 IPv6 标注。对于受跟踪的沙盒进程，这分别提供了出站连接策略路径与入站接收/接受策略路径。下文所述的用户态过滤器主要覆盖出站规则路径，不应视作具备同等的入站覆盖范围。

WFP 进程状态包含全局互联网拦截、独立的回环（loopback）拦截以及该进程的 `NetworkAccess` 规则。共享规则解析器支持 `Any`、`TCP`、`UDP` 和 `ICMP`，WFP 会将流量协议传给该比较器。实际覆盖范围仍取决于 Windows 过滤层及流量类型，并不保证涵盖所有原始套接字或 ICMP/ICMPv6 路径。`Protocol=ICMPv6` 不是已定义的规则关键字。

## NetworkAccess 规则

`NetworkAccess` 向 WFP 与受支持的用户态路径所共用的规则引擎提供程序、地址、端口、协议以及 Allow/Block 规则。规则集中未命中任何规则的流量默认放行。如需通过该规则引擎实现默认拒绝，请先添加一条宽泛的 Block 规则，再添加相应的精细 Allow 规则。

[Network Access](../Content/NetworkAccess.md) 页面详细说明了语法与精确比较顺序。`Block` 并非在所有情况下都压过 `Allow`，引擎会先比较程序与端点的具体程度。以下是一个由模板提供的规则示例：

```ini
NetworkAccess=*,Block;Port=137,138,139,445
```

该条规则是由 `BlockPorts` 模板提供的 `NetworkAccess` 规则，而非已移除的旧版 `BlockPort=` 设置。

## AllowNetworkAccess {#allownetworkaccess}

[`AllowNetworkAccess`](../Content/AllowNetworkAccess.md) 默认值为 `y`。在 WFP 下，设为 `n` 会直接对该进程套用全局网络阻止，而不走常规 `NetworkAccess` 规则列表（除非进程获得运行时豁免）。普通的 Allow 规则无法解除此阻止。

## 用户态过滤

未由 WFP 接管过滤时，SbieDll 会加载相同的 `NetworkAccess` 规则，并通过拦截 Winsock 操作（包括主要的出站 TCP 连接与 UDP 发送路径）来应用规则。用户态机制可能被刻意绕过或摘除挂钩的代码规避，也不保证覆盖所有网络 API、原始数据包路径或 ICMP 操作。

## WFP 与网络设备阻止

启用 WFP 后，SandMan 的网络访问选项会提供 **允许访问**、**阻止访问 - 使用 Windows 筛选平台 (WFP)** 和 **阻止访问 - 禁止访问网络设备** 三种选择。网络设备阻止依赖资源/设备访问限制，与 WFP 标注及 `NetworkAccess` 规则选择相互独立；启用 WFP 并不会移除此类设备限制。

WFP 还会独立跟踪 [BlockLocalLoop](../Content/BlockLocalLoop.md)。即使某条普通 `NetworkAccess` Allow 规则本会匹配，回环阻止仍可拒绝本地回环流量。

## SandMan 界面配置

请使用[程序限制](ProcessRestrictions.md)控制哪些程序能够访问网络，使用 **网络防火墙** 限制它们的连接目标。防火墙中的 Allow 规则不会解除全局程序阻止。

规则编辑器位于 **沙盒选项 > 网络选项 > 网络防火墙**，提供程序、操作、协议、IP/地址和端口字段，协议测试选择器包含 `Any`、`TCP`、`UDP` 和 `ICMP`。测试控件用于评估针对目标程序与端点最终生效的规则，不会发起实际网络 I/O。

![SandMan 网络防火墙规则编辑器](../Media/WFP_Rule_Editor.png)

## 应用更改与失败处理

Sandboxie 可通过配置更新路径为已受跟踪的 WFP 进程重建 `NetworkAccess` 与 WFP 规则状态，因此并非所有规则修改都需要重启进程。修改 `NetworkEnableWFP` 本身会切换底层强制架构，建议重启受影响的沙盒应用程序以保证 SbieDll 侧模式一致；通常无需重启计算机。

如果重建进程规则集时加载 WFP 规则失败，Sandboxie 可能会为该进程设置更严格的全局互联网阻止，而非默认放行；关键 WFP 初始化失败也可能导致进程无法正常启动或过滤。但这并不构成所有可能 WFP 故障场景下的绝对失败关闭（fail-closed）保证。

## 与其他防火墙共存

Sandboxie 的 WFP 标注可与 Windows 防火墙及其他 WFP 程序共存。最终实际效果取决于系统中已安装的其他过滤器、各自所在的层与权重以及 Windows 过滤平台仲裁机制，因此无法保证与每一款第三方防火墙完全兼容。

## 相关页面

- [网络访问](../Content/NetworkAccess.md)
- [阻止本地回环](../Content/BlockLocalLoop.md)
- [互联网访问提示](../Content/PromptForInternetAccess.md)
- [代理支持](ProxySupport.md)
