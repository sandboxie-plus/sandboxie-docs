# 允许未命名节复制

`AllowUnnamedSectionDuplication` 用于跳过 Sandboxie 跨边界句柄复制代理针对未命名共享内存节的额外 IPC 进程规则校验。该选项为 [Sandboxie.ini](SandboxieIni.md) 中的沙盒级设置，在 1.20.0 / 5.75.0 的开发版代码中默认禁用（在本文档对应源码版本时尚未正式发布）。[^1]

## 语法

```ini
AllowUnnamedSectionDuplication=y
AllowUnnamedSectionDuplication=n
```

`y` 跳过节专用的 Open、Read 与 Closed IPC 进程规则校验；未配置有效值时默认为 `n`（执行上述校验）。该布尔设置不支持按程序名限定。[^2]

## 用法

建议优先保持此项禁用，改为通过 `OpenIpcPath=$:TrustedPeer.exe`（只读节请求用 `ReadIpcPath=$:TrustedPeer.exe`）仅放行确有需要的对端进程。无论采用哪种方式，都必须先通过独立的 [AllowCrossBoundaryHandleDuplication](AllowCrossBoundaryHandleDuplication.md) 设置启用代理。

在需要更宽泛节例外的受信任兼容性场景中：

```ini
[DefaultBox]
AllowCrossBoundaryHandleDuplication=y
AllowUnnamedSectionDuplication=y
```

单独设置 `AllowUnnamedSectionDuplication=y` 无法启用代理。两项同时启用时，节专用策略会在检查 `ClosedIpcPath`、`OpenIpcPath` 或 `ReadIpcPath` 进程规则之前直接返回成功，因此无法再用 Closed 规则将该例外限制为特定对端进程。[^2]

> [!WARNING]
> 该例外允许在没有对端进程专用 IPC 规则的情况下复制未命名节，包括请求可写或可执行权限的操作。共享内存节可能暴露或修改沙盒外对端进程的内存。请尽可能改用范围更窄的进程规则方式。

此设置不会放行所有对象类型，也不会移除代理的其他安全校验：另一进程仍必须位于沙盒外，其完整性级别不得超过调用方驱动记录的上限，且对象必须通过未命名与类型校验。对于未命名同步对象，此设置无影响（它们原本就不走节专用校验）。[^3]

当此设置禁用时，匹配的 Closed 进程规则会拒绝节复制；写/执行请求、保留原权限的请求以及最大允许权限请求需要对对端进程的 Open 权限；只读请求接受 Open 或 Read 权限。被拒绝时可能产生 [SBIE2340](SBIE2340.md)，但该消息也可能指向代理的其他防护检查。[^2]

## 相关设置

- [允许跨边界句柄复制](AllowCrossBoundaryHandleDuplication.md)
- [开放 IPC 路径](OpenIpcPath.md)
- [只读 IPC 路径](ReadIpcPath.md)
- [SBIE2340](SBIE2340.md)

[^1]: [未发布开发版本](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/CHANGELOG.md#L8-L22)。
[^2]: [节策略与绕过顺序](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1796-L1872)。
[^3]: [代理启用检查、对端检查与完整性防护](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1308-L1450)、[允许的未命名对象类型](https://github.com/sandboxie-plus/Sandboxie/blob/9e07d91ed7/Sandboxie/core/drv/ipc.c#L1749-L1781)。
