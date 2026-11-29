# 沙盒桌面与 Window Station

## 概述

Sandboxie 通常不会给每个沙盒分配一套长期存在的 Windows Window Station 和桌面。它在 GUI 初始化和兼容处理时使用的是临时的占位 GUI 对象，以及对句柄的受控替换。一个正常的沙盒化 GUI 进程最终连接的是交互式 Window Station 和桌面，而不是停留在专属于该沙盒的 Win32 桌面上。

本文介绍这一架构，以及影响它的三个设置：

| 设置 | 默认值 | 作用范围 | 当前作用 |
| --- | --- | --- | --- |
| `OpenWndStation` | `n` | 整个沙盒 | 对桌面／Window Station 隔离路径的宽泛兼容性放宽 |
| `UseSbieWndStation` | `y` | 整个沙盒或按映像 | `CreateWindowStation` 失败后回退到占位 Window Station |
| `UseSbieDeskHack` | `y` | 整个沙盒或按映像 | 窗口对象安全与 `CreateDesktop` 的兼容变通 |

`OpenWndStation` 会改变令牌构造、GUI 初始化、钩子安装和作业对象 UI 限制。两个 `UseSbie*` 设置则是在常规模型内部提供范围更窄的兼容回退。

## Windows 对象模型

与这些设置相关的 Windows GUI 对象层级如下：

```text
会话（Session）
  |
  +-- Window Station
        |
        +-- 桌面（Desktop）
              |
              +-- 窗口 / GUI 对象
```

进程关联到某个 Window Station，每个 GUI 线程关联到某个桌面。交互式 Window Station 通常名为 `WinSta0`，属于该 Window Station 的桌面可以显示交互式用户界面元素并接收用户输入。

## Sandboxie 的常规 GUI 初始化

使用默认设置时：

```ini
OpenWndStation=n
```

Sandboxie 通过下面的高层流程初始化 GUI 进程：

```text
受限的沙盒化进程
        |
        v
Sandboxie 通过 SbieSvc 获取 GUI 对象和句柄
        |
        v
临时的占位 Window Station 和桌面引导
        |
        v
第一次 GUI 转换
        |
        v
Sandboxie 换成真实交互式 Window Station 和桌面的句柄
        |
        v
正常的沙盒化 GUI 执行
```

各主要组件的职责并不相同：

- SbieDll 安装 GUI 与 API 钩子，协调引导过程，替换特定句柄，并实现兼容回退。
- SbieSvc 及其 GuiServer 创建或获取占位 GUI 对象，为该进程复制合适的句柄，并施加相关的作业对象 UI 限制。
- 驱动程序参与令牌构造，以及该模型所需的令牌行为。
- 另外还有独立的 Win32k 钩子与过滤机制，但它们并不是本页三个设置的主要实现方式。

## 占位 Window Station

Sandboxie 的占位 Window Station 是真实存在的、非交互式的 Win32 Window Station 对象，而不是凭空造出来的伪句柄。它内部有真实的桌面，在 GUI 引导和兼容回退期间可供受限进程使用。

这个占位 Window Station 并不是长期存在、每个沙盒独一份的 Window Station，它的桌面也不是应用最终的交互式桌面。当应用在受限令牌下无法正常创建或查询某个 GUI 对象时，Sandboxie 可以复用这个占位对象。

## `OpenWndStation`

```ini
OpenWndStation=y
```

`OpenWndStation` 是作用于整个沙盒的布尔设置，默认值为 `n`。

启用后，常规的 GUI 隔离与引导路径会被改动，使 Windows 能把进程更直接地连接到交互式 Window Station 和桌面。当前的效果包括：

- 跳过常规的临时 `DesktopName` 和占位对象引导行为；
- 绕过 Sandboxie 桌面与 Window Station 仿真钩子中的一部分；
- 相关令牌路径改用低完整性级别，而不是常规的不受信任完整性级别；
- 保留带 `SE_GROUP_LOGON_ID` 标记的令牌组，而不是对它施加常规的组限制；
- 省去一组通常经由该路径施加的作业对象 UI 限制。

