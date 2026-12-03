<div id="sandboxiedrv"></div>

# 令牌与系统调用内部实现 {#token-and-syscall-internals}

## 概述 {#overview}

常规安全隔离沙盒中的进程使用受限或重新构造的 Windows 主令牌运行。Sandboxie 还会修补部分原生系统调用桩代码，并将这些调用转交给 SbieDrv，让驱动能够检查并中介处理适用的操作。

有关当前令牌构造路径的用户配置，参见[访问令牌隔离](AccessTokenIsolation.md)。

这套令牌与系统调用架构只是 Sandboxie 隔离模型的一部分。文件、注册表、IPC、网络、GUI 等限制各自独立实现，详见[隔离机制](IsolationMechanism.md)。通过[无安全隔离](NoSecurityIsolation.md)设置启用的应用隔间（Application Compartment）模式，通常会跳过本文所述的主令牌替换机制。

## 涉及的组件 {#components-involved}

- **SbieDrv** 跟踪沙盒内进程、替换其主令牌、中介处理原生系统调用，并应用相关的内核侧策略和过滤。
- **SbieSvc** 协调进程启动早期的注入，并提供需要特权的辅助功能。
- **LowLevel / SbieLow** 执行注入后的早期初始化，并修补部分原生系统调用桩代码。
- **SbieDll** 提供用户态虚拟化、兼容性钩子及相关初始化功能。

## 进程启动 {#process-startup}

当前的主要启动流程如下：

```text
Windows 创建进程
    |
    v
进程回调识别沙盒内进程
    |
    v
协调早期 LowLevel / SbieDll 注入
    |
    v
首次相关的映像加载初始化
    |
    v
Sandboxie 初始化沙盒子系统
    |
    v
过滤或重新构造主令牌
    |
    v
分配受限或重新构造的令牌
    |
    v
保留先前的源令牌，供经驱动中介的操作使用
```

驱动的进程回调负责识别并记录沙盒内进程，SbieSvc 则协调低层注入。随后，首次相关的映像加载通知会触发沙盒子系统初始化和主令牌替换路径。

## 主令牌处理 {#primary-token-processing}

令牌处理分为几个独立阶段：

```text
原始主令牌
    |
    v
初步过滤
    |
    v
限制或重新构造
    |
    v
沙盒主令牌
```

初步过滤可以在后续的限制或重构阶段之前，移除或禁用令牌属性。因此，传入后续阶段的令牌，以及替换后保留的先前源令牌，都可能已经过初步过滤。高级配置可以改变所采用的处理阶段，但不能一概将保留的令牌描述为原始的未受限令牌。

当前的初步过滤阶段会使用 `SeFilterToken`。它与历史限制路径使用的内部例程 `SepFilterToken` 不同，也并非仅用于历史路径。

## 现代令牌重构 {#modern-token-reconstruction}

当前的常规配置通常使用 `Token_CreateToken`。当 `SepFilterToken` 不可用，或 `UseCreateToken`、`SandboxieAllGroup` 中任一设置选择该路径时，就会使用它。`SandboxieAllGroup` 当前的运行时默认值，使现代令牌重构成为常规配置下的常用途径。

现代路径根据源令牌信息构造新令牌，不会就地修改源令牌对象。它会处理令牌用户、组、特权、完整性、所有者、主组、默认 DACL、令牌来源、身份验证信息和令牌统计信息，并在适用时处理设备组与令牌安全属性。常规重构可以替换令牌用户、降低完整性、限制组、削减特权，以及添加 Sandboxie 专用的令牌组。

现代重构路径已直接通过动态解析的令牌创建服务生成新令牌，优先使用 `ZwCreateTokenEx`，必要时回退到 `ZwCreateToken`。这些是内核内部服务，并非面向用户的常规配置 API。

## 历史令牌过滤路径 {#legacy-token-filtering}

实现中仍保留旧的受限令牌路径。当已解析出 `SepFilterToken`、未选择现代路径，且高级配置未跳过限制阶段时，可以采用这条路径。

历史路径使用内部解析的 `SepFilterToken`、有文档说明的 `SeFilterToken`，以及 `RestrictedSidCount`、`RestrictedSids`、`UserAndGroups`、`UserAndGroupCount` 等内部 `TOKEN` 结构信息。它仍依赖 `SepFilterToken` 和内部 `TOKEN` 布局数据，但已不是当前配置下的常规路径。

## 保留的源令牌 {#retained-source-tokens}

成功替换主令牌后，Sandboxie 会在进程状态中保留对先前源令牌的引用。根据初步过滤的情况，这可能是原始主令牌，也可能是已经过初步过滤的源令牌。

对于经驱动中介的调用，Sandboxie 可能临时模拟已记录的线程模拟令牌，或保留的进程源令牌。操作完成后，通常会解除临时模拟。

Sandboxie 当前的模拟辅助函数会以 `SecurityIdentification` 级别调用 `PsImpersonateClient`。需要更高的实际模拟级别时，它会使用 DynData 提供的、与系统版本对应的 `ETHREAD` 信息来调整该级别。在受支持的 Windows 版本上，这仍是一项依赖具体实现的机制，并非仅为历史上的 Windows XP 所做的兼容处理。

## 原生系统调用的中介处理 {#native-syscall-mediation}

Sandboxie 会枚举相关的原生系统调用导出项和桩代码。注入的低层代码会修补部分桩代码，并将调用转交给 SbieDrv。驱动识别系统调用条目后，会使用对应的 Sandboxie 专用处理函数（如有），或按需调用底层内核服务。在常规的中介处理过程中，它可能采用前述源令牌或线程令牌进行临时模拟，并在处理后解除模拟。

