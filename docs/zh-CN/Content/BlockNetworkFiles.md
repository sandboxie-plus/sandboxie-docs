# 阻止网络文件访问

*BlockNetworkFiles* 控制沙盒化进程对网络共享中文件与文件夹的访问。它是一种文件路径限制，而不是防火墙，也不拦截互联网连接。

<div id="configuration-and-defaults"></div>

## 配置与默认值

```ini
[DefaultBox]
BlockNetworkFiles=y
```

取 `y` 时，网络共享路径在读取与写入两方面一开始都处于阻止状态，除非有匹配的文件访问规则允许访问。取 `n` 时，它们遵循正常的沙盒文件访问规则，这些规则仍可能对其加以限制。独立的网络策略也可能阻止访问共享所需的连接。

当不存在有效值时，驱动程序以 `n` 作为回退值，尽管设置元数据把 `y` 列为默认值。通常，由 SandMan 或 Sandboxie Control Classic 新建并初始化的沙盒会显式获得 `BlockNetworkFiles=y`。沙盒自身的设置值优先于从 `[GlobalSettings]` 继承的值。

<div id="network-file-scope-and-exceptions"></div>

## 网络文件范围与例外

该限制覆盖通过已识别的网络重定向器路径进行的文件访问，包括普通的 UNC 共享与映射的网络驱动器。它作用于网络文件系统路径，而不是封锁 SMB 数据包或端口。经由其他提供程序的访问，仍取决于 Sandboxie 能识别的路径以及其他适用规则。

更具体的文件访问规则可以允许访问选定的网络路径。例如，匹配的 `OpenFilePath` 可以允许直接访问宿主文件，而 `ReadFilePath` 可以允许读取但不允许写入。在规则特异性（rule specificity）模式下，`NormalFilePath` 可以为匹配的路径恢复正常的沙盒文件处理。这些规则还可以使用受支持的程序选择器或进程组选择器。结果取决于匹配的规则及其优先级；不应假定某条开放规则会覆盖所有独立的关闭规则。

`BlockNetworkFiles` 不能替代 [阻止 WinRM](BlockWinRM.md)、互联网访问规则或 [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)。反过来，在存在独立的网络或设备限制时，把它设为 `n` 也不能保证某个共享可被访问。

<div id="user-interface"></div>

## 用户界面

在 SandMan 中，请使用 **沙盒选项 > 网络选项 > 其它选项 > 拦截对网络文件和文件夹的访问，除非专门开放访问权限**。

在使用高级选项创建沙盒时，**沙盒隔离选项 > 网络访问权限 > 允许访问网络文件与文件夹** 的含义是反向的：勾选会写入 `BlockNetworkFiles=n`，取消勾选则写入 `y`。向导默认不勾选该访问复选框，并对加固型沙盒类型禁用它。

当网络文件阻止被禁用时，SandMan 可能会在沙盒状态中显示 **网络共享**。该状态指示不能替代对有效文件规则与网络规则的检查。

Sandboxie Control Classic 也在其沙盒设置界面中提供网络文件复选框。

<div id="applying-changes"></div>

## 应用更改

驱动程序在初始化每个沙盒化进程时读取该选项。更改后请重启受影响的沙盒化进程；已在运行的进程不会因该更改而重建其已存储的值。对于新启动的进程，通常不需要重启 SandMan、服务或驱动程序。

<div id="version-history"></div>

## 版本历史

设置元数据未标明引入版本。Sandboxie Plus 1.7.1 / Classic 5.62.1 修复了它与 `RestrictDevices=y` 的一处交互问题：此前尽管 `BlockNetworkFiles=y`，仍可访问映射的网络驱动器（[issue #2629](https://github.com/sandboxie-plus/Sandboxie/issues/2629)）。

<div id="related-pages"></div>

## 相关页面

- [阻止 WinRM](BlockWinRM.md)
- [Sandboxie Ini](SandboxieIni.md)
- [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)
