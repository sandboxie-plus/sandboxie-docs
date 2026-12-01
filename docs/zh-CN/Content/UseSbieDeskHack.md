# 使用 SbieDesk Hack

`UseSbieDeskHack` 自 1.1.2 / 5.56.2 起可供更多进程使用，用于解决 Sandboxie 受限令牌下部分窗口对象安全信息查询和桌面创建操作的兼容性问题。它是 [Sandboxie Ini](SandboxieIni.md) 中的一项设置，默认启用，支持整个沙盒和按程序映像配置。[^1][^2]

<div id="syntax"></div>

## 语法

`UseSbieDeskHack=(y|n)`

`UseSbieDeskHack=<program>,(y|n)`

- `y` 启用由此设置控制的兼容性处理。没有匹配的配置覆盖时，这是默认值。
- `n` 对相应程序禁用这些处理，但下文所述的内置例外仍可能生效。
- `<program>` 指定可执行程序映像，例如 `program.exe`。映像匹配还支持进程组、通配符和否定选择器。匹配的正向映像或进程组规则优先于否定规则，后者优先于匹配所有程序的 `*` 选择器或不带选择器的值；优先级相同时，以配置枚举顺序中较后的条目为准。[^3]

<div id="usage"></div>

## 用法

在一个沙盒中禁用通用兼容性处理：

```ini
[DefaultBox]
UseSbieDeskHack=n
```

或者保留默认启用的行为，仅对一个可执行程序禁用：

```ini
[DefaultBox]
UseSbieDeskHack=program.exe,n
```

修改后，重新启动受影响的应用程序或其沙盒进程树。此设置既影响钩子的安装，也影响运行时重试。

<div id="security-information-queries"></div>

## 安全信息查询

对于部分失败的窗口对象 DACL 查询，Sandboxie 可以使用其占位 Window Station 重试。这仅涉及特定的 `GetSecurityInfo` 和相关 NTMARTA 兼容性路径，并非重定向所有安全描述符请求。对于内部识别为特定浏览器映像类型的进程，还存在范围有限的 `SetSecurityInfo` 兼容性处理；它不会让所有操作都返回成功。[^2]

<div id="desktop-creation"></div>

## 桌面创建

`CreateDesktopA/W` 包装函数按以下顺序处理：[^4]

1. 调用原生 Windows API，成功后立即返回。
2. 如果占位 Window Station 可用，临时切换到该窗口站并使用原始参数重试。此重试不受 `UseSbieDeskHack` 控制。
3. 如果仍然失败，且此设置或内置映像例外允许，则将设备、显示模式和安全属性参数设为 null 后重试。
4. 如果此前保存了原窗口站，则恢复它。返回成功创建的桌面句柄，或进入 Sandboxie 的最终兼容性回退路径。

最终回退路径会记录失败并返回事件句柄，而不是真正的桌面句柄。应用程序不得将其视为成功创建了可用的 Windows 桌面。禁用此设置不会移除该最终回退路径。[^4]

此钩子组没有安装对应的 `CreateDesktopEx` 钩子。对于通常的 `Default` 路径，独立的 `OpenDesktop` 包装函数可以返回真实交互式桌面的复制句柄；该行为不受此设置控制。[^5]

> [!NOTE]
> 对于内部识别为 Chrome、Firefox 或 Acrobat Reader 映像类型的进程，`UseSbieDeskHack=n` 不会禁用所有相关兼容性处理。这些内置例外独立于配置值。[^2][^4]

启用 [OpenWndStation](OpenWndStation.md) 时，不会安装通常的桌面钩子组及相关安全信息钩子。应用隔间模式也会绕过通常的桌面钩子组。此选项不会恢复这些路径。[^2][^5]

<div id="sandbox-options"></div>

## 沙盒选项

在 SandMan 中，打开**沙盒选项 > 各种选项 > 兼容性**，使用：

**对所有进程应用桌面对象解决方案**（英文：**Use desktop object workaround for all processes**）[^6]

该复选框默认选中。取消选中会写入 `UseSbieDeskHack=n`；选中则移除沙盒中不带程序选择器的值，而不是写入 `y`。按映像配置的条目会保留，继承的配置值可能因此生效。SandMan 也支持对此选项按程序映像编辑。[^7]

运行时支持位于 Sandboxie 的共享组件中；存在此 SandMan 控件不代表 Sandboxie Control 经典界面中也有对应控件。

<div id="version-history"></div>

## 版本历史

- **在 1.8.2 / 5.63.2 中变更：** 默认启用。[^8]

<div id="related-pages"></div>

## 相关页面

- [沙盒桌面与 Window Station](SandboxDesktop.md)
- [OpenWndStation](OpenWndStation.md)
- [UseSbieWndStation](UseSbieWndStation.md)
- [特殊图像分类](SpecialImage.md)

[^1]: 来源： [1.1.2 / 5.56.2 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L2761-L2772).
[^2]: 来源： [ADVAPI security-information wrappers](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L508-L547), [NTMARTA security-information wrappers](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L733-L769), [ADVAPI hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L244-L253) and [NTMARTA hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L685-L688), 1.19.1 / 5.74.1.
[^3]: 来源： [Image-selector matching and priority](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L257-L315) and [effective-value selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L418-L450).
[^4]: 来源： [CreateDesktopA/W retries and final fallback](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L657-L750).
[^5]: 来源： [Hook selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L280) and [OpenDesktop handling](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L755-L850).
[^6]: 界面译文来源：[当前上游简体中文 Qt 目录](https://github.com/sandboxie-plus/Sandboxie/blob/e68df2f9564c396c749dbaf122b6fb3735a439c1/SandboxiePlus/SandMan/sandman_zh_CN.ts)，`OptionsWindow` 上下文中的已完成译文。这一目录修订用于核对界面用语，不改变本文依据的英文内容及运行时版本。
[^7]: 来源： [SandMan image-aware option](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L74-L75), [loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L204-L205), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L450-L451), and [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199).
[^8]: 来源： [1.8.2 / 5.63.2 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L2034-L2048).