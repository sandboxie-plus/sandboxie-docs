# 应用 ElevateCreateProcess 修复

## 概述

**ApplyElevateCreateProcessFix** 会在通过 `CreateProcess` 启动进程、因需要提升权限而失败时，启用 Sandboxie 旧有的 ElevateCreateProcess 兼容回退。它默认关闭，可以按整个沙盒配置，也可以只对发起 `CreateProcess` 调用的沙盒化可执行文件配置。

```ini
[DefaultBox]
ApplyElevateCreateProcessFix=y
```

针对特定进程的规则：

```ini
[DefaultBox]
ApplyElevateCreateProcessFix=legacy-installer.exe,y
```

可选的 exe 选择器匹配的是发起启动的沙盒化进程，而不是它请求启动的子进程。

## 适用时机

这项设置不会让每次启动进程都去提升权限。Sandboxie 先走正常的 `CreateProcess` 路径，只有当这次尝试以 `ERROR_ELEVATION_REQUIRED` 失败，且调用进程的有效 **ApplyElevateCreateProcessFix** 规则处于启用状态时，才考虑回退。

Sandboxie 随后用 `ShellExecuteExW` 和 `runas` 动词重试启动。如果成功，它通过原来的进程信息结构返回新的进程句柄。取消权限提升提示，就等于取消这次启动。如果这次启动本来就在通过 `ShellExecute` 处理，Sandboxie 也会跳过该回退，以免递归地再次请求提升。

由此产生的 `runas` 请求之后可以进入 Sandboxie 的 UAC 代理。[无 UAC 代理](NoUACProxy.md)决定是否拦截受支持的提升 RPC，而 [使用 Sandboxie UAC](UseSandboxieUAC.md)决定在代理生效时使用哪种增强提示。

## 为什么属于旧有行为

较早的 Sandboxie 版本会自动模拟 Windows 程序兼容性助手有时会施加的 ElevateCreateProcess 兼容垫片。自动模拟会把本来正常的 `ERROR_ELEVATION_REQUIRED` 结果变成权限提升提示，即使应用期望这次调用失败。因此 Sandboxie Plus 0.8.0 / Classic 5.50.0 改为需要用户显式开启。

只对确实需要旧有行为的应用使用这个变通方案。它既不保证 Windows 会批准提升，也不保证目标应用能成功启动。

## SandMan 配置

整个沙盒的复选框位于 **沙盒选项 > 各种选项 > 兼容性**：

> Apply ElevateCreateProcess Workaround (legacy behaviour)

这个专用复选框写入的是整个沙盒的值。SandMan 的高级选项编辑器也会列出 **ApplyElevateCreateProcessFix**，用于按进程配置。

## 应用更改

Sandboxie 在出现适用的 `CreateProcess` 失败时评估生效规则。保存并重新加载配置后，已在运行的沙盒化进程后续的启动尝试就能使用新值；通常不需要重启 SandMan、SbieSvc 或驱动程序。

## 版本历史

这项设置随原先自动启用的兼容行为改为需显式开启，在 Sandboxie Plus 0.8.0 / Classic 5.50.0 中引入。SandMan 的专用复选框在 Sandboxie Plus 1.4.2 / Classic 5.59.2 中加入。

1.4.2 / 5.59.2 的更新日志还提到了面向需要该设置的进程的消息 `SBIE2226`。当前实现保留了消息文本，但并不主动发出它，所以不要指望一定能收到该通知。

## 相关页面

* [无 UAC 代理](NoUACProxy.md)
* [Sandboxie Ini](SandboxieIni.md)
* [使用 Sandboxie UAC](UseSandboxieUAC.md)
