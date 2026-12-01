# ARM64 与 CHPE 兼容性

Sandboxie 在 Windows on ARM64 上支持多种进程架构，但它们走的注入路径并不相同。它提供的 CHPE 变通方案，主要是为了让 x86 进程（包括由强制规则选中的程序）能与 Sandboxie 的 x86 钩子兼容。它不是一项安全加固设置。

## 支持的架构

| Windows on ARM64 上的进程 | Sandboxie 当前的行为 |
| --- | --- |
| 原生 ARM64 | 由 ARM64 驱动程序、底层注入、系统调用钩子和 SbieDll 构建提供支持。 |
| ARM64 上的 x64 进程 | 按 AMD64 目标识别，由 Sandboxie 通过其 ARM64EC 专用的底层注入路径和 ARM64EC 版 SbieDll 处理。这与原生 ARM64 不同，也不保证每个应用都兼容。 |
| 不带 CHPE 二进制文件的仿真 x86 | 通过 x86/WoW64 路径和 x86 版 SbieDll 支持。 |
| ARM32 | 未实现；尝试注入沙盒时会报 `SBIE2338`，进程无法在沙盒中启动。ARM32 不是 x86。 |

Sandboxie 在注入时检测目标进程的架构。对 ARM64 上的 x64 目标，Sandboxie 会使用内部的 ARM64EC 专用注入数据和 ARM64EC 版 SbieDll。这里描述的是 Sandboxie 的实现路径，不应据此认为 x64 仿真与 ARM64EC 是可以互换的架构术语。用户不需要在沙盒选项里另选一个 ARM64EC 模式。这条路径也与下面针对 x86 的 CHPE 变通方案不同。

## 为什么 x86 CHPE 需要处理

在 Windows on ARM64 上，某些 x86 进程会使用 CHPE 混合系统二进制文件。Sandboxie 当前的 x86 注入路径期望拿到 `SysWOW64` 中普通的 x86 `ntdll.dll`，而不是 `SyChpe32` 中专供 CHPE 使用的 `ntdll.dll`。当普通 x86 模块缺失时，注入会以 `SBIE2338` 的 CHPE 形式失败。

正因如此，Sandboxie 通常会安排新的 x86 进程使用非 CHPE 的系统二进制文件。这对[强制程序](ForceProcess.md)和[强制文件夹](ForceFolder.md)尤其重要：被选中强制的宿主进程，可能在 Sandboxie 尝试注入之前就已经用 CHPE 二进制文件启动了。

<div id="disablechpe-and-its-global-scope"></div>

## DisableCHPE 及其全局作用范围

在 ARM64 构建上，SbieSvc 在启动时从全局配置读取布尔值 `DisableCHPE`，默认是 `y`。启用后，且服务的驱动辅助启动成功时，SbieSvc 会在下面这个**宿主**注册表项下设置 `LoadCHPEBinaries=0`：

```text
HKLM\SOFTWARE\Microsoft\Wow64\x86\xtajit
```

该注册表项在宿主上对所有 x86 进程的创建生效。因此，SbieSvc 运行期间，这个默认变通方案可能影响沙盒**之外**新启动的 x86 进程；它不是逐沙盒设置，也不是修改某一个应用的映像选项。它不会追溯修改已在运行的进程。

如果不想让服务改动整台主机的注册表，可以这样关闭：

```ini
[GlobalSettings]
DisableCHPE=n
```

这是高级的兼容性取舍，不是推荐的通用配置。写在单个沙盒节里的值不会影响服务读取的全局值。这项设置也不是独立的 ARM64EC 开关。

### 备份、还原与失败情形

启用变通方案时，SbieSvc 会打开或创建上述宿主注册表项。如果 `LoadCHPEBinaries_old` 不存在，而现有的 `LoadCHPEBinaries` 值可以读取，它就把该值保存为 `LoadCHPEBinaries_old`；它不会覆盖已有的备份。随后它尝试写入 `LoadCHPEBinaries=0`。如果原本没有这个值，就没有旧值可保存。

