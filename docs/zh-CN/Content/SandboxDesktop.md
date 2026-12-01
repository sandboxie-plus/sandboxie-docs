# 沙盒桌面与 Window Station

<div id="overview"></div>

## 概述

Sandboxie 通常不会给每个沙盒分配一套长期存在、专属于该沙盒的 Windows Window Station 和桌面。它在 GUI 初始化和兼容处理期间使用的是临时的占位 GUI 对象，以及对句柄的受控替换。一个正常的沙盒化 GUI 进程最终连接的是交互式 Window Station 和桌面，而不是停留在专属于该沙盒的 Win32 桌面上。

本文介绍这一架构，以及影响它的三个设置：

| 设置 | 默认值 | 作用范围 | 当前作用 |
| --- | --- | --- | --- |
| [OpenWndStation](OpenWndStation.md) | `n` | 整个沙盒 | 对桌面／Window Station 隔离路径的宽泛兼容性放宽 |
| [UseSbieWndStation](UseSbieWndStation.md) | `y` | 整个沙盒或按映像 | `CreateWindowStation` 失败后回退到占位 Window Station |
| [UseSbieDeskHack](UseSbieDeskHack.md) | `y` | 整个沙盒或按映像 | 窗口对象安全与 `CreateDesktop` 的兼容变通 |

`OpenWndStation` 会改变令牌构造、GUI 初始化、钩子安装和作业对象 UI 限制。两个 `UseSbie*` 设置则是在常规模型内部提供范围更窄的兼容回退。

<div id="windows-object-model"></div>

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

进程关联到某个 Window Station，每个 GUI 线程关联到某个桌面。交互式 Window Station 通常名为 `WinSta0`；属于该 Window Station 的桌面可以显示交互式用户界面元素并接收用户输入。

<div id="normal-sandboxie-gui-initialization"></div>

## Sandboxie 的常规 GUI 初始化

使用默认设置时：

```ini
OpenWndStation=n
```

Sandboxie 通过以下高层流程初始化 GUI 进程：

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
Sandboxie 换成真实交互式
Window Station 和桌面的句柄
        |
        v
