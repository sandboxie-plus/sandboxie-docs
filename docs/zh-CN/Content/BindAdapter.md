# 绑定适配器

*BindAdapter* 与 *BindAdapterIP* 为沙盒化进程中受支持的套接字操作选择本地网络接口。该绑定由 SbieDll 通过拦截 Winsock 操作实现；它不是防火墙，也不是通用的网络执行边界。

对于匹配的进程，Sandboxie 可以把受支持的 IPv4 与 IPv6 套接字路径绑定到某个命名适配器所关联的地址，或绑定到所配置的本地 IP 地址。常规的被拦截路径包括连接、数据报收发以及相关的 Winsock 扩展路径，但绕过这些路径的软件不在本功能的作用范围内。

<div id="choosing-a-binding-method"></div>

## 选择绑定方式

当地址可能变化时（例如 DHCP 或 VPN 环境）使用 *BindAdapter*。Sandboxie 会把所配置的值与 Windows 适配器的 **FriendlyName** 匹配，不区分大小写，并跟随该适配器当前分配的可用地址。

当必须选定某个特定的本地地址时，使用 [绑定适配器 IP](BindAdapterIP.md)。该地址必须始终分配给一个活动的宿主接口；如果宿主配置发生变化，Sandboxie 不会把规则迁移到其它地址。

如果两个设置对同一进程都适用，*BindAdapter* 在配置上优先。*BindAdapterIP* 用于「基于适配器的绑定不是当前适用的配置机制」的情形；它不是命名适配器不可用时的回退。

<div id="bindadapter-syntax"></div>

## BindAdapter 语法

```ini
BindAdapter=[process,]adapter_name
```

省略 `process` 可把规则应用到沙盒中的每个进程；也可以指定可执行文件名，构成按程序的规则。含空格的适配器友好名称可以直接书写，不需要加引号。

示例：

```ini
BindAdapter=Ethernet
BindAdapter=browser.exe,My VPN
```

第一条规则适用于所有没有更具体适用规则的进程。第二条适用于 `browser.exe`，选择名为 `My VPN` 的适配器。

规则从沙盒的有效配置中读取，包括继承来的模板设置。当前的 Sandboxie Plus 界面管理作用于整个沙盒的规则；按可执行文件区分的规则需要手动编辑 [Sandboxie Ini](SandboxieIni.md)。

<div id="adapter-selection-and-address-families"></div>

## 适配器选择与地址族

命名适配器必须存在且处于工作状态。Sandboxie 最多使用它的一个可用 IPv4 地址和一个可用 IPv6 地址。在选择适配器期间，Sandboxie 会排除 IPv4 链路本地地址 `169.254.0.0/16` 和 IPv6 链路本地地址 `fe80::/10`。

因此一个适配器可能只提供：

- 只有 IPv4；
- 只有 IPv6；或
- 两个地址族。

可用的地址族必须与套接字操作相匹配。*StrictBindIP* 控制未配置或当前不可用的地址族是否可以不经该绑定继续运行。

Sandboxie 会定期刷新所选命名适配器的状态与地址。这使得进程初始化时缺失的适配器得以在之后出现时被检测到，并能跟随 DHCP 续租或 VPN 重新连接等地址变化。适配器不可用时，Sandboxie 不会回退到 localhost。

<div id="strictbindip"></div>

## StrictBindIP

*StrictBindIP* 自 Sandboxie Plus 1.16.7 起加入，默认启用。只有当 *BindAdapter* 或 *BindAdapterIP* 初始化了绑定子系统时它才相关。

```ini
StrictBindIP=[process,]y|n
```

示例：

```ini
StrictBindIP=y
StrictBindIP=browser.exe,n
```

在默认的 `y` 取值下，当所选绑定不可用，或操作使用的地址族没有配置绑定时，受支持的被拦截 Winsock 操作通常会失败。常见可观察到的错误是 `WSAEADDRNOTAVAIL`，不过应用不应假定每一条套接字路径都返回同一个错误值。

