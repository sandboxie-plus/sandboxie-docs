Sandboxie Plus 用户界面提供了许多全新的功能，以提升安全性、兼容性以及整体沙盒体验。

然而，其中部分功能（*）仅对拥有 [支持证书](../PlusContent/supporter-certificate.md) 的用户开放。您可以通过 [为 Sandboxie 项目做贡献](https://github.com/sandboxie-plus/Sandboxie/blob/master/CONTRIBUTING.md) 或在我们的 [在线商城](https://xanasoft.com/shop/) 购买支持证书。
<!-- https://github.com/sandboxie-plus/Sandboxie/blob/master/CONTRIBUTING.md 贡献者证书文档没有翻译，故没有修改md文件指向。等待后续翻译后，重新指定 -->


另外，还有部分功能（**）向 [Sandboxie Plus 内测计划](../PlusContent/Sandboxie-Insider.md) 的参与者开放。


#### [AI Agent 连接（MCP）](ai-agent-connection.md)

把本机的 AI 客户端接到 SandMan 上，排查问题时就能查看沙盒设置、正在运行的程序和诊断消息。

#### [规则特异性](../PlusContent/RuleSpecificity.md) *
 - 启用此选项后，规则会根据其特异性优先排序（详细内容请参考更新日志/文档）。这样可以允许子路径具有可读写权限，而父路径依然受到保护


#### [安全增强沙盒](../PlusContent/security-mode.md) *
 - 将系统调用权限提升限制为已批准的安全或经过筛选的系统调用
 - 将设备端点访问权限限制为已知安全或经过筛选的端点


#### [隐私增强沙盒](../PlusContent/privacy-mode.md) *
- 启用此功能后，通过应用预设规则集，可以保护所有可能包含个人数据的位置。在启用个人数据保护的沙盒中运行的应用程序将只能看到一台没有任何用户数据的空白电脑


#### [隔离模式](../PlusContent/compartment-mode.md) *
- 此模式旨在以牺牲安全性为代价优化兼容性，在该模式下，Sandboxie 的基于令牌的隔离方案不会被使用。隔离仅限于文件系统迷你过滤器，以及注册表和对象回调机制。该方式有可能显著提升与各种应用程序的兼容性


#### 虚拟磁盘集成 **
- [RamDisk 支持](../PlusContent/RamDiskSupport.md) 自最新 Insider 版本起可用，允许你通过 ImDisk 驱动在系统内存中创建虚拟磁盘，这样可以加快文件访问速度，并增加机密性，因为所有沙盒内容将在磁盘卸载时（无论是手动还是重启时自动）被清除
- [加密沙盒镜像支持](../PlusContent/BoxEncryption.md) 目前仍在开发中，可让你为机密数据创建加密的沙盒环境，进一步提升保护。这项功能会将沙盒文件根目录从 AES-XTS 加密的盒镜像挂载，此外也支持其他加密算法。即将推出的功能还包括安全的盒口令处理，以及驱动扩展功能，防止未在加密沙盒内运行的应用程序访问沙盒文件


#### 增强的网络过滤与重定向 **
 - [代理支持](../PlusContent/ProxySupport.md) 让匹配的应用程序把受支持的 Winsock TCP 连接经由 SOCKS5 代理转发。
 - [DNS 过滤器](../PlusContent/DNSFilter.md) 功能允许你针对选定域名，阻止或重定向由沙盒程序发起的 DNS 查询


#### [WFP（Windows 过滤平台）支持](../PlusContent/WFPSupport.md)
 - 通过此功能，Sandboxie 可以像一个应用防火墙一样，在每个沙盒级别应用规则，从而允许相同的应用程序在某个沙盒中访问互联网，同时在另一个沙盒中阻止其访问


#### 集成 Windows 11 右键菜单


#### 进程/线程句柄过滤（obCallbacks）
- 利用此机制能够大幅提升进程的隔离性，并提供更高级别的安全防护


#### Win32 系统调用钩子
- 启用此特性后，Win32 系统调用能够与 NT 系统调用同样进行处理，有助于图形和硬件加速


#### 新 UI 及暗黑模式等更多功能
- Sandboxie-Plus 带来了全新的基于 Qt 的界面 sandman.exe
- 每个沙盒可自定义运行菜单
- 全局热键可终止所有沙盒
- INI 分区编辑器便于高级选项配置
- 沙盒事件触发器/脚本
- 能够全局阻止选定应用运行，无论沙盒预设如何


#### [沙盒快照（适用于 Sandboxie Plus）](../PlusContent/BoxSnapshots.md)
- Sandboxie-Plus 可以创建沙盒快照，使用户能够轻松将沙盒恢复到指定的先前状态
- 启用自动删除后，SandMan 既可还原到活动快照状态，也可还原到选定的默认快照。


#### [跟踪日志（适用于 Sandboxie Plus）](../PlusContent/TraceLog.md)


#### 虚拟管理员权限
 - 允许沙盒中的所有进程认为自己拥有管理员权限并据此运行，但不会带来实际授予管理员权限的潜在风险


#### 沙盒空间占用监视
 - 在独立列中监控并列出沙盒的空间占用情况


#### 开始菜单集成
 - 将来自沙盒的开始菜单条目集成到主机的开始菜单中


#### 沙盒 SID 隔离
 - 不再使用匿名登录 SID，而是为每个沙盒（如 Sandboxie/DefaultBox）分配自定义 SID，这样，来自不同沙盒的进程将无法访问彼此的资源。详见[沙盒安全标识符（SID）](../Content/SandboxieLogon.md)


#### [分离沙盒进程](../Content/BreakoutProcess.md)
- 允许指定哪些应用程序在沙盒内启动时可以以非沙盒模式运行。将此功能与强制进程结合使用，可以实现一个简单的优先级系统
- [分离文档](../Content/BreakoutDocument.md) 是对已有的分离机制的扩展，允许在沙盒内将已保存到开放文件路径的特定文件类型，通过与其相关联的应用程序，以非沙盒实例打开。  **


#### [USB 沙盒化](../PlusContent/USBSandboxing.md) *
- 为符合条件的 USB 卷自动维护强制文件夹规则，使从这些位置启动的程序可被强制进入指定的沙盒。


#### EFS 支持 **
 - 支持受 EFS（加密文件系统）保护的文件


#### Windows 11 的 ARM64 支持 *
 - 原生支持 ARM64
 - 支持 x86 仿真
 - 支持 x64 仿真（ARM64EC）

## 管理与工作流指南

- [沙盒展示与操作](../Content/BoxPresentation.md)
- [沙盒分组](../Content/BoxGrouping.md)
- [SandMan 触发器](../Content/SandManTriggers.md)
- [文件恢复架构](../Content/RecoveryArchitecture.md)
- [沙盒删除与移除生命周期](../Content/SandboxRemoval.md)
- [沙盒预设对比](box-preset-comparison.md)
- [黑色沙盒](black-box.md)