在变通方案启用的情况下正常停止服务或关机时，SbieSvc 会尝试还原保存的值并删除备份。如果没有备份，它改为删除 `LoadCHPEBinaries`。这些都只是尝试，并不保证成功：打不开注册表项就无法完成改动或还原，而且代码并不检查每次读、写、删的结果。部分注册表操作失败或异常关机，都可能让宿主的 CHPE 配置与原状态不同，包括留下 `LoadCHPEBinaries=0`。变通方案仍启用时的再次启动会保留已有备份，并可能在之后的正常停止时还原它；以 `DisableCHPE=n` 启动则不会走这条还原路径。不要指望崩溃后能自动恢复。

## `DisableCHPE=n` 会怎样

`DisableCHPE=n` 会阻止 SbieSvc 在启动时执行那次针对 `xtajit` 的全局写入。只要 Windows 和进程自身的其它配置允许，普通的新 x86 宿主进程就可以使用 CHPE。如果这样的进程匹配 `ForceProcess` 或 `ForceFolder`，并且是用 CHPE 二进制文件启动的，Sandboxie 的注入就找不到期望的普通 x86 `ntdll.dll`：它会报 `SBIE2338 (CHPE)`，驱动程序把该进程标记为终止，而不是成功强制进盒。任何在进入 Sandboxie 注入环节时已加载 CHPE `ntdll.dll` 的 x86 目标，都可能遇到同样的注入失败；这个错误并不专属于强制规则。

这个退出选项**不会**关闭 Sandboxie 的逐进程 CHPE 处理。与那次全局注册表写入不同，SbieSvc 会在服务进程中安装 SbieDll 的映像选项钩子，SbieDll 会在进程初始化期间安装相应的钩子，ARM64 的底层 x86 路径也有自己的等效处理。这些路径会针对相关的进程创建查询报告 `LoadCHPEBinaries=0`，且不受 `DisableCHPE` 配置值控制。因此，沙盒化进程及其子进程仍可能在不使用 CHPE 的情况下创建；`DisableCHPE=n` 并不承诺每个 x86 进程都会用上 CHPE。

## 架构相关的失败与 `SBIE2338`

当前 ARM64 注入路径会因两种不同情况报出 `SBIE2338`：不受支持的 ARM32 目标（`ARM32`），以及找不到普通 `SysWOW64` `ntdll.dll` 的 x86 目标（`CHPE`）。无论哪种情况，失败的注入都会报告给驱动程序，由后者把该进程标记为终止。ARM64EC 路径是单独实现的；它的其它初始化失败不属于上述两种 `SBIE2338` 情形。

## 应用更改

全局 `DisableCHPE` 值在 SbieSvc 驱动辅助启动期间读取。SbieSvc 仍在运行时重新加载 Sandboxie.ini，既不会重新施加、也不会撤销那次宿主注册表改动。改动全局值后要重启 SbieSvc，并启动新的受影响的 x86 进程，才能观察到进程创建行为的改变。仅就这项设置而言，代码并不要求重启 Windows 或单独重启驱动程序。改动这个值也无法重建已在运行进程的架构或已注入的钩子。

SandMan 当前的选项界面里没有专门的 `DisableCHPE` 控件。请在 [Sandboxie Ini](SandboxieIni.md) 的全局节中手动配置。

## 版本历史

Sandboxie Plus 1.5.0 / Classic 5.60.0 引入 Windows on ARM64 支持，包括 ARM64/ARM64EC 注入与钩子、CHPE 变通方案，以及 ARM32 限制。后续版本修复了一些具体的 ARM64 兼容问题，包括 ARM64 的 FFS 钩子问题和 ARM64 上 x64 进程的启动问题。1.18.5 的源码改动强化了 ARM64 上针对 Chromium/Firefox 风格拦截器的钩子目标扫描；它不改变 `DisableCHPE` 配置，也不改变本文描述的 CHPE 生命周期。

## 相关页面

- [高级加载器与 SxS 兼容性](AdvancedLoaderCompatibility.md)介绍 ARM64 模板对 `DisableBoxedWinSxS` 的另一项用法。
- [宿主注入](HostInjection.md)介绍另一份 `HostInjectDllARM64` 清单。
- [功能对比](FeatureComparison.md)概述的是产品功能的可用情况，而不是各架构的注入细节。
