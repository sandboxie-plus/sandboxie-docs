# 沙盒安全标识符（SID）

Sandboxie 通常会把沙盒化进程访问令牌所代表的身份替换掉，作为其[令牌隔离](IsolationMechanism.md)的一部分。默认路径使用 Windows 的匿名登录身份。可选的 *SandboxieLogon* 设置改为使用与沙盒关联的虚拟 SID。

这一行为属于访问令牌隔离，与 Windows 用户账户管理无关。它不会创建本地或域账户，不会让用户登录 Windows，不会创建独立的交互式登录，也不会给沙盒分配自己的用户配置文件或密码。

<div id="sandboxielogon"></div>

## SandboxieLogon

```ini
SandboxieLogon=y
```

```ini
SandboxieLogon=n
```

*SandboxieLogon* 是一项作用于整个沙盒的布尔设置，默认值为 `n`。运行时它不支持按可执行文件限定匹配。与其它沙盒设置一样，它可以通过常规的 Sandboxie 配置和模板被继承。

启用该设置后，Sandboxie 服务会创建或解析一个与沙盒关联的虚拟 SID 映射。Sandboxie 把这个 SID 提供给令牌构造机制，并将其用作沙盒令牌的 `TokenUser`。实际效果是：*SandboxieLogon* 用与沙盒关联的虚拟 SID 取代常规的匿名沙盒令牌身份。

这个虚拟 SID 可以让沙盒在 Windows 访问检查中拥有可区分的身份。但它仍然是用于隔离的令牌身份；它不是普通的 Windows 账户，也不是独立的登录会话，本身不会创建用户配置文件。

<div id="anonymouslogon"></div>

## AnonymousLogon

```ini
AnonymousLogon=y
```

```ini
AnonymousLogon=n
```

*AnonymousLogon* 是一项作用于整个沙盒的布尔设置，默认值为 `y`。它没有专门的 SandMan 控件，属于高级手动配置项。运行时它不支持按可执行文件限定匹配。

当匿名身份路径生效且未使用沙盒专属 SID 时，Sandboxie 使用 Windows 的 **ANONYMOUS LOGON** SID（`S-1-5-7`）替换令牌用户身份。在相关的当前 Windows 路径上，Sandboxie 还可能把匿名身份验证 LUID 用于令牌构造。

常规配置为：

```ini
SandboxieLogon=n
AnonymousLogon=y
```

启用 *SandboxieLogon* 会使沙盒专属的 Sandboxie SID 取代常规的匿名用户身份。因此在常规令牌构造路径中，二者是互为替代的角色，而不是先后叠加的两次独立用户身份替换。

*AnonymousLogon* 改变的是沙盒令牌中所代表的身份。它本身并不保证匿名网络身份验证。SSPI、已存储或显式提供的凭据、SMB、浏览器、Windows 凭据管理器，以及其它应用程序或 Windows 身份验证机制，都可能有超出该令牌用户替换之外的行为。

<div id="keeplogonsession"></div>

## KeepLogonSession

```ini
KeepLogonSession=y
```

```ini
KeepLogonSession=n
```

*KeepLogonSession* 是一项作用于整个沙盒的布尔设置，默认值为 `n`，没有专门的 SandMan 控件。运行时它不支持按可执行文件限定匹配。

尽管名称如此，该设置并不保留原始 Windows 登录会话的每一项属性。Sandboxie 在令牌构造期间通常会限制令牌组。启用 *KeepLogonSession* 后，Sandboxie 会保留带 `SE_GROUP_LOGON_ID` 标记的令牌组，而不是对该登录 SID 组施加常规的禁用或仅拒绝处理。

实现中并未证明会保留或还原令牌的 `AuthenticationId`、`TokenOrigin`、`TokenSessionId`、LSA 凭据、DPAPI 状态、SSPI 上下文或网络凭据。

<div id="token-user-and-logon-sid"></div>

## 令牌用户与登录 SID

令牌用户和登录 SID 是两个不同的 Windows 令牌概念：

