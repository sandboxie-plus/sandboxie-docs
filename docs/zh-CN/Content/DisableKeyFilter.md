# 禁用键过滤

_DisableKeyFilter_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 v0.9.0 / 5.51.0 起可用。它禁用 Sandboxie 驱动程序的按进程注册表项过滤层（SbieDrv）中的部分强制执行，而不是 SbieDll 实现的独立注册表虚拟化。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]

DisableKeyFilter=y
```

<div id="syntax"></div>

## 语法

```ini
DisableKeyFilter=<y/n>
```

其中：

- `y` 绕过相应的按进程驱动程序注册表项策略检查。
- `n` 是使用方回退值，会保持这些检查，除非下文所述的 `NoSecurityFiltering` 组合条件将其禁用。

<div id="behavior-and-boundaries"></div>

## 行为与边界

注册表回调仍保持注册。对于普通的沙盒化打开/创建请求，该进程标志会跳过其正常的驱动程序路径策略强制执行。其他注册表处理、进程初始化以及沙盒配置单元设置仍是独立的；此设置不会禁用配置单元，也不会移除所有注册表检查。

SbieDll 的注册表初始化与钩子仍可保持活动，包括逻辑路径到沙盒路径的映射、沙盒注册表层级创建、受支持的合并视图以及资源规则匹配。关于这一独立层，参见 [注册表虚拟化](RegistryVirtualization.md)。

开放与读取模式可以选择直连的原生宿主路径。读取模式的写入限制依赖于驱动程序的强制执行。封闭模式最初仍可能由 SbieDll 匹配，只写 / 仅沙盒内也仍可影响所涵盖的虚拟化路径。然而，由于存在兼容性回退，在驱动程序过滤器禁用时，最初的封闭拒绝并不承诺最终一定拒绝。保留下来的 DLL 虚拟化与规则匹配并不构成等效的独立安全强制执行。

该设置本身不会授予注册表权限、提升进程权限或移除令牌限制。原生操作仍然受到适用的 Windows 安全检查约束，仍可能失败；成功写入宿主注册表或创建/打开项并无保证。

<div id="security-implications"></div>

## 安全影响

> [!WARNING]
> 禁用这一独立的驱动程序强制执行层会显著削弱保护。仅应用于有特定兼容性需求的受信任应用程序，不要用于不受信任的软件。继续保留的 DLL 虚拟化不能替代被禁用的强制执行。

<div id="configuration-scope"></div>

## 配置范围

驱动程序读取沙盒的有效布尔值：已启用的模板与 `[GlobalSettings]` 回退值都可以参与。若未配置任何有效值，使用方回退值为 `n`。该使用方不支持程序/映像、ProcessGroup 或否定选择器。

<div id="applying-changes"></div>

## 应用更改

生效的过滤器状态在进程创建期间为每个沙盒化进程存储。重新加载配置不会为既有进程重写该状态。

更改生效值后，请启动新的受影响进程；若要一致地测试该更改，请重启受影响的沙盒化进程树。对于此设置，通常不需要重启 SandMan、服务、驱动程序或 Windows。

<div id="related-settings"></div>

## 相关设置

<div id="master-override"></div>

### 主覆盖

当 [无安全过滤](NoSecurityFiltering.md) 对处于 [应用隔间](NoSecurityIsolation.md) 模式的进程生效时，即使 `DisableKeyFilter=n`，驱动程序也会启用相同的注册表项过滤器禁用状态。这会改变运行时状态；它并不会向配置中添加 `DisableKeyFilter=y`。仅设置 `NoSecurityIsolation=y` 本身并不会禁用此过滤器。

<div id="alternative-granular-controls"></div>

### 替代的精细控制

- **[禁用文件过滤器](DisableFileFilter.md)**：放宽按进程的驱动程序文件过滤。
- **[禁用对象过滤器](DisableObjectFilter.md)**：放宽独立的进程/线程对象过滤策略。
- **[无安全过滤](NoSecurityFiltering.md)**：为应用隔间进程启用文件、注册表项与对象过滤禁用状态。
