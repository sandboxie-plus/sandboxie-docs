# 伪装服务父进程

<div id="fakeserviceparent"></div>

`FakeServiceParent` 是一项按沙盒或按进程生效的 Sandboxie 设置（自 Sandboxie Plus 1.19.2 / Classic 5.74.2 起提供），用于将沙盒内服务进程的父进程报告为宿主的 `services.exe`。

<div id="syntax"></div>

## 语法

```ini
FakeServiceParent=[<进程名>,]y|n
```

省略 `<进程名>` 时，该设置应用于沙盒内所有符合条件的沙盒化服务进程：

```ini
[DefaultBox]
FakeServiceParent=y
```

可选的进程名用于限定该规则生效的可执行文件。将值设为 `n` 可改为报告真实的启动器父进程：

```ini
[DefaultBox]
FakeServiceParent=service.exe,n
```

对于通过沙盒化 Windows 服务路径启动的进程，默认值为 `y`。

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
FakeServiceParent=y
FakeServiceParent=myservice.exe,n
```

第一条规则为沙盒内服务默认启用该兼容性行为；第二条规则仅为 `myservice.exe` 禁用它，使其报告实际的启动器父进程。

更改设置后请重启受影响的沙盒化服务，无需重启 SandMan 或驱动程序。

<div id="effect"></div>

## 效果

部分服务运行时会检查自身父进程是否为 `services.exe`，以此判断是否由服务控制管理器（SCM）启动。若不启用此兼容报告，沙盒化服务看到的可能是其他启动器进程，从而无法正常进入服务模式。

启用后，当可执行文件被识别为沙盒化服务进程时，Sandboxie 会在受支持的进程及进程列表查询中，将宿主 `services.exe` 的 PID 作为其继承父进程 PID 返回。

该行为仅提供进程身份兼容性报告，不会：

- 将宿主服务移入沙盒；
- 启动或接管现有的宿主服务；
- 改变沙盒化进程的令牌或隔离状态；
- 保证所有执行此类检查的服务运行时都能成功启动；
- 在相关沙盒化服务路径之外将宿主进程报告为 `services.exe`。

当应用程序或诊断工具需要看到真实启动器父进程时，请设置 `FakeServiceParent=n`。如果只有特定服务可执行文件需要该兼容报告，可使用按进程的条目精确控制。

<div id="related-configuration"></div>

## 相关配置

- [沙盒化服务](SandboxedServices.md)
- [Sandboxie Ini](SandboxieIni.md)
- [以系统身份运行服务](SandboxedServices.md#runserviceassystem)
