<div id="blockinterferepower"></div>

# 阻止电源干扰

_BlockInterferePower_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.13.2 起提供。它默认关闭，目前标记为实验性。

例如：

```ini
[DefaultBox]
BlockInterferePower=y
```

启用后，这项设置会阻止沙盒化进程用特定机制干扰宿主的电源与会话行为。它并不是完整的电源管理隔离。

## SetThreadExecutionState

启用该设置期间，Sandboxie 会阻止对 `SetThreadExecutionState` 的调用，并且不会按标志做选择性放行。

因此，使用 `ES_SYSTEM_REQUIRED`、`ES_DISPLAY_REQUIRED` 或 `ES_AWAYMODE_REQUIRED` 等标志的请求，无法再通过这个 API 让宿主系统或显示器保持活动。

这一行为只限于 `SetThreadExecutionState`。`PowerSetRequest` 这类较新的电源请求机制不在其覆盖范围内。

## 关机行为

该设置涉及两条与关机相关的路径：

- `ShutdownBlockReasonCreate` 会被阻止，应用无法通过该 API 登记阻止关机的理由。
- 对于被拦截的 `WM_QUERYENDSESSION` 消息，Sandboxie 直接返回成功，不调用应用原来的处理函数。这样应用就无法通过这条路径否决关机。

_BlockInterferePower_ 并不会阻止 Windows 关机。在上述情况下，它削弱的是沙盒化应用阻止关机的能力。它通常不会阻止关机、重启或挂起相关的 API。

## 限制

这项设置并不覆盖所有电源管理机制。当前实现不会把该设置应用于：

- `PowerCreateRequest`
- `PowerSetRequest`
- `PowerClearRequest`
- `SetSuspendState`
- 电源计划相关 API

其它关机和会话管理 API 也不应被假定为已在覆盖范围内。

## 兼容性

启用该设置后，使用上述 API 的应用行为可能改变。例如：

- 使用 `SetThreadExecutionState` 的媒体播放器可能无法再让显示器或系统保持唤醒；
- 使用该 API 的游戏和演示软件可能失去同样的效果；
- 依赖它长时间运行的应用可能无法再阻止进入睡眠；
- 应用无法再通过 `ShutdownBlockReasonCreate` 登记阻止关机的理由；
- 应用无法再通过被拦截的 `WM_QUERYENDSESSION` 路径否决结束会话。

这些影响只出现在使用上述机制的应用上。

## 隔间模式

该设置面向常规的安全隔离沙盒，在隔间模式下并不作为完整的功能提供支持。

## 运行时与范围

主要限制在沙盒化进程初始化时安装。进程启动之后再启用该设置，不会追溯安装这些限制。因此，改动该选项后应重启已有的沙盒化应用。

个别路径可能会动态读取当前配置，但重启受影响的沙盒化应用才是可靠的生效方式。

这些限制主要通过在沙盒化进程内部拦截用户态 API 来实现。不应把它们描述为由内核强制执行的保护，也不能认为它们覆盖了替代的、未被钩子的 API。

## Sandboxie Plus 界面

该选项位于：

**沙盒选项 > 常规选项 > 限制 > 阻止沙盒化进程干扰电源操作（实验性）**

默认不勾选。关闭安全隔离后，界面会禁用该选项。

## 版本历史

_BlockInterferePower_ 在 Sandboxie Plus 1.13.2 中引入，之后在界面和配置持久化方面做过维护。它的默认值一直是关闭。

## 相关设置

- [Sandboxie Ini](SandboxieIni.md)
- [BlockInterferenceControl](BlockInterferenceControl.md)
