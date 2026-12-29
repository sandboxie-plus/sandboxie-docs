# 保留登录会话

<div id="keeplogonsession"></div>

`KeepLogonSession` 保留的是登录 SID 组，而不是整个 Windows 登录会话。

<div id="syntax"></div>

## 语法

```ini
KeepLogonSession=(y|n)
```

默认值为 `KeepLogonSession=n`。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
KeepLogonSession=y
```

*KeepLogonSession* 是一项作用于整个沙盒的布尔设置，没有专门的 SandMan 控件。运行时它不支持按可执行文件限定匹配。

尽管名称如此，该设置并不保留原始 Windows 登录会话的每一项属性。Sandboxie 在令牌构造期间通常会限制令牌组。启用 *KeepLogonSession* 后，Sandboxie 会保留带 `SE_GROUP_LOGON_ID` 标记的令牌组，而不是对该登录 SID 组施加常规的禁用或仅拒绝处理。

实现上并未显示它能保留或恢复令牌的 `AuthenticationId`、`TokenOrigin`、`TokenSessionId`、LSA 凭据、DPAPI 状态、SSPI 上下文或网络凭据。

[开放 Window Station](OpenWndStation.md) 也会保留该组。令牌用户仍可能被 [匿名登录](AnonymousLogon.md) 或 [沙盒安全标识符（SID）](SandboxieLogon.md) 更改。

请重启受影响的沙盒化进程。该设置不会重建已有的主令牌。

参见 [沙盒安全标识符（SID）](SandboxieLogon.md)。