在三个设置中，它对兼容性的放宽最宽。但它既不会让进程拿到未经改动的主机令牌，也不等于可以不受限制地访问所有 GUI 对象。

### 令牌与完整性行为

该 GUI 模型的常规令牌路径使用不受信任完整性。设置 `OpenWndStation=y` 后改用低完整性，并保留登录 SID 组。

还有两个相关令牌设置会影响这一区别：

- `NoUntrustedToken=y` 独立地选择低完整性而非不受信任完整性。
- `KeepTokenIntegrity=y` 保留源完整性级别，在这一点上优先于“低完整性还是不受信任完整性”的选择。

这些效果不会顺带保留管理员组、特权或源令牌的其它任何属性。这些具体改动之外的令牌筛选仍然照旧独立生效。

### 作业对象 UI 限制

设置 `OpenWndStation=y` 时，Sandboxie 不会通过这条路径施加常规的基础作业对象 UI 限制集。当前被省去的限制包括：

- `JOB_OBJECT_UILIMIT_EXITWINDOWS`；
- `JOB_OBJECT_UILIMIT_HANDLES`；
- `JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS`；
- `JOB_OBJECT_UILIMIT_READCLIPBOARD`。

进程仍可能被放入 Sandboxie 的作业对象中；该设置改变的是经由这条路径施加的 GUI 相关限制。

### GUI 钩子的边界

在常规隔离下，Sandboxie 会为特定的桌面和 Window Station API 安装兼容钩子。设置 `OpenWndStation=y` 后，`Gui_InitEnum` 这一组桌面与 Window Station 钩子不再安装。其它 GUI 钩子和窗口策略机制仍独立起作用。

具体来说，`OpenWndStation` 不会直接关闭：

- 文件系统或注册表隔离；
- IPC 隔离；
- 网络限制；
- 所有 Sandboxie GUI 钩子；
- 窗口类策略；
- 所有剪贴板处理；
- 所有令牌限制。

它是有针对性的兼容性放宽，不是对沙盒的整体绕过。

## `UseSbieWndStation`

```ini
UseSbieWndStation=y
```

该设置默认启用，同时支持作用于整个沙盒和按映像覆盖两种写法，例如：

```ini
UseSbieWndStation=program.exe,n
```

当前运行时在 Sandboxie 对 `CreateWindowStationA` 和 `CreateWindowStationW` 的包装函数中使用 `UseSbieWndStation`：

```text
应用调用 CreateWindowStation
        |
        v
Sandboxie 调用真实 API
        |
        +-- 成功 -> 返回新建的 Window Station
        |
        v
创建失败
        |
        v
若 UseSbieWndStation 生效且占位 Window Station 可用
        |
        v
返回占位 Window Station 的句柄
```

因此，`UseSbieWndStation` 让 Sandboxie 在应用创建 Window Station 失败时，把占位 Window Station 作为兼容回退。它不会把所有进程都强行放到占位 Window Station 上，不会为每个沙盒单独创建 Window Station，不控制主要的 `CreateDesktop` 重试路径，也不改变进程令牌或作业对象 UI 限制。

SandMan 的标签和部分历史描述比当前的实际行为更宽泛。这项设置起源于早期桌面与 Window Station 兼容工作，但当前的可执行路径主要在 `CreateWindowStation` 失败之后才用它。

即便设置 `UseSbieWndStation=n`，当前的内置兼容处理仍可能为内部归类为 Chrome 或 Firefox 映像类型的进程保留占位 Window Station 回退。所以关掉该设置并不能移除所有特殊映像回退。

## `UseSbieDeskHack`

```ini
UseSbieDeskHack=y
```

该设置默认启用，并支持按映像覆盖：

```ini
UseSbieDeskHack=program.exe,n
```

当受限令牌的行为使应用无法正常完成窗口对象安全查询和桌面创建时，`UseSbieDeskHack` 会为它们提供兼容性重试。

### 安全信息查询

Sandboxie 可以针对占位 Window Station，重试某些失败的窗口对象 DACL 安全查询。这适用于特定的 `GetSecurityInfo` 及相关 NTMARTA 兼容路径；它不会重定向所有安全描述符请求。

