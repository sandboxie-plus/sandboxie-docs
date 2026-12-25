# 允许跨边界句柄复制

`AllowCrossBoundaryHandleDuplication` 用于启用 Sandboxie 的驱动辅助回退代理，以在沙盒内程序与沙盒外进程之间复制特定的未命名对象句柄。该选项为 [Sandboxie.ini](SandboxieIni.md) 中的沙盒级设置，在 1.20.0 / 5.75.0 的开发版代码中默认禁用（在本文档对应源码版本时尚未正式发布）。[^1]

## 语法

```ini
AllowCrossBoundaryHandleDuplication=y
AllowCrossBoundaryHandleDuplication=n
```

`y` 启用该代理（仍受其余校验规则约束）；未配置有效值时默认为 `n`（禁用）。该布尔设置作用于整个沙盒，不支持按程序名限定。[^2]

## 用法

除非受信任的应用程序确实依赖此兼容性回退，否则请保持禁用。被拦截的回退尝试会触发 [SBIE2340](SBIE2340.md)，其中会指明源进程与目标进程，并区分代理被禁用还是策略拒绝。此设置仅控制常规句柄复制返回拒绝访问后进入的回退代理，不会禁用 Windows 所有的句柄复制操作。[^3]

如需启用代理，但仅允许针对某个特定沙盒外对端进程复制未命名共享内存节：

```ini
[DefaultBox]
AllowCrossBoundaryHandleDuplication=y
OpenIpcPath=$:TrustedPeer.exe
```

在 [AllowUnnamedSectionDuplication](AllowUnnamedSectionDuplication.md) 保持默认 `n` 时，涉及写入或执行权限的节复制请求需要匹配的 `OpenIpcPath` 进程规则；保留原始句柄权限或请求最大允许权限的请求同样需要 Open 规则。只读请求则可改用 `ReadIpcPath=$:TrustedPeer.exe`。匹配的 `ClosedIpcPath` 进程规则会先于 Open 和 Read 规则拒绝节复制。[^4]

> [!WARNING]
> 启用该代理会放宽沙盒隔离边界。共享内存节可能将内存暴露给另一进程，且 `OpenIpcPath=$:...` 规则同时会授予更宽泛的进程访问权限。仅在确有必要时针对受信任的对端进程放行，切勿仅为隐藏诊断消息而开启此设置。

该代理仍会拒绝沙盒内对端进程、不受支持或具名的对象类型，以及高于调用方驱动记录完整性上限的对端进程。启用它并不意味着授予无限制访问，也不保证句柄复制必然成功。未命名同步对象仅走代理的类型与进程校验，不额外套用节专用 IPC 策略。[^2]

## 相关设置

- [允许未命名节复制](AllowUnnamedSectionDuplication.md)
- [开放 IPC 路径](OpenIpcPath.md)
- [只读 IPC 路径](ReadIpcPath.md)
- [SBIE2340](SBIE2340.md)

[^1]: [开发版更新日志](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/CHANGELOG.md#L8-L22)。
[^2]: [驱动代理及其校验](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1308-L1450)、[允许的未命名对象类型](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1749-L1781)。
[^3]: [DLL 回退与诊断](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/dll/secure.c#L827-L961)。
[^4]: [节策略](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1796-L1872)。
