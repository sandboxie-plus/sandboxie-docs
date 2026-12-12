# 保护主机镜像

_ProtectHostImages_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它会保护那些主可执行映像来自宿主的特定沙盒化进程，使其不受源自沙盒内部的可执行内容的影响。

```ini
[DefaultBox]
ProtectHostImages=y
```

该设置默认处于禁用状态，并且需要当前有效的支持者证书。

<div id="behavior"></div>

## 行为

启用该设置后，驱动程序会找出可执行文件从宿主加载、而非从沙盒加载的沙盒化进程。对于这些进程，驱动会在正常映像加载期间阻止来自沙盒内路径的可执行映像映射。这样做的目的是防止被放入沙盒的 DLL 或其他可执行映像被加载进一个以沙盒方式运行的、安装在宿主上的程序。

当前驱动程序还会阻止自身的可执行文件来自沙盒的进程获得对受保护主机映像进程的写访问权限，即使两者位于同一个沙盒内；它还会阻止该沙盒内映像进程通过受保护的路径启动主机映像子进程。

该设置并不能阻止每一次 DLL 或映像加载、每一种形式的代码注入，也不能阻止与宿主进程的所有交互。可执行映像映射检查对进程创建期间所需的映射设有有限例外；针对进程创建的独立 `ProtectHostImages` 检查仍会生效。应用程序兼容性也可能要求设置文件迁移例外。

对于 [应用隔间](../PlusContent/compartment-mode.md) 沙盒（`NoSecurityIsolation=y`），`ProtectHostImages` 处于禁用状态。它与 [保密沙盒](ConfidentialBox.md) 互相独立：前者限制沙盒内的映像操作及相关进程操作，后者限制从宿主打开的进程/线程句柄。

<div id="compatibility"></div>

## 兼容性

阻止沙盒内的可执行映像，可能会影响那些期望把已安装模块复制到沙盒内并从沙盒加载的应用程序。当前的默认模板已为 Firefox 系列浏览器的常见安装位置加入迁移例外。若自定义安装路径受到影响，可能需要为其添加等效的 `DontCopy` 规则。

启用通知后，Sandboxie 会在可执行映像加载被阻止时发出消息 1305。相关的 `NotifyImageLoadDenied` 设置默认启用，其 SandMan 控件也已提供。

<div id="sandman-configuration"></div>

## SandMan 配置

该控件位于：

**沙盒选项 > 高级选项 > Dll && 扩展 > 映像保护**

其当前标签为：

**阻止安装在宿主上的沙盒程序从沙盒内部加载 DLL 文件**

相邻的 **当一个程序试图加载一个沙盒内部的 DLL 文件时，提示问题代码 SBIE1305** 复选框控制 `NotifyImageLoadDenied`。SandMan 支持全局的 `ProtectHostImages` 默认值，并允许按沙盒覆盖。

驱动程序会在沙盒化进程初始化时记录 `ProtectHostImages`。更改后请重启受影响的沙盒化进程树。

<div id="version-history"></div>

## 版本历史

`ProtectHostImages` 与 `NotifyImageLoadDenied` 于 Sandboxie Plus 1.9.0 / Classic 5.64.0 引入。针对 Firefox 系列浏览器的兼容性修复随后在 Sandboxie Plus 1.15.4 / Classic 5.70.4 提供。

<div id="related-pages"></div>

## 相关页面

- [保密沙盒](ConfidentialBox.md)
- [加密沙盒](../PlusContent/BoxEncryption.md)