驱动的系统调用元数据包括系统调用或服务索引、内核服务地址、参数数量，以及处理函数或批准状态。地址和参数数量信息仍取自服务表元数据。原生 NT 系统调用与 Win32k 系统调用使用彼此相关但各自独立的机制；Win32k 支持有其适用条件，并使用独立的分派结构。

服务表信息可以来自多种途径，包括 DynData、导出的 `KeServiceDescriptorTable`（若可用），以及涉及 `KeAddSystemServiceTable` 的架构或构建版本相关分析。因此，历史上将 Sandboxie 描述为始终只通过分析 `KeAddSystemServiceTable` 来定位某个未导出表的说法并不完整。

## 直接系统调用 {#direct-syscalls}

直接发起系统调用、绕过已修补的 NTDLL 桩代码，也会绕过这条特定的用户态到驱动的中介路径，但并不会恢复 Sandboxie 保留的源令牌上下文。调用通常仍在受限或重新构造的沙盒主令牌下执行，并受适用的 Windows 访问检查和 Sandboxie 独立执行的内核限制约束。

具体结果取决于系统调用、令牌权限、正在使用的 Sandboxie 子系统及配置。因此，直接系统调用既不会绕过所有 Sandboxie 限制，也不意味着调用一定失败。

在应用隔间模式中，通常会跳过主令牌替换，这套机制使用的保留进程令牌也不会通过常规路径建立，该模式还会禁用低层系统调用钩子。SbieDll 仍可提供其他虚拟化和兼容性功能。

## 主令牌替换 {#primary-token-replacement}

映像加载回调会触发相关的进程初始化，但它本身并不覆盖令牌指针。Sandboxie 先准备替换令牌；分配时，它会临时清除进程的 `PrimaryTokenFrozen` 标志，以 `ProcessAccessToken` 为参数调用 `ZwSetInformationProcess`，然后恢复该标志。

在适用系统上，访问 `PrimaryTokenFrozen` 需要使用 DynData 提供的、与系统版本及构建版本对应的 `EPROCESS` 信息。Sandboxie 不会直接替换主令牌指针。

## 与内核具体实现相关的依赖 {#implementation-specific-kernel-dependencies}

Sandboxie 同时使用有文档说明的 API、动态解析的例程，以及依赖具体构建版本的内核内部机制。

| 依赖 | 作用与当前适用范围 |
| --- | --- |
| `ZwCreateTokenEx` / `ZwCreateToken` | 动态解析的令牌创建服务，用于当前的现代重构路径。 |
| `SepFilterToken` 和内部 `TOKEN` 布局 | 用于历史令牌路径；现代路径避免了对这些历史布局信息的依赖。 |
| 服务描述符表信息 | 用于确定中介处理系统调用所需的原生服务、地址及参数元数据。 |
| `ETHREAD` 模拟信息 | 当前的模拟辅助函数在调整实际模拟级别时使用。 |
| `EPROCESS` 进程信息 | 包括 `PrimaryTokenFrozen`，以及进程初始化涉及的其他依赖构建版本的字段。 |

除这套令牌与系统调用路径外，Sandboxie 还包含其他依赖具体构建版本的内核兼容性代码，例如剪贴板和窗口站处理。

## 动态数据 {#dynamic-data}

DynData 提供与具体构建版本对应的内部内核结构和服务表信息。驱动可以使用内置数据，也可以为较新的构建版本使用已签名且被驱动接受的外部数据。

如果没有兼容的 DynData，驱动仍可保持加载状态，但受影响的沙盒可能被迫采用应用隔间行为，而不具备常规令牌隔离。因此，缺少 DynData 并不会一律触发失效关闭（fail-closed）或启动失败。

## 失败时的行为 {#failure-behavior}

无法获取所需的源令牌、构造必要的沙盒令牌或分配替换令牌，都可能导致进程初始化中止。无法解析 `SepFilterToken` 时会选择现代构造路径；`ZwCreateTokenEx` 不可用时，则可以回退到 `ZwCreateToken`。

原生或 Win32k 系统调用初始化失败，可能导致驱动无法初始化。无法建立所需的临时模拟，可能导致受影响的沙盒内进程被终止。如上所述，没有兼容的 DynData 则可能导致回退到应用隔间模式。不能将这些路径概括为同一种失败处理策略。

## 历史演变 {#historical-evolution}

最初的架构使用历史上的 `SepFilterToken` / `SeFilterToken` 路径及内部 `TOKEN` 偏移量。Sandboxie Plus 1.0.7 / Classic 5.55.7 时期的开发引入了基于 `CreateToken` 的实验性重构。到 2022 年 1 月 2 日，源码中已经存在使用 `ZwCreateTokenEx`、并以 `ZwCreateToken` 作为回退方案的 `SbieCreateToken`，但本页于 2022 年稍后创建的初版仍将这一变化描述为未来方向。

Sandboxie Plus 1.13.0 / Classic 5.68.0 引入了经过签名、可更新的 DynData 架构。1.14.1 / 5.69.1 集成了现代 `UseCreateToken` / `SandboxieAllGroup` 路径，1.17.0 / 5.72.0 则在运行时默认启用 `SandboxieAllGroup`。这一变化使现代令牌重构成为常规配置下的常用途径，同时仍为选择旧路径的配置和系统保留该路径。

## 相关页面 {#related-pages}

- [访问令牌隔离](AccessTokenIsolation.md)
- [隔离机制](IsolationMechanism.md)
- [无安全隔离](NoSecurityIsolation.md)
- [撤销管理员权限](DropAdminRights.md)
- [Sandboxie Ini](SandboxieIni.md)
