# 仅允许管理员访问

_ProtectAdminOnly_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它控制 Sandboxie 的会话主进程是否必须具有管理员访问权限，才能从受保护根目录检查与保密进程（confidential process）检查中获得例外。

```ini
[DefaultBox]
ProtectAdminOnly=y
```

当前的运行时默认为 `y`。将其设为 `ProtectAdminOnly=n`，即可让会话主进程无需管理员访问权限也能通过这些检查。

<div id="encrypted-root-behavior"></div>

## 加密根目录行为

当加密沙盒映像以 **阻止非沙盒进程访问沙盒根目录** 选项挂载时，驱动程序通常会阻止无关的宿主进程打开已挂载的根目录。拥有该根目录的沙盒、SbieSvc、必需的 Windows 组件，以及获准的 SandMan 或 Sandboxie Control 会话主进程，仍属例外。

当 `ProtectAdminOnly=y` 时，只有在会话主进程具有管理员访问权限的情况下才会授予该例外。因此，以非管理员身份运行的 SandMan 或 Sandboxie Control 实例会被受保护根目录检查阻止。当 `ProtectAdminOnly=n` 时，会话主进程无需提升权限即可获得该例外。

该设置并不要求普通的沙盒化应用程序以管理员身份运行，也不是通用的 Windows 管理员策略或文件系统 ACL。就加密根目录访问而言，它只在根目录保护处于活动状态时控制会话主进程例外；它在进程/线程方面的另一重作用见下文。

<div id="confidential-process-behavior"></div>

## 保密进程行为

当 [保密沙盒](ConfidentialBox.md) 或 `DenyHostAccess` 原本会阻止宿主进程打开沙盒化进程或线程时，也会查询同一设置。在 `ProtectAdminOnly=y` 的情况下，非管理员身份的会话主进程不在该拒绝的豁免之列；管理员身份的会话主进程则可以豁免。实现所需的其他系统例外与 Sandboxie 例外仍单独生效。

<div id="sandman-configuration"></div>

## SandMan 配置

该控件位于：

**沙盒选项 > 安全选项 > 沙盒保护**

其当前标签为：

**当沙盒根目录受到保护时，SandMan 需要以管理员身份运行才能访问这些文件**

当设置未指定时，该复选框处于勾选状态，因为运行时默认值已启用。

更改该设置后，会在重新加载配置后影响后续的进程/线程访问检查。如果加密根目录已经挂载，请卸载并重新挂载该沙盒，以使选择作用于它的根目录保护。

<div id="version-history"></div>

## 版本历史

`ProtectAdminOnly` 于 Sandboxie Plus 1.16.4 / Classic 5.71.4 引入，默认启用。SandMan 在 Sandboxie Plus 1.16.8 / Classic 5.71.8 中加入了专用复选框。

<div id="related-pages"></div>

## 相关页面

- [加密沙盒](../PlusContent/BoxEncryption.md)
- [保密沙盒](ConfidentialBox.md)
