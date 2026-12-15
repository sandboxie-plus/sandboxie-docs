<div id="usesbiewndstation"></div>

# 使用 Sbie Window Station

`UseSbieWndStation` 自 0.7.3 / 5.49.5 起可用，它让 Sandboxie 在应用程序的 `CreateWindowStationA/W` 调用失败时返回自己的占位 Window Station（窗口站）。这是 [Sandboxie Ini](SandboxieIni.md) 中的一项兼容性设置，默认启用，既支持作用于整个沙盒的写法，也支持按映像的写法。[^1][^2]

<div id="syntax"></div>

## 语法

`UseSbieWndStation=(y|n)`

`UseSbieWndStation=<program>,(y|n)`

- `y` 允许回退到占位 Window Station。没有匹配的配置覆盖它时，这就是默认值。
- `n` 对受影响的程序关闭由该设置控制的回退，但仍受下文所述内置例外的约束。
- `<program>` 选择可执行程序映像，例如 `program.exe`。能识别映像的读取逻辑还支持进程组、通配符和否定选择器。匹配的正向映像/进程组规则优先于否定规则，否定规则优先于匹配所有程序的 `*` 选择器或不带选择器的值；优先级相同时，以配置枚举顺序中较后的条目为准。[^3]

<div id="usage"></div>

## 用法

在一个沙盒中关闭通用回退：

```ini
[DefaultBox]
UseSbieWndStation=n
```

或者保留默认的启用状态，只对一个可执行程序关闭：

```ini
[DefaultBox]
UseSbieWndStation=program.exe,n
```

更改该设置后，请重新启动受影响的应用程序，好让占位对象和钩子处于可预期的初始化状态。

<div id="compatibility-behavior-and-limits"></div>

## 兼容性行为与限制

`CreateWindowStationA/W` 包装函数会先调用真正的 Windows API。若调用成功，它们原样返回新建的 Window Station。只有调用失败之后，它们才返回占位 Window Station，而且仅当该句柄可用、并且该设置或某个内置例外允许时才这样做。否则，包装函数会记录失败并返回空句柄。[^2]

占位 Window Station 是真实存在的、非交互式的 Windows 对象。这项设置不会：

- 强制每个进程都使用该 Window Station；
- 创建长期存在、每个沙盒各一份的专属 Window Station；
- 控制 `CreateDesktop` 的重试路径；
- 更改进程令牌或作业对象 UI 限制。

> [!NOTE]
> `UseSbieWndStation=n` 不会为内部归类为 Chrome 或 Firefox 映像类型的进程关闭该回退。这些例外独立于该设置。[^2]

启用 [OpenWndStation](OpenWndStation.md) 时，常规的桌面与 Window Station 钩子组不会被安装，因此该设置无法恢复这条包装路径。应用隔间模式（Application Compartment）也会跳过该钩子组。[^4]

占位对象与常规 GUI 初始化之间的关系，参见[沙盒桌面与 Window Station](SandboxDesktop.md)。[使用 SbieDesk Hack](UseSbieDeskHack.md) 控制的是另一组兼容性变通。

<div id="sandbox-options"></div>

## 沙盒选项

在 SandMan 中，打开**沙盒选项 > 各种选项 > 兼容性**，使用：

**为所有进程模拟沙盒化的 Window Station（Emulate sandboxed window station for all processes）**

该标签比实际实现的行为更宽泛：这项设置主要控制 `CreateWindowStation` 调用失败之后的回退，而不是每个进程在正常工作时的 Window Station。

该复选框默认勾选。取消勾选会写入 `UseSbieWndStation=n`；勾选则移除沙盒中不带选择器的值，而不是写入 `y`。按映像配置的条目会保留，继承来的值可能因此生效。SandMan 也支持对该选项按映像编辑。[^5]

运行时支持由 Sandboxie 的各组件共享；这个 SandMan 控件并不表示它与 Sandboxie Control 经典版在界面上是对等的。

<div id="version-history"></div>

## 版本历史

- **在 1.0.6 / 5.55.6 中变更：** 默认启用。[^6]

<div id="related-pages"></div>

## 相关页面

- [沙盒桌面与 Window Station](SandboxDesktop.md)
- [OpenWndStation](OpenWndStation.md)
- [使用 SbieDesk Hack](UseSbieDeskHack.md)
- [特殊图像分类](SpecialImage.md)

[^1]: 来源：[0.7.3 / 5.49.5 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L3925-L3928)。
[^2]: 来源：[CreateWindowStationA/W wrappers and enabled fallback default](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L614-L649)，1.19.1 / 5.74.1。
[^3]: 来源：[Image-selector matching and priority](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L257-L315) 与 [effective-value selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L418-L450)。
[^4]: 来源：[Desktop and Window Station hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L250)。
[^5]: 来源：[SandMan image-aware option](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L74-L75)、[loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L204-L205)、[saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L450-L451)，以及 [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199)。
[^6]: 来源：[1.0.6 / 5.55.6 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L3173-L3184)。