正常的沙盒化 GUI 执行
```

各主要组件的职责并不相同：

- SbieDll 安装 GUI 与 API 钩子，协调引导过程，替换选定的句柄，并实现兼容回退。
- SbieSvc 及其 GuiServer 创建或获取占位 GUI 对象，为该进程复制合适的句柄，并施加相关的作业对象 UI 限制。
- 驱动程序参与令牌构造，以及该模型所需的令牌行为。
- 另外还有独立的 Win32k 钩子与过滤机制，但它们并不是本页三个设置的主要实现方式。

<div id="dummy-window-station"></div>

## 占位 Window Station

Sandboxie 的占位 Window Station 是真实存在的、非交互式 Win32 Window Station 对象，而不是凭空造出来的伪句柄。它内部有真实的桌面，在 GUI 引导和兼容回退期间可供受限进程使用。

这个占位 Window Station 并不是长期存在、每个沙盒独一份的 Window Station，它的桌面也不是应用最终的交互式桌面。当应用在受限令牌下无法正常创建或查询某个 GUI 对象时，Sandboxie 可以复用这个占位对象。

<div id="openwndstation"></div>

## `OpenWndStation`

[OpenWndStation](OpenWndStation.md) 是这几个设置中对兼容性放宽最宽的一项。它作用于整个沙盒，默认关闭。启用它会跳过常规的占位对象引导、改变部分钩子，并放宽令牌与作业对象方面的限制；但它既不会让进程拿到未经改动的主机令牌，也不等于可以不受限制地访问所有 GUI 对象。

<div id="token-and-integrity-behavior"></div>

### 令牌与完整性行为

在常规的受限令牌路径下，启用 `OpenWndStation` 会选择低完整性而不是不受信任完整性，并保留登录 SID 组。`NoUntrustedToken` 和 `KeepTokenIntegrity` 可以各自独立地影响完整性的最终结果。细节与限制参见[令牌与完整性行为](OpenWndStation.md#token-and-integrity-behavior)。

<div id="job-object-ui-restrictions"></div>

### 作业对象 UI 限制

启用 `OpenWndStation` 会通过这条路径省去常规的基础作业对象 UI 限制集，但不会改变作业对象成员关系本身。受影响的限制项参见[作业对象 UI 限制](OpenWndStation.md#job-object-ui-restrictions)。

<div id="gui-hook-boundary"></div>

### GUI 钩子的边界

设置 `OpenWndStation=y` 时，常规的桌面与 Window Station 钩子组不再安装，因此两个 `UseSbie*` 设置也无法把这些包装恢复回来。其它 GUI 钩子、窗口类策略、剪贴板处理和非 GUI 隔离仍然各自独立生效。参见[GUI 初始化与钩子](OpenWndStation.md#gui-initialization-and-hooks)。

<div id="usesbiewndstation"></div>

## `UseSbieWndStation`

[UseSbieWndStation](UseSbieWndStation.md) 默认启用，支持整盒与按映像两种配置方式。在应用的 `CreateWindowStationA/W` 调用失败后，如果占位 Window Station 可用，包装函数可以返回它。

这是兼容性回退，不是给每个沙盒分配一个独立的常驻 Window Station。它不控制桌面创建、令牌构造或作业对象 UI 限制。即便配置值为 `n`，Chrome 和 Firefox 映像类型仍保留内置回退。语法、示例、GUI 控件与版本历史参见该独立页面。

<div id="usesbiedeskhack"></div>

## `UseSbieDeskHack`

[UseSbieDeskHack](UseSbieDeskHack.md) 默认启用，支持整盒与按映像两种配置方式。它提供选定的窗口对象安全查询变通处理，并增加一次桌面创建重试。即便配置值为 `n`，Chrome、Firefox 和 Acrobat Reader 映像类型仍保留相关的内置例外。

<div id="security-information-queries"></div>

### 安全信息查询

某些失败的窗口对象 DACL 查询可以针对占位 Window Station 重试。这不是重定向所有安全描述符请求，也不是普遍适用的“假成功”行为。参见[安全信息查询](UseSbieDeskHack.md#security-information-queries)。

<div id="createdesktop-compatibility"></div>

### `CreateDesktop` 兼容性

桌面创建先尝试常规 API，随后在占位 Window Station 可用时用它重试。`UseSbieDeskHack` 控制的是额外一次简化参数重试，而不是每一次重试或最终回退。常规钩子组不包含 `CreateDesktopEx`。

设置 `OpenWndStation=y` 时，常规的 `CreateDesktop` 和 `OpenDesktop` 包装函数不再安装。执行顺序、返回句柄的限制，以及独立的 `OpenDesktop` 行为，参见[桌面创建](UseSbieDeskHack.md#desktop-creation)。

<div id="interactions-and-boundaries"></div>

## 相互作用与边界

<div id="nosecurityisolation"></div>

### `NoSecurityIsolation`

设置 `NoSecurityIsolation=y` 时，重要的常规路径本就被绕过了，包括主令牌替换、常规 Sandboxie GUI 引导、相关的桌面与 Window Station 钩子集合，以及同一条作业 UI 限制路径。因此对这几个具体机制来说，`OpenWndStation` 在很大程度上是多余的。

应用隔间模式仍可能保留独立的 GUI、窗口消息和窗口类策略。不应把它描述为没有 GUI 隔离。

<div id="window-class-policy"></div>

### 窗口类策略

`OpenWinClass`、`ClosedWinClass` 和 `NoRenameWinClass` 控制的是相关但独立的窗口策略机制。`OpenWndStation` 不会让这些设置普遍变得多余。参见[开放窗口类](OpenWinClass.md)和[不重命名窗口类](NoRenameWinClass.md)。

<div id="clipboard"></div>

### 剪贴板

剪贴板与 Window Station 相关联，但 Sandboxie 另外还实现了独立的剪贴板钩子和代理行为。`OpenWndStation` 省去了 `JOB_OBJECT_UILIMIT_READCLIPBOARD`，但它既不能替代、也不会关闭 Sandboxie 的全部剪贴板处理。

<div id="win32k-and-other-desktop-options"></div>

### Win32k 与其它桌面选项

本页的设置主要通过 SbieDll 的 USER32、ADVAPI 和 NTMARTA 钩子、SbieSvc/GuiServer 的行为，以及驱动程序的令牌调整来实现。独立的 Win32k 钩子与过滤机制不在本页范围内。

`NoSandboxieDesktop` 是另一个更宽泛的调试与兼容选项，可以绕过 Sandboxie 的常规桌面代理和引导。

安全桌面与 UAC 行为走的是另一套流程。参见[安全桌面上的提示](PromptOnSecureDesktop.md)和[使用 Sandboxie UAC](UseSandboxieUAC.md)。

<div id="sandman-configuration"></div>

## SandMan 配置

<div id="sandman-configuration-openwndstation"></div>

### `OpenWndStation`

该控件位于 **沙盒选项 > 安全选项 > 安全隔离 > 桌面隔离（Sandbox Options > Security Options > Security Isolation > Desktop Isolation）**。标签与写入／复位行为参见 [OpenWndStation 沙盒选项](OpenWndStation.md#sandbox-options)。

<div id="sandman-configuration-usesbiewndstation"></div>

### `UseSbieWndStation`

该控件位于 **沙盒选项 > 各种选项 > 兼容性（Sandbox Options > Various Options > Compatibility）**。它的标签描述的是对所有进程的仿真，但其当前作用就是上文所述的创建失败回退。参见 [UseSbieWndStation 沙盒选项](UseSbieWndStation.md#sandbox-options)。

<div id="sandman-configuration-usesbiedeskhack"></div>

### `UseSbieDeskHack`

该控件同样位于 **沙盒选项 > 各种选项 > 兼容性（Sandbox Options > Various Options > Compatibility）**。参见 [UseSbieDeskHack 沙盒选项](UseSbieDeskHack.md#sandbox-options)。

勾选复选框的默认状态可能会移除沙盒上的显式值，从而让继承来的配置生效；它并不一定强制使用运行时默认值。各独立页面说明了具体的映射关系与按映像编辑的控件。

<div id="applying-configuration-changes"></div>

## 应用配置更改

`OpenWndStation` 影响令牌构造、GUI 初始化、钩子安装和作业对象设置。改动后要重建或重启受影响的沙盒化进程树；已在运行的进程不会重建它的令牌、作业对象或桌面引导。

`UseSbieWndStation` 是在 `CreateWindowStation` 兼容处理期间查询的，但仍建议重启受影响的程序，好让占位对象和钩子处于可预期的初始化状态。`UseSbieDeskHack` 同时影响钩子安装和运行时的兼容重试，因此它改动之后，受影响的程序或进程树同样要重启。

通常不需要重启 SandMan、SbieSvc 或驱动程序。

<div id="failure-behavior"></div>

## 失败行为

在创建占位 GUI 对象、获取或复制真实的 Window Station 与桌面句柄、完成 GUI 引导，以及处理对 `CreateWindowStation`、`CreateDesktop` 和 `OpenDesktop` 的原生调用与兼容调用时，都可能出错。

对于其中一部分失败，Sandboxie 会重试或施加兼容回退；另一些失败则会导致单次 API 调用或 GUI 初始化失败。应用不应依赖某个统一的错误码，也不应依赖兼容句柄的内部形式。

<div id="sandboxie-plus-and-classic"></div>

## Sandboxie Plus 与 Classic

这些设置的运行时支持由 Sandboxie 的共享组件实现。当前控件由 SandMan 提供，兼容的 INI 设置也能被共享运行时读取。在 Sandboxie Control Classic 界面中并未确认存在等效的当前控件，因此不要假定两者的界面是对等的。

<div id="version-history"></div>

## 版本历史

各个独立页面各自持有经过核对的、针对具体设置的历史记录：

- [OpenWndStation 的修复与兼容性变更](OpenWndStation.md#version-history)
- [UseSbieWndStation](UseSbieWndStation.md)，0.7.3 / 5.49.5 引入；[后续默认值变更](UseSbieWndStation.md#version-history)
- [UseSbieDeskHack](UseSbieDeskHack.md)，自 1.1.2 / 5.56.2 起可供更多进程使用；[后续默认值变更](UseSbieDeskHack.md#version-history)

<div id="related-pages"></div>

## 相关页面

- [Sandboxie Ini](SandboxieIni.md)
- [OpenWndStation](OpenWndStation.md)
- [UseSbieWndStation](UseSbieWndStation.md)
- [UseSbieDeskHack](UseSbieDeskHack.md)
- [开放窗口类](OpenWinClass.md)
- [不重命名窗口类](NoRenameWinClass.md)
- [安全桌面上的提示](PromptOnSecureDesktop.md)
- [使用 Sandboxie UAC](UseSandboxieUAC.md)
- [特殊图像分类](SpecialImage.md)
