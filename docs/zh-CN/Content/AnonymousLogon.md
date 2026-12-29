# 匿名登录

<div id="anonymouslogon"></div>

当未提供沙盒专属 SID 时，`AnonymousLogon` 会使用 Windows 的匿名 SID 作为沙盒令牌用户。

<div id="syntax"></div>

## 语法

```ini
AnonymousLogon=(y|n)
```

默认值为 `AnonymousLogon=y`。设为 `AnonymousLogon=n` 时，驱动程序不会替换匿名用户。这不会关闭已配置的沙盒专属 SID。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
SandboxieLogon=n
AnonymousLogon=y
```

*AnonymousLogon* 是一项作用于整个沙盒的布尔设置。它没有专门的 SandMan 控件，属于高级手动配置项。运行时它不支持按可执行文件限定匹配。

当匿名身份路径生效且未使用沙盒专属 SID 时，Sandboxie 会使用 Windows 的 **ANONYMOUS LOGON** SID（`S-1-5-7`）作为令牌用户。在相关的当前 Windows 路径上，Sandboxie 还可能把匿名身份验证 LUID 用于令牌构造。

启用 *SandboxieLogon* 会使用沙盒专属的 Sandboxie SID 取代正常的匿名用户身份。因此在常规令牌构造路径中，二者是互为替代的角色，而不是先后叠加的两次独立用户身份替换。

*AnonymousLogon* 改变的是沙盒令牌中所代表的身份。它本身并不保证匿名网络身份验证。SSPI、已存储或显式提供的凭据、SMB、浏览器、Windows 凭据管理器，以及其它应用程序或 Windows 身份验证机制，都可能具有超出此次令牌用户替换之外的行为。

请重启受影响的沙盒化进程。该设置不会重建已有的主令牌。

参见 [沙盒安全标识符（SID）](SandboxieLogon.md)。