对某些内部归类的浏览器映像，还有范围很窄的 `SetSecurityInfo` 兼容处理。这不是普遍适用的“假成功”行为。

### `CreateDesktop` 兼容性

`CreateDesktopA/W` 的高层流程是：

```text
先尝试常规的 Windows CreateDesktop 操作
        |
        v
如有需要，改用 Sandboxie 的占位 Window Station 重试
        |
        v
若 UseSbieDeskHack 适用，改用简化后的
设备与安全参数重试
        |
        v
返回结果，或施加 Sandboxie 的兼容回退
```

Sandboxie 目前没有为 `CreateDesktopEx` 安装对应的钩子。

对 `OpenDesktop`，常规的 `Default` 桌面路径可以返回真实交互式桌面的复制句柄。其它失败则走 Sandboxie 的兼容路径。

设置 `OpenWndStation=y` 时，常规 `Gui_InitEnum` 中的 `CreateDesktop` 和 `OpenDesktop` 钩子不再安装。这部分路径上，应用看到的是 Windows 原生 API 的行为，受其令牌和可用 Window Station 权限的约束。其它与桌面相关的 GUI 钩子仍可能保持有效。

即便设置 `UseSbieDeskHack=n`，当前源码仍会为内部归类为 Chrome、Firefox 或 Acrobat Reader 映像类型的进程保留内置兼容行为。按沙盒或按映像设置的 `n` 并不会为这些映像类型关掉所有相关回退。

## 相互作用与边界

### `NoSecurityIsolation`

设置 `NoSecurityIsolation=y` 时，重要的常规路径本就被绕过了，包括主令牌替换、常规 Sandboxie GUI 引导、相关的桌面与 Window Station 钩子集合，以及同一条作业 UI 限制路径。因此对这几个具体机制来说，`OpenWndStation` 在很大程度上是多余的。

应用隔间模式仍可能保留独立的 GUI、窗口消息和窗口类策略。不应把它描述为没有 GUI 隔离。

### 窗口类策略

`OpenWinClass`、`ClosedWinClass` 和 `NoRenameWinClass` 控制的是相关但独立的窗口策略机制。`OpenWndStation` 不会让这些设置普遍变得多余。参见[开放窗口类](OpenWinClass.md)和[不重命名窗口类](NoRenameWinClass.md)。

### 剪贴板

剪贴板与 Window Station 相关联，但 Sandboxie 另外还实现了独立的剪贴板钩子和代理行为。`OpenWndStation` 省去了 `JOB_OBJECT_UILIMIT_READCLIPBOARD`，但它既不能替代、也不会关闭 Sandboxie 的全部剪贴板处理。

<div id="win32k-and-other-desktop-options"></div>

### Win32k 与其它桌面选项

本页的设置主要通过 SbieDll 的 USER32、ADVAPI 和 NTMARTA 钩子、SbieSvc/GuiServer 的行为，以及驱动程序的令牌调整来实现。独立的 Win32k 钩子与过滤机制不在本页范围内。

`NoSandboxieDesktop` 是另一个更宽泛的调试与兼容选项，可以绕过 Sandboxie 的常规桌面代理和引导。

安全桌面与 UAC 行为走的是另一套流程。参见[安全桌面上的提示](PromptOnSecureDesktop.md)和[使用 Sandboxie UAC](UseSandboxieUAC.md)。

## SandMan 配置

### `OpenWndStation`

位置：**沙盒选项 > 安全选项 > 安全隔离 > 桌面隔离**

标签：**Open Window Station (improves compatibility by reducing desktop isolation)**

复选框默认不勾选。勾选会写入 `OpenWndStation=y`；取消勾选会移除显式值，改用默认的关闭状态。所谓桌面隔离被削弱，指的是上文所述的引导行为、部分钩子、令牌完整性、登录 SID 处理，以及作业对象 UI 限制这几个方面叠加起来的变化。

### `UseSbieWndStation`

位置：**沙盒选项 > 各种选项 > 兼容性**

标签：**Emulate sandboxed window station for all processes**

