# 严格绑定 IP

<div id="strictbindip"></div>

`StrictBindIP` 控制在 [`BindAdapter`](BindAdapter.md) 或 [`BindAdapterIP`](BindAdapterIP.md) 无法提供可用地址时，受支持的 Winsock 操作是否允许以未绑定状态继续执行。该设置于 1.16.7 / 5.71.7 引入。

<div id="syntax"></div>

## 语法

```ini
StrictBindIP=[<程序>,](y|n)
```

默认值为 `y`。只有在配置了网络绑定后，该开关才会生效。在严格模式下，缺少对应地址族或使用通配地址（`0.0.0.0` 或 `::`）均不视为有效绑定。

使用默认值 `y` 时，当所选绑定不可用或操作使用的地址族未配置绑定，受支持的被拦截 Winsock 操作通常会失败。常见可观测错误为 `WSAEADDRNOTAVAIL`，但应用程序不应假定所有套接字路径都只返回这一错误码。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
StrictBindIP=y
StrictBindIP=browser.exe,n
```

上述配置为沙盒保持严格绑定，仅对 `browser.exe` 例外。设置 `StrictBindIP=n` 后，无法使用所配置地址的常规被拦截路径可能会以未绑定状态继续执行，由 Windows 选择其他本地地址和路由。这可能会导致流量经由其他网络接口发出，因此仅应在可接受该行为时启用此兼容性回退。

绑定逻辑涵盖 `connect`、`WSAConnect`、`ConnectEx`、`sendto`、`WSASendTo`、`recvfrom` 和 `WSARecvFrom` 等连接与数据报路径；应用程序显式调用 `bind` 以及其他套接字路径的处理方式并不完全一致。请将 *StrictBindIP* 视为用户态拦截层中的兼容性行为，而非绝对的网络策略。

Sandboxie Plus 目前未提供专门的 *StrictBindIP* 复选框。如需非默认值，请在 `Sandboxie.ini` 中手动配置。

Sandboxie 会在被拦截操作执行时查询该选项；修改底层绑定规则后请重启受影响的程序。

另请参阅[绑定适配器](BindAdapter.md)。
