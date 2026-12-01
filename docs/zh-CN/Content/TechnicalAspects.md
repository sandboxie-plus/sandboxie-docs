# 技术细节

Sandboxie 现已开源，因此不再有秘密。为帮助有兴趣的开发者深入了解 Sandboxie 的内部工作原理，本页提供对所用机制和所利用安全保证的各种深入讨论。

<div id="topics"></div>

### 主题

* [隔离机制](IsolationMechanism.md)
* [代码注入](CodeInjection.md)
* [SBIE DLL API](SBIEDLLAPI.md)

<div id="token-compatibility"></div>

### 令牌兼容性

* [高级令牌设置](AdvancedTokenSettings.md)
* [AppContainer 令牌兼容性](AppContainerTokens.md)

<div id="system-calls-and-hooks"></div>

### 系统调用与钩子

* [系统调用设置](SyscallSettings.md)
* [Win32k 钩子](Win32kHooks.md)

<div id="loader-and-architecture-compatibility"></div>

### 加载器与架构兼容性

* [钩子与加载器兼容性](HookAndLoaderCompatibility.md)
* [高级加载器与 SxS 兼容性](AdvancedLoaderCompatibility.md)
* [ARM64 与 CHPE 兼容性](Arm64ChpeCompatibility.md)
* [宿主注入](HostInjection.md)

<div id="runtime-objects-and-processes"></div>

### 运行时对象与进程

* [对象名称查找兼容性](ObjectLookupCompatibility.md)
* [沙盒桌面与 Window Station](SandboxDesktop.md)
* [作业对象](JobObjects.md)
* [进程速度设置](ProcessSpeedSettings.md)