设置 `StrictBindIP=n` 后，无法使用所配置地址的常规被拦截路径可以以未绑定状态继续，从而让 Windows 另选本地地址与路由。这可能使流量经由另一个接口发出，因此只有在确实接受这种行为时才应启用该兼容回退。

`connect`、`WSAConnect`、`ConnectEx`、`sendto`、`WSASendTo`、`recvfrom` 和 `WSARecvFrom` 等连接与数据报路径属于绑定代码所处理的操作。显式调用 `bind` 以及其它套接字路径并非全都如此。

Sandboxie Plus 目前没有专门的 *StrictBindIP* 复选框。需要非默认值时，请在 `Sandboxie.ini` 中配置。

<div id="security-and-privacy-limitations"></div>

## 安全与隐私限制

适配器绑定控制受支持的被拦截 Winsock 操作所使用的本地源地址。它不会：

- 创建 Windows 过滤平台（WFP）规则；
- 阻止每一种可能的网络机制；
- 覆盖绕过被拦截 Winsock 路径的代码，包括内核模式网络；或
- 保证流量绝不会经由另一个接口。

当接口封闭对安全很敏感时，请把绑定与独立强制执行的网络策略结合使用。参见 [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)。

<div id="interaction-with-socks-proxying"></div>

## 与 SOCKS 代理的交互

在常规代理路径上，源地址或适配器绑定会在 Sandboxie 建立 SOCKS 代理连接之前评估。因此不可用的严格绑定可能阻止连接到代理。

实验性的 `UseProxyThreads` 兼容模式通过独立的转发工作线程建立外部代理连接，不应被视为提供了同样的绑定语义。

<div id="applying-configuration-changes"></div>

## 应用配置更改

*BindAdapter* 与 *BindAdapterIP* 规则在沙盒化进程初始化 Winsock 时建立。更改这些设置后请重启受影响的沙盒化进程。

已被选定的 *BindAdapter* 的物理状态与当前地址会在进程运行期间刷新。相比之下，*BindAdapterIP* 会重新校验其配置的字面地址是否仍分配给可工作的接口，但不会把规则改写为使用其他地址。*StrictBindIP* 会在拦截操作期间查询，因此保存后的更改可能影响绑定子系统已初始化的进程的后续操作。修改网络配置后重启受影响的进程仍是可靠做法；通常不需要重启 SandMan 或 Sandboxie 服务。

<div id="sandboxie-plus-interface"></div>

## Sandboxie Plus 界面

在 Sandboxie Plus 中打开：

**沙盒选项** > **网络选项** > **其它选项**

该分组标签为 **绑定到适配器 IP（Bind to Adapter IP）**，其中包含：

- 适配器下拉列表；
- 一个 **IPv4：** 字段；以及
- 一个 **IPv6：** 字段。

选择适配器即配置 *BindAdapter*。选择 **无（不绑定到适配器）（None (Don't bind to adapter)）** 则允许为 *BindAdapterIP* 输入字面地址。

![绑定适配器配置](../Media/BindAdapter.png)

该配置界面由 SandMan 提供。运行时由 Sandboxie Plus 与 Classic 共享，因此 Classic 也能读取适用的手动配置。

<div id="version-history"></div>

## 版本历史

- Sandboxie Plus 1.15.10 / Classic 5.70.10 引入 *BindAdapterIP*，包括按可执行文件限定的配置。
- Sandboxie Plus 1.15.12 / Classic 5.70.12 引入用于选择命名适配器的 *BindAdapter*。
- 1.16.x 系列加入了针对适配器与 VPN 断开情形的修复。
- Sandboxie Plus 1.16.7 / Classic 5.71.7 加入 *StrictBindIP*。

<div id="related-settings"></div>

## 相关设置

- [绑定适配器 IP](BindAdapterIP.md)：绑定到字面本地地址的细节
- [代理支持](../PlusContent/ProxySupport.md)：SOCKS5 代理行为与绑定交互
- [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)：独立的网络层强制执行
- [网络 DNS 过滤器](NetworkDnsFilter.md)：过滤沙盒化程序的 DNS 请求