复选框默认勾选。默认状态通常不需要写任何显式键；取消勾选会写入 `UseSbieWndStation=n`。该标签比当前的实际行为更宽泛：现在主要把这项设置当作 `CreateWindowStation` 失败后的回退。

### `UseSbieDeskHack`

位置：**沙盒选项 > 各种选项 > 兼容性**

标签：**Use desktop object workaround for all processes**

复选框默认勾选。默认状态通常不需要写任何显式键；取消勾选会写入 `UseSbieDeskHack=n`。

这三个设置都没有发现专门的新建沙盒向导控件或证书方面的限制。尽管当前设置元数据对两个 `UseSbie*` 选项的描述比较简略，SandMan 实际上也为它们支持按映像编辑。

## 应用配置更改

`OpenWndStation` 影响令牌构造、GUI 初始化、钩子安装和作业对象设置。改动后要重建或重启受影响的沙盒化进程树；已在运行的进程不会重建它的令牌、作业对象或桌面引导。

`UseSbieWndStation` 是在 `CreateWindowStation` 兼容处理期间查询的，但仍建议重启受影响的程序，好让占位对象和钩子处于可预期的初始化状态。`UseSbieDeskHack` 同时影响钩子安装和运行时的兼容重试，因此它改动之后，受影响的程序或进程树同样要重启。

通常不需要重启 SandMan、SbieSvc 或驱动程序。

## 失败行为

在创建占位 GUI 对象、获取或复制真实的 Window Station 与桌面句柄、完成 GUI 引导，以及处理对 `CreateWindowStation`、`CreateDesktop` 和 `OpenDesktop` 的原生调用与兼容调用时，都可能出错。

对于其中一部分失败，Sandboxie 会重试或施加兼容回退；另一些失败则会导致单次 API 调用或 GUI 初始化失败。应用不应依赖某个统一的错误码，也不应依赖兼容句柄的内部形式。

## Sandboxie Plus 与 Classic

这些设置的运行时支持由 Sandboxie 的共享组件实现。当前控件由 SandMan 提供，兼容的 INI 设置也能被共享运行时读取。在 Sandboxie Control Classic 界面中并未确认存在等效的当前控件，因此不要假定两者的界面是对等的。

## 版本历史

- 在 Sandboxie Plus 0.7.3 / Classic 5.49.5 之前，Chrome 和 Firefox 映像类型就已经享有一些专门的兼容行为。
- Sandboxie Plus 0.7.3 / Classic 5.49.5 引入 `UseSbieWndStation`。
- Sandboxie Plus 1.0.6 / Classic 5.55.6 把 `UseSbieWndStation=y` 设为默认值。
- Sandboxie Plus 1.1.2 / Classic 5.56.2 加入 `UseSbieDeskHack`，供更多进程使用。
- Sandboxie Plus 1.8.2 / Classic 5.63.2 把 `UseSbieDeskHack` 改为默认启用。
- `OpenWndStation` 的元数据在 Sandboxie Plus 1.14.9 / Classic 5.69.9 中引入，而当前主要的 GUI 引导行为出现在 1.15.0 / 5.70.0 的开发过程中。
- Sandboxie Plus 1.15.6 / Classic 5.70.6 修复了一处 Windows 10 蓝屏问题，涉及 `OpenWndStation=y` 与调用 `CreateDesktopA/W` 的应用。当前实现通过在该模式下省去常规的作业对象 UI 限制来避开相关条件；这属于历史问题，不是当前可复现的限制。
- Sandboxie Plus 1.16.7 / Classic 5.71.7 修复了 `OpenWndStation=y` 与 `SandboxieAllGroup=y` 之间的相互影响。当前令牌处理会在加入 Sandboxie 组之前先保留登录 SID。

## 相关页面

- [Sandboxie Ini](SandboxieIni.md)
- [使用 SbieDesk Hack](UseSbieDeskHack.md)
- [开放窗口类](OpenWinClass.md)
- [不重命名窗口类](NoRenameWinClass.md)
- [安全桌面上的提示](PromptOnSecureDesktop.md)
- [使用 Sandboxie UAC](UseSandboxieUAC.md)
- [特殊映像](SpecialImage.md)
