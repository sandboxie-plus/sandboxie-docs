# 高级主题

使用以下指南深入了解 Sandboxie 的配置、隔离机制与诊断工具。

## 隔离与虚拟化

[沙盒层级](SandboxHierarchy.md) 讨论 Sandboxie 如何隔离程序。

在 Sandboxie 下运行的程序的[隐私问题](PrivacyConcerns.md)。

- [访问令牌隔离](AccessTokenIsolation.md)
- [允许跨边界句柄复制](AllowCrossBoundaryHandleDuplication.md)
- [允许未命名节复制](AllowUnnamedSectionDuplication.md)
- [文件虚拟化与标识](FileVirtualization.md)
- [注册表虚拟化](RegistryVirtualization.md)
- [沙盒根与卷布局](SandboxRootsVolumeLayout.md)

## 强制与跳出

- [程序强制控制](ProgramForcingControls.md)
- [跳出执行](BreakoutExecution.md)
- [进程组](ProcessGroup.md)

## 网络与服务

关于 Sandboxie [服务程序](ServicePrograms.md) 的信息。

- [程序限制](../PlusContent/ProcessRestrictions.md)
- [网络访问](NetworkAccess.md)
- [RPC 兼容性](RpcCompatibility.md)
- [系统端点](SystemEndpoints.md)
- [沙盒化服务](SandboxedServices.md)

## 诊断

配合 Sandboxie 经典版使用[资源访问监视器（适用于 Sandboxie 经典版）](ResourceAccessMonitor.md)的说明。

配合 Sandboxie Plus 使用[跟踪日志（适用于 Sandboxie Plus）](../PlusContent/TraceLog.md)的说明。

阅读[如何使用 WinDbg](HowToUseWinDbg.md)来诊断 Sandboxie 的问题。

- [崩溃与调试器诊断](CrashAndDebuggerDiagnostics.md)
- [通知设置](NotificationSettings.md)

## 配置架构

- [模板架构](TemplateArchitecture.md)，包括[模板](Template.md)与[拒绝模板](TemplateReject.md)
- [所有页面](AllPages.md)，包括各项配置设置

## 消息与内部机制

- [SBIE 消息](SBIEMessages.md)
- [技术细节](TechnicalAspects.md)

***
前往[帮助主题](HelpTopics.md)。
