# 伪造进程缓解策略

`FakeProcessMitigations` 是实验性的兼容设置，自 Sandboxie Plus 1.19.1 起提供。它改变受影响的沙盒化进程在两项 Windows 进程缓解策略上得到的结果。默认关闭。

**这项设置并不会启用那些 Windows 防护。** 应用可能依赖某些被报告为已启用、实际却未强制执行的限制。只在确有兼容需要时使用，最好只针对特定的可执行文件。

## 用法

```ini
[DefaultBox]
FakeProcessMitigations=app.exe,y
```

这样就在 `DefaultBox` 中为 `app.exe` 启用该设置。改动后要重启受影响的进程。删除该条目或设为 `n` 即可关闭：

```ini
FakeProcessMitigations=app.exe,n
```

## 语法

```ini
FakeProcessMitigations=[<process>,]y|n
```

省略进程选择器时，对该沙盒中的进程生效：

```ini
FakeProcessMitigations=y
```

该设置按映像选择进程，不按命令行参数选择。

## 报告的策略

启用后，只要相关 API 可用，Sandboxie 就会钩子 `GetProcessMitigationPolicy`。它先调用真实 API，只有同时满足以下条件的成功查询才会被改写：使用当前进程的伪句柄，且输出缓冲区足够大。

| 策略 | 报告值 |
| --- | --- |
| `ProcessDynamicCodePolicy` | `ProhibitDynamicCode=1`、`AllowThreadOptOut=0`、`AllowRemoteDowngrade=0`，其它位保持不变。 |
| `ProcessExtensionPointDisablePolicy` | `DisableExtensionPoints=1`，其它位保持不变。 |

失败的查询、其它策略，以及使用真实进程句柄的查询都不会被改写，即使该句柄指向的就是调用进程。绕过这个 API 钩子的原生查询或直接查询也不会被改写。这项设置不改变 Windows 缓解策略的强制执行，也不保证应用一定能启动或正常运行。
