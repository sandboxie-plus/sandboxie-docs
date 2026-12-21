# 注入 Dll ARM64

<div id="injectdllarm64"></div>

在符合条件的沙盒化原生 ARM64 进程启动时加载额外的 DLL。实际选用哪份列表取决于所加载的 SbieDll 构建版本，而非仅取决于操作系统架构。[^1]

<div id="syntax"></div>

## 语法

```ini
InjectDllARM64=<DLL 路径>
```

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
InjectDllARM64=C:\Tools\SampleArm64.dll
```

请使用与目标进程兼容的可信原生 ARM64 DLL。重复添加条目可加载多个库；若无适用条目，则不会额外加载 DLL。沙盒自身、已启用的模板或全局设置均可提供条目。

加载器读取路径时不进行变量展开，并会跳过包含 `..` 或缺少 `.dll` 扩展名的值。以反斜杠开头表示相对于 Sandboxie 安装目录的路径；位于其他位置的库请填写完整路径。[^2]

加载时机、回调及路径限制详见[注入 Dll](InjectDll.md)。模拟运行的 x86 进程使用 `InjectDll`，面向 x64 应用的 ARM64EC 专用构建使用[注入 Dll64](InjectDll64.md)；这些列表互不作为彼此的回退。[宿主注入](HostInjection.md)属于另一种独立机制。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr_init.c#L34-L60)
[^2]: [DLL 路径处理](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr_init.c#L208-L245)
