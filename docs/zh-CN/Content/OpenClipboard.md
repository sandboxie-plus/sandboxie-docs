# 开放剪贴板

_OpenClipboard_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 v0.7.5 / 5.49.8 起可用。它控制 Sandboxie 的标准剪贴板数据操作钩子。使用方回退值为 `y`：如果没有配置有效值，或有效值为 `y`，该设置不会拒绝剪贴板数据操作。`OpenClipboard=n` 会拒绝经由钩子处理的剪贴板读取、写入与清空操作。其他 Windows 或 Sandboxie 限制仍可能影响剪贴板访问。

<div id="syntax"></div>

## 语法

```ini
[DefaultBox]
OpenClipboard=n
```

这是一项作用于整个沙盒的布尔设置。其有效值也可以通过正常的配置查找，由已启用的模板或 `GlobalSettings` 提供；它不支持按程序的选择器。

<div id="behavior"></div>

## 行为

在标准的钩子路径中，`OpenClipboard=n` 会拒绝 `GetClipboardData`、`SetClipboardData` 与 `EmptyClipboard`。被挂钩的 `OpenClipboard` 与 `CloseClipboard` 调用本身并不被该设置拒绝。对于被拒绝的数据操作，应用程序不应依赖某个特定的 Windows 错误码。

Sandboxie 的正常 [作业对象](JobObjects.md) 会独立限制剪贴板读取。它并不施加作业对象中相应的写入限制。当该设置允许剪贴板访问时，如果某次被挂钩的剪贴板读取通过直接调用 Windows 路径失败，Sandboxie 的 GUI 服务可以协助完成该读取。对于标准数据读取，服务会在返回数据之前重新检查 `OpenClipboard` 的有效值。独立的图元文件（metafile）路径则依赖剪贴板钩子的检查。不要把这些层次互相混淆。

数据操作钩子会在每次操作发生时查询该设置。重新加载配置后，更改后的值可以影响那些已安装这些钩子的、正在运行进程中的后续操作。钩子的安装与是否加入作业对象都在进程启动时确定；更改相关设置不会回溯安装钩子，也不会重新分配已有的进程。

<div id="compatibility-and-limitations"></div>

## 兼容性与限制

在普通的 [应用隔间](NoSecurityIsolation.md) 中，标准的 `OpenClipboard` 钩子强制执行并不生效，进程也不会被分配到 Sandboxie 的正常根作业对象。剪贴板访问仍受 Windows 与其他适用限制的约束。

在 [`NoSandboxieDesktop=y`](NoSandboxieDesktop.md) 的情况下，标准的剪贴板钩子与 GUI 代理不会经由该路径安装，因此那些钩子不会强制执行 `OpenClipboard=n`。新启动的 NoSandboxieDesktop 进程同样会跳过 Sandboxie 的正常根作业对象分配路径及其剪贴板读取限制；已存在或继承而来的作业限制仍然可能生效。钩子缺失意味着 `OpenClipboard=n` 无法阻止写入或清空操作，尽管其他限制仍可能生效。

该设置描述的是 Sandboxie 的标准剪贴板处理路径；它并不构成覆盖所有 Windows 数据传输 API 的保证。

<div id="sandman-interface"></div>

## SandMan 界面

在 Sandboxie Plus 中，该控件位于 **沙盒选项 > 常规选项 > 限制 > 阻止访问系统剪贴板**。勾选它会写入 `OpenClipboard=n`；取消勾选则会移除沙盒的直接设置值。尽管英文界面标签（**Block read access to the clipboard**）只提到读取，但当有效设置为 `n` 时，标准钩子同样会拒绝剪贴板的写入与清空。

对于应用隔间，SandMan 会禁用该复选框。该复选框管理的是沙盒的直接设置值，可能不会显示从模板或 `GlobalSettings` 继承而来的有效值。

## Sandboxie Control Classic

在标准路径中，该设置由共享的 Sandboxie 组件处理。Sandboxie Control Classic 用户可以通过 [Sandboxie Ini](SandboxieIni.md) 配置它。
