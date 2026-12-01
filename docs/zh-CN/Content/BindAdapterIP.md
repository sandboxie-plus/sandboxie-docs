# 绑定适配器 IP

*BindAdapterIP* 为匹配的沙盒化进程在受支持的 Winsock 操作中选择一个字面本地 IPv4 或 IPv6 地址。它自 Sandboxie Plus 1.15.10 / Classic 5.70.10 起引入。

该地址必须分配给一个可正常工作的宿主网络接口。如果该地址消失，规则不会自动迁移到新的 DHCP、VPN 或适配器地址。当 Sandboxie 应当跟随某个命名适配器当前可用地址时，请改用 [*BindAdapter*](BindAdapter.md)。

<div id="syntax"></div>

## 语法

```ini
BindAdapterIP=[process,]ip_address
```

省略 `process` 可把规则应用到沙盒中的每个进程；也可以指定可执行文件名，构成按程序的规则。每个进程可以各选一个 IPv4 和一个 IPv6 地址；两个地址族分别独立判定。

示例：

```ini
BindAdapterIP=192.0.2.25
BindAdapterIP=browser.exe,2001:db8::25
```

上面两个地址是保留给文档使用的，无法作为本地绑定地址生效。请把它们替换成宿主上实际分配给活动接口的地址。

规则从沙盒的有效配置中读取，包括继承来的模板设置。Sandboxie Plus 界面管理作用于整个沙盒的 IPv4 与 IPv6 值；按可执行文件区分的规则需要通过手动编辑 [Sandboxie Ini](SandboxieIni.md) 配置。

<div id="behavior-and-precedence"></div>

## 行为与优先级

对于匹配的进程，SbieDll 通过其用户模式 Winsock 拦截层应用所配置的地址。这覆盖受支持的连接与数据报路径，但它不是防火墙，也不保证覆盖绕过这些路径的网络代码。

生效的 *BindAdapter* 规则在配置上优先于 *BindAdapterIP*。当所配置的命名适配器不可用时，字面 IP 规则不会被用作回退。

*StrictBindIP*（自 Sandboxie Plus 1.16.7 起加入）默认启用。在常规的被拦截路径上，它可以阻止不可用的地址或未配置的地址族退化成未绑定的连接；常见可观察到的错误是 `WSAEADDRNOTAVAIL`。设置 `StrictBindIP=n` 后，如果无法应用绑定，Windows 可能改选其它本地地址与路由，流量因此可能经由另一个接口发出，只有在确实接受这种行为时才应启用该兼容回退。语法、受影响的操作类别与限制参见[绑定适配器](BindAdapter.md)。

由于 *BindAdapterIP* 标识的是一个字面地址，DHCP 续租、VPN 重新连接或其它宿主网络变更都可能使它变得不可用。Sandboxie 会重新校验该地址是否仍分配给一个可工作的接口，但不会改写规则去使用替代地址。更改所配置的规则后，请重新启动受影响的沙盒化进程。通常不需要重启 SandMan 或 Sandboxie 服务。

<div id="sandboxie-plus-interface"></div>

## Sandboxie Plus 界面

打开 **沙盒选项（Sandbox Options）** > **网络选项（Network Options）** > **其它选项（Other Options）**。在 **绑定到适配器 IP（Bind to Adapter IP）** 分组中选择 **无（不绑定到适配器）（None (Don't bind to adapter)）**，然后在该 **IPv4：** 或 **IPv6：** 字段中输入地址。

Sandboxie Classic 也使用共享的 SbieDll 运行时，在该功能可用的前提下可以读取兼容的手动配置，但不提供等效的现代界面。

<div id="security-limitation"></div>

## 安全限制

*BindAdapterIP* 控制受支持的用户模式套接字路径上的源地址。它不会创建 WFP 规则，也不提供绝对的接口限制。如果需要阻止经由其它接口的直接流量，请使用单独的网络策略；参见 [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)。

<div id="related-settings"></div>

## 相关设置

- [绑定适配器](BindAdapter.md)：命名适配器绑定、*StrictBindIP*、与代理的交互，以及详细限制
- [代理支持](../PlusContent/ProxySupport.md)：SOCKS5 代理行为与绑定交互