- *SandboxieLogon* 与 *AnonymousLogon* 在常规沙盒令牌路径中选择 `TokenUser` 所代表的身份。
- *KeepLogonSession* 在 Sandboxie 的组限制步骤中保留一个标记为登录 SID 的令牌组。

保留登录 SID 组并不会撤销 Sandboxie 或匿名登录对 `TokenUser` 的替换。反过来，更改 `TokenUser` 也不等于创建、保留或移除一个 LSA 登录会话。

<div id="security-isolation-and-advanced-modes"></div>

## 安全隔离与高级模式

默认的匿名身份与可选的沙盒专属 SID 都是 Sandboxie 令牌身份隔离的组成部分。*SandboxieLogon* 改变访问检查中所代表的沙盒身份，而 *KeepLogonSession* 保留一个 Sandboxie 通常会限制的组。其它 Sandboxie 隔离机制仍然各自独立生效。

设置 [`NoSecurityIsolation=y`](NoSecurityIsolation.md) 时，Sandboxie 通常会绕过对进程主令牌的替换。因此本页所述的身份变换一般不属于该主令牌路径。安全隔离被禁用时，SandMan 也会禁用并清除 *SandboxieLogon* 控件。

高级的 *ReplicateToken* 令牌构造模式保留源令牌用户，而不是执行常规的 Sandboxie 或匿名登录用户替换。其它高级令牌筛选设置不在本页范围内。

<div id="sandman-configuration"></div>

## SandMan 配置

SandMan 在以下位置提供 *SandboxieLogon*：

**沙盒选项 > 安全选项 > 高级安全（Sandbox Options > Security Options > Advanced Security）**

复选框标签为 **使用 Sandboxie 登录而不是匿名令牌（Use a Sandboxie login instead of an anonymous token）**。在适用的情况下，新建沙盒向导也会提供 Sandboxie 登录选项。

*AnonymousLogon* 与 *KeepLogonSession* 没有专门的 SandMan 控件；需要时请在 [`Sandboxie.ini`](SandboxieIni.md) 中手动配置。

<div id="sandboxie-plus-and-classic"></div>

## Sandboxie Plus 与 Classic

运行时支持由 Sandboxie 的共享组件实现。当前的 *SandboxieLogon* 界面由 SandMan 提供。当前源码中没有等效的 Sandboxie Control Classic 专用控件，但在适用的前提下，兼容的手动 INI 设置可以被共享运行时读取。

<div id="applying-changes-and-failure-behavior"></div>

## 应用更改与失败行为

本页的设置会在 Sandboxie 准备或构造进程令牌时使用。它们不会追溯重建已经分配的主令牌。更改后请重启受影响的沙盒化进程；重建沙盒化进程树可以得到可预期的结果。通常不需要重启 SandMan、服务或驱动程序。

关键的令牌构造或分配失败会导致进程启动失败，而不是有意回退到限制更少的宿主令牌。如果服务无法创建或解析沙盒专属 SID，它可以不带该 SID 继续运行，从而保留常规的匿名身份路径可用。这不应被视为对每一种可能的令牌创建失败的保证。

<div id="version-history"></div>

## 版本历史

- 最初的 *SandboxieLogon* 机制可追溯到 Sandboxie Plus 0.2.2 / Classic 5.41.2 时期。
- Sandboxie Plus 1.2.0 / Classic 5.57 引入了现代的按沙盒 SID 行为，并临时将其设为默认启用。
- Sandboxie Plus 1.2.7 / Classic 5.57.7 把默认值改回禁用。
- Sandboxie Plus 1.4.0 / Classic 5.59 加入了 SandMan 界面。
- *KeepLogonSession* 在 Sandboxie Plus 1.14.1 中被加入设置元数据。

当前元数据未指明 *AnonymousLogon* 可靠的引入版本。

<div id="related-pages"></div>

## 相关页面

- [隔离机制](IsolationMechanism.md)
- [无安全隔离](NoSecurityIsolation.md)
- [Sandboxie Ini](SandboxieIni.md)
