# 禁用对象过滤器

_DisableObjectFilter_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项高级沙盒设置。对于受影响的沙盒化进程，它放宽内核对象管理器回调策略，该策略通常限制对同一沙盒之外目标的进程与线程句柄访问。

> [!WARNING]
> 此设置可能暴露 Sandboxie 通常限制的进程与线程句柄权限，从而增强沙盒化程序检查、修改或控制其沙盒之外进程的能力。Sandboxie 将该选项归类为不安全。它不会禁用 Sandboxie 的全部隔离，但只有在特定的兼容性需求足以说明保护被削弱是合理的时，才应使用它。

<div id="configuration"></div>

## 配置

```ini
[DefaultBox]
DisableObjectFilter=y
```

语法为：

```ini
DisableObjectFilter=y|n
```

- `y` 启用按进程的过滤例外。
- `n`（默认）保持正常的回调策略。

该设置从生效的沙盒配置中解析，并在每个沙盒化进程初始化时存储。因此，常规模板与全局回退值都可以参与决定生效值，但当前使用方不为该设置提供按可执行文件限定的匹配。

<div id="what-it-disables"></div>

## 禁用哪些内容

当沙盒化调用方在 `DisableObjectFilter=y` 下经过内核回调的进程/线程策略时，Sandboxie 会保留所请求的访问权限，而不是对该调用方应用通常的出站限制。

受影响的回调涵盖进程与线程句柄的创建和复制。尽管设置名比较宽泛，它并不是适用于每一种 Windows 对象的开关。

<div id="what-it-does-not-disable"></div>

## 不禁止哪些内容

`DisableObjectFilter=y` 不会：

- 注销全局对象管理器回调；
- 为生效配置未启用该选项的其他沙盒化进程禁用回调过滤；
- 禁用文件或注册表过滤；
- 禁用每一个 IPC 命名空间或资源访问机制；
- 禁用 Sandboxie 的全部进程/线程访问检查；
- 使进程脱离沙盒。

当前驱动程序仍保留系统调用专属的进程/线程检查。当全局回调不可用时，其中一些路径会直接应用共享访问策略，而不会统一查询按进程的 `DisableObjectFilter` 状态。因此，不得把该设置视为适用于当前所有进程/线程访问限制的通用开关。这是实现层面的边界，并不保证回退路径始终具有完全相同的结构。

<div id="global-callback-setting"></div>

## 全局回调设置

对象管理器回调过滤默认全局启用。在当前正常行为下，用户无需添加 `EnableObjectFiltering=y`。

全局控件与按沙盒控件并不等价：

| 设置 | 作用范围 | 对象管理器回调 | 结果 |
| --- | --- | --- | --- |
| `EnableObjectFiltering=n` | 全局 | 未注册 | 为每个沙盒移除回调层；系统调用专属检查可能仍然保留 |
| `DisableObjectFilter=y` | 受影响的沙盒化进程 | 仍然安装 | 放宽这些进程的出站回调过滤 |

关于全局默认值、回调范围以及与系统调用过滤的区别，参见 [启用对象过滤](EnableObjectFiltering.md)。

<div id="host-to-sandbox-protection"></div>

## 宿主到沙盒的保护

该回调有一条独立路径，用于处理非沙盒化宿主进程请求指向沙盒化进程或线程的句柄。这条路径支撑 [保密沙盒](ConfidentialBox.md) 以及 [`DenyHostAccess`](DenyHostAccess.md) 和 `ProtectAdminOnly` 等设置。

宿主到沙盒的保护会单独评估，并且先于出站的 `DisableObjectFilter` 例外。因此，在全局回调层仍然活动时，在目标沙盒中启用 `DisableObjectFilter` 本身并不会允许宿主进程无限制地访问该沙盒的进程。

<div id="application-compartment-and-nosecurityfiltering"></div>

## 应用隔间与 NoSecurityFiltering

[应用隔间](NoSecurityIsolation.md) 模式不会自动在配置中设置 `DisableObjectFilter=y`。

对于新建的应用隔间进程，[无安全过滤](NoSecurityFiltering.md) 会在运行时启用相应的文件、注册表项与对象过滤禁用状态。这包括直接由 `DisableObjectFilter` 控制的同一个按进程对象过滤状态，但它仍然不会注销全局回调，也不会改变其他沙盒。

<div id="ipc-process-rules"></div>

## IPC 进程规则

在正常的对象过滤下，如下面向进程目标的形式可以在不禁用整个沙盒过滤器的情况下，允许或拒绝特定访问：

```ini
OpenIpcPath=$:target.exe
ReadIpcPath=$:target.exe
ClosedIpcPath=$:target.exe
```

参见 [开放 IPC 路径](OpenIpcPath.md)、[读取 IPC 路径](ReadIpcPath.md) 与 [封禁 IPC 路径](ClosedIpcPath.md)。与 `DisableObjectFilter=y` 相比，这些规则可以提供范围更窄的兼容性例外。

<div id="sandman-configuration"></div>

## SandMan 配置

SandMan 没有为 `DisableObjectFilter` 提供专门的沙盒复选框；它是一项高级 INI/配置选项。SandMan 的不安全配置检测会识别该设置，不过显示的状态中，其他沙盒状态警告可能优先。

<div id="applying-changes"></div>

## 应用更改

该设置在进程初始化期间存储到每个沙盒化进程的驱动程序状态中。重新加载配置不会为已经在运行的进程重写该状态。

更改 `DisableObjectFilter` 后，请重启受影响的沙盒化进程。若要一致地测试该更改，重启沙盒化进程树是合适的做法。通常不需要重启 Windows。

<div id="version-history"></div>

## 版本历史

设置元数据将 `DisableObjectFilter` 标记为在 Sandboxie Plus 0.9.2 中引入。对应的进程状态赋值在该旧标签中并未生效；生效的按进程退出（opt-out）选项与对象管理器回调功能则在 Sandboxie Plus 1.0.0 / Classic 5.55.0 中已经存在并有公开文档。

回调层自 Sandboxie Plus 1.0.16 / Classic 5.55.16 起默认启用，因此过去添加 `EnableObjectFiltering=y` 的要求不再适用。

<div id="related-pages"></div>

## 相关页面

- [启用对象过滤](EnableObjectFiltering.md)
- [无安全过滤](NoSecurityFiltering.md)
- [无安全隔离](NoSecurityIsolation.md)
- [保密沙盒](ConfidentialBox.md)
- [禁用文件过滤器](DisableFileFilter.md)
- [禁用键过滤](DisableKeyFilter.md)
- [Sandboxie Ini](SandboxieIni.md)
