# 禁用缓解措施清除

<div id="disablemitigationclearing"></div>

`DisableMitigationClearing` 是一项全局 Sandboxie 设置（自 Sandboxie Plus 1.19.2 / Classic 5.74.2 起提供），用于阻止驱动程序在启动沙盒化进程时清除选定的进程缓解措施字段。

<div id="syntax"></div>

## 语法

```ini
[GlobalSettings]
DisableMitigationClearing=y|n
```

默认值为 `n`，即保持 Sandboxie 常规的缓解措施清除行为。将其设为 `y` 可在进程创建时保留动态代码、控制流防护（CFG）和签名级别等缓解措施设置不变。

<div id="usage"></div>

## 用法

```ini
[GlobalSettings]
DisableMitigationClearing=y
```

驱动程序会在创建沙盒化进程时读取该设置。更改后请重启受影响的进程。

这是一项面向管理员的回退选项，适用于不适合或不应执行现有基于偏移量的缓解措施清除逻辑的系统（例如动态驱动偏移数据过时或被刻意禁用时）。该设置不会禁用主令牌替换或其他任何 Sandboxie 隔离机制。

> [!WARNING]
> 保留进程缓解措施不变可能会改变应用程序行为，并暴露安全策略差异。请仅出于兼容性或诊断目的使用此设置，并对受影响的软件进行测试。

<div id="effect"></div>

## 效果

当 `DisableMitigationClearing=n` 时：

- 驱动程序可能会清除沙盒化进程的动态代码限制、CFG 状态和签名级别检查；
- Sandboxie 现有的主令牌替换与沙盒隔离继续生效。

当 `DisableMitigationClearing=y` 时：

- 驱动程序不会使用缓解字段偏移量来清除动态代码、CFG 或签名级别状态；
- 不会调用 `ProcessMitigationPolicy` 来关闭动态代码策略；
- 仍会替换主令牌，并执行沙盒运行所需的其余进程初始化步骤。

该设置仅影响缓解措施清除这一回退路径，不会启用系统原本不存在的 Windows 保护，也不保证在不同 Windows 版本或架构间产生完全一致的缓解行为。

<div id="related-configuration"></div>

## 相关配置

- [Sandboxie Ini](SandboxieIni.md)
- [令牌与系统调用内部实现](TokenMagic.md)
- [隔离机制](IsolationMechanism.md)
