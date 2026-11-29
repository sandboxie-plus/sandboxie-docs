# 自定义进程命令行

_CustomProcessCommandLine_ 会改写匹配的沙盒化进程的参数。

规则沿用 Sandboxie 常规的进程选择与 ProcessGroup 前缀写法。Sandboxie 自身的应用，以及从 Sandboxie 安装目录启动的程序，不在其作用范围内。

## 用法

```ini
[DefaultBox]

CustomProcessCommandLine=app.exe,Add=--verbose
```

## 语法

```ini
CustomProcessCommandLine=<selector>,<action>[;<condition-or-option>...]
```

## 选择器

- `app.exe` 或 `app*.exe`：用常见的 Sandboxie 进程模式匹配某个映像。
- `<Group>`：匹配某个已配置的 ProcessGroup，包括嵌套的组。
- `*`：匹配所有进程。
- `!app.exe`：对选择器取反。
- `<Special:Chrome>`、`<Special:Firefox>`、`<Special:Thunderbird>`、
  `<Special:Browser>`、`<Special:Mail>` 或 `<Special:Plugin>`：匹配
  相应的 SpecialImage 分类。

## 动作

- `Clear=Arguments`：清空所有参数，但保留可执行文件标记。
- `Set=<arguments>`：替换整个参数列表。
- `Remove=<pattern>`：移除匹配的参数。
- `RemoveSequence=<sequence>`：移除连续的一段匹配参数。
- `Replace=<pattern>;With=<arguments>`：就地替换匹配的参数。
- `ReplaceSequence=<sequence>;With=<arguments>`：就地替换连续的一段匹配参数。
- `Add=<arguments>`：默认在末尾追加参数。

每条启用的规则必须恰好包含一个动作。可执行文件标记使用程序名引号规则：引号用于把空格归组，反斜杠按字面处理。其后的参数沿用常规的命令行反斜杠／引号转义。

对 `Add`，可用 `At=Start|End`、`Before=<pattern>` 或 `After=<pattern>` 控制插入位置。`Duplicate=Skip` 是默认值；`Duplicate=Allow` 允许重复。`Remove`、`Replace`、`RemoveSequence` 和 `ReplaceSequence` 接受 `Occurrences=First|Last|All`（默认 `All`）。`Last` 只选当前参数列表中最右边的那处匹配，且是在动作修改列表之前判断。对 `RemoveSequence`，定位最后一处匹配时也会计入相互重叠的匹配。使用 `Match=Pattern` 时，序列中的每个元素各自独立匹配。值按普通命令行片段书写；含空格的单个元素要加引号。

例如，对 `app.exe a a a b` 执行 `RemoveSequence=a a;Occurrences=Last` 后，结果是 `app.exe a b`，即移除了第二和第三个 `a` 参数。

## 变量展开

Add、Set 和 With 的载荷会先展开进程环境变量，再展开尚未解析的 Sandboxie 变量，例如 %USER%、%SANDBOX% 和 %SBIEHOME%。`Expand=y|n` 对每条规则同时控制这两个步骤，默认为 `y`。用 `Expand=n` 可以保持输出载荷为字面值。该选项只在 Add、Set、Replace 和 ReplaceSequence 规则上有效；对替换类规则，它控制的是 With，不是模式。取值无效、重复出现，或在其它动作上显式使用，都会使该规则失效。展开后的路径可能含空格，请自行加引号；展开本身不会补引号，也不提供捕获或模板替换。

如果已有规则在这些载荷中包含字面的百分号定界文本，升级后可能需要加上 `Expand=n`，因为展开默认已启用。例如，可以在规则里就把路径引起来，使其展开后仍是单个参数：

```ini
CustomProcessCommandLine=app.exe,Add=--profile "%USERPROFILE%\My Profile"
```

展开发生在规则解析之后，因此变量值里的逗号和分号仍属于载荷文本，不会被当作规则字段。选择器、匹配模式、条件、ID 以及 Before/After 锚点都不做展开。载荷只准备一次，由 API 转换和 PEB 重放共用。

驱动程序变量查询失败时保留原标记，未知变量也一样。每个载荷中第一次失败的状态会在资源访问监视器中以“字面值回退”的结果报告，其中不含参数或展开后的值。驱动程序会把某些底层原因归并到与未知变量相同的状态，因此这里无法把这些失败区分得更细。

可识别的查询缓冲区错误（`STATUS_BUFFER_TOO_SMALL` 或 `STATUS_BUFFER_OVERFLOW`）以及本地容量／大小计算失败，会在向 API 或 PEB 发布之前丢弃整个计划，而不只是丢弃受影响的那条规则。已有的致命性准备错误同样会丢弃计划。该载荷的诊断中，较晚出现的致命错误会覆盖较早的回退状态。`Expand=n` 会绕过展开查询和展开失败诊断；没有尝试过展开的载荷不会记录日志。

兼容设置 CustomChromiumFlags 保持其原有的字面载荷行为。

## 其它规则字段

- `If=<pattern>`：仅在条件匹配时应用。重复出现的字段之间是 AND 关系。
- `Skip=<pattern>`：条件匹配时跳过。重复出现的字段之间是 OR 关系。
- `IfArg=<pattern>` / `SkipArg=<pattern>`：匹配参数，但不把保留的条件名当作条件解释。它们仍使用该规则的 Match 与 CaseSensitive 设置；例如在默认的精确模式下，`IfArg=Empty` 匹配的是字面名为 Empty 的参数。
- `IfSequence=<sequence>` / `SkipSequence=<sequence>`：把连续的已解码参数作为一个整体匹配，片段引号与匹配规则和 RemoveSequence 相同。例如 `IfSequence=--profile "Work profile"` 会同时检验该选项和它的值。

### 参数状态条件

这些条件检视由 `ConditionSource` 选定的参数列表，但 `InputArgCount` 例外，它始终基于原始输入。

| 条件 | 含义 |
| --- | --- |
| `Empty` | 可执行文件名之后没有任何参数。 |
| `NotEmpty` | 可执行文件名之后至少有一个参数。 |
| `ArgCount>=2` | 所选参数的个数满足比较；本例要求至少两个。默认统计的是前面规则产生的参数。 |
| `InputArgCount>=2` | 任何规则运行之前的原始参数个数满足比较；本例要求至少两个。 |

### 进程状态条件

| 条件 | 含义 | 进程标志 |
| --- | --- | --- |
| `Forced` | Sandboxie 记录该进程是被强制规则（例如 `ForceProcess`、`ForceFolder` 或 `ForceChildren`）强制进沙盒的。 | `SBIE_FLAG_FORCED_PROCESS` |
| `ForcedChild` | 该进程带有 `ForceChildren` 来源标记，包括从父进程继承该标志的后代进程。 | `SBIE_FLAG_FORCED_CHILD_PROCESS` |
| `ParentWasStartExe` | 记录的父进程是 Sandboxie 的 `Start.exe`。 | `SBIE_FLAG_PARENT_WAS_START_EXE` |
| `DropRights` | 该进程启用了放弃权限模式。这与表示权限确实已被放弃的另一个独立标志不同。 | `SBIE_FLAG_DROP_RIGHTS` |
| `FakeAdmin` | 已标记为伪管理员模式；这并不检验实际是否具备管理员权限。 | `SBIE_FLAG_FAKE_ADMIN` |
| `OpenAllWinClass` | 已设置宽泛的“所有窗口类全开放”标志。仅有一个特定的窗口类例外并不满足该条件。 | `SBIE_FLAG_OPEN_ALL_WIN_CLASS` |
| `AppCompartment` | 已标记为应用隔间 / `NoSecurityIsolation` 模式。 | `SBIE_FLAG_APP_COMPARTMENT` |
| `ProcessInAppPkg` | Sandboxie 检测到该进程位于某个应用包中。这与 `AppCompartment` 模式是两回事。 | `SBIE_FLAG_PROCESS_IN_APP_PKG` |
| `PCA` | 已设置程序兼容性助手作业标志，而不是泛指某种兼容模式设置。该进程可能在该作业之外被重启。 | `SBIE_FLAG_PROCESS_IN_PCA_JOB` |

这些条件检验的是 DLL 初始化时查询到的进程标志；它们不会改变沙盒设置或进程权限。所有具名条件都能配合 `If=` 和 `Skip=` 使用，名称不区分大小写。它们是保留名称，在参数匹配之前评估。

例如，`CustomProcessCommandLine=app.exe,Add=--restricted;If=DropRights` 只在设置了 `SBIE_FLAG_DROP_RIGHTS` 时才追加参数。`CustomProcessCommandLine=app.exe,Add=--safe-mode;Skip=AppCompartment` 在设置了 `SBIE_FLAG_APP_COMPARTMENT` 时跳过该规则。

### 组合条件

所有肯定式写法（`If`、`IfArg`、`IfSequence`）共用八个条件的上限，彼此为 AND 关系。所有跳过式写法共用另一个八个条件的上限，彼此为 OR 关系。条件准备必须成功：分配失败或模式准备失败会丢弃整个私有计划，而不是当作不匹配处理。

```ini
CustomProcessCommandLine=app.exe,Add=--restricted;If=Forced;If=DropRights;Skip=AppCompartment
```

这要求同时满足 `Forced` 和 `DropRights`，并在 `AppCompartment` 为真时跳过该规则。条件只是检视状态，并不会去启用这些模式。

`Id:<name>` 是另一种针对“已应用规则”的谓词，不是进程状态标志。参见[已应用 ID 条件](#applied-id-conditions)。

### 条件来源与匹配

`ConditionSource=Current` 是默认值。`ConditionSource=Input` 让基于参数的条件针对任何规则运行之前的不可变参数列表求值，包括参数／序列匹配、Empty、NotEmpty 和 ArgCount。InputArgCount 始终指原始个数；进程标志条件和已应用 ID 条件不受 ConditionSource 影响。动作则始终修改当前参数列表。例如，靠后的规则可以检验某个已被前面规则移除的输入参数。

计数不包含可执行文件标记。比较支持 `=`、`<`、`<=`、`>` 和 `>=`。

`Match=Exact` 是默认值。`Match=Pattern` 使用 Sandboxie 通用的模式引擎。`Match=Text` 在单个已解码参数内部做文本匹配。参数匹配默认区分大小写；需要不区分大小写时使用 `CaseSensitive=n`。

当动作或条件需要字面分号时，请写 `;;`。

## 标识与顺序

- `Id=<name>` 给规则一个不区分大小写的标识。
- 同一 ID 下，位置更靠近的沙盒规则会替换继承来的规则。
- 带 ID 的 `Disabled=y` 会抑制继承来的规则。
- `Order=0..9999` 显式指定规则位置。
- `Stop=y` 在该规则成功应用后停止后续规则。

默认顺序为 Clear/Set 100、Remove/RemoveSequence 200、Replace/ReplaceSequence 300、Add 400。顺序相同的规则保持其在有效配置中的先后次序。

<div id="applied-id-conditions"></div>

## 已应用 ID 条件

只有当此前某条有效的同 ID 规则成功报告其动作已应用之后，`If=Id:SomeID` 才为真。`Skip=Id:SomeID` 则在同一结果出现后抑制当前规则。引用的 ID 按精确、不区分大小写的方式比较，与 Match、CaseSensitive 和 ConditionSource 都无关。

- 缺失的、已禁用的、因条件被跳过以及尚未执行的 ID 都为假。
- 未匹配到内容的移除／替换，以及因重复被跳过的 Add，都不会激活闸门。
- “已应用”不等于文本发生了净变化：Clear/Set 以及匹配到相同值的 Replace 仍按其既有的成功动作报告规则处理。
- 规则先按 Order 执行，顺序相同者再按有效配置次序。引用关系从不会让规则重排、延后或重跑。引用靠后的规则恒为假；因此指向该靠后规则的 Skip 什么也不会抑制。
- 如果默认的动作顺序会把子规则排到前面，就给闸门设一个更小的 Order。默认顺序已经让 Remove 排在 Add 之前，但要让 Add 排在 Remove 之前就需要显式覆盖。在继承／模板规则之间，显式的 Order 能让依赖关系不含歧义。
- 子规则保留自己的 ID，或干脆没有 ID。重复写闸门 ID 会触发覆盖处理，而不是建立组成员关系。
- `Stop=y` 依然会停止所有后续规则，包括依赖它的子规则。
- `Id:` 前缀在通用的 If/Skip 条件中是保留的。要匹配一个字面名为 Id:SomeID 的参数，请使用 `IfArg=Id:SomeID` / `SkipArg=Id:SomeID`。

例如，第一条规则消耗掉一个输入标记并激活两个子规则；标记不存在时，只运行备用的 Add：

```ini
CustomProcessCommandLine=app.exe,Id=SafeProfile;Order=100;Remove=--safe-profile
CustomProcessCommandLine=app.exe,Order=200;Add=--disable-plugins;If=Id:SafeProfile
CustomProcessCommandLine=app.exe,Order=200;Add=--verbose;If=Id:SafeProfile
CustomProcessCommandLine=app.exe,Add=--normal-mode;Skip=Id:SafeProfile
```

这些结果只对当前这次转换有效。如果后续动作或发布失败，整个计划连同其内部闸门结果都会被丢弃；已应用状态不会带到另一个进程或另一次转换中。

## PEB 发布

`UpdatePEB=y|n|KeepOriginal` 控制每条规则对 PEB 命令行的贡献。默认为 `y`：

| 取值 | 该规则动作应用时的效果 |
| --- | --- |
| `y` | 把该动作计入 PEB 结果。 |
| `n` | 该动作不计入 PEB 结果，但保留在 API 结果中。 |
| `KeepOriginal` | 保留原始 PEB 命令行，覆盖其它所有规则的 PEB 模式。 |

`GetCommandLineW` 和 `GetCommandLineA` 仍会暴露完整的转换结果。条件、`ConditionSource=Current|Input`、已应用 ID 闸门、顺序和 `Stop` 都基于这份完整状态统一评估一次，其中包括标记为 `n` 的动作。被跳过、被禁用以及因重复被跳过的规则不影响 PEB 发布。

当某条已应用的规则使用 `n` 时，PEB 结果从原始参数出发，只按顺序重放已应用的 `y` 动作。每个动作针对这份独立的状态重新匹配；条件和 ID 闸门不会重新评估。例如，如果某个替换针对的是仅由某条 `n` 动作引入的参数，那么它在 PEB 结果中找不到该参数。

```ini
CustomProcessCommandLine=app.exe,Add=--api-only;UpdatePEB=n
CustomProcessCommandLine=app.exe,Add=--visible
```

API 结果包含两个追加的参数；PEB 结果只有 `--visible`。如果任一已应用规则设置了 `UpdatePEB=KeepOriginal`，PEB 则改为保留原始命令行。动作可能在不产生净文本变化的情况下“应用”，所以这样的规则依然能左右发布结果。只要两个结果中有任何一个准备失败，两个都不会发布。

`CustomChromiumFlags` 的动作保持其既有行为，并以默认的 `y` 模式参与 PEB 发布。

## 说明

- 所有有效的沙盒、模板和全局规则都会在执行前收集完毕。
- 除非选择 ConditionSource=Input，条件检视的是按顺序执行前面规则之后产生的命令行。
- 无效规则会被忽略，不会导致命令行被部分修改。
- 只有整个计划成功，才会发布最终命令行。
- `CustomChromiumFlags` 使用同一套转换路径。

## 限制与诊断

- 在解析 ID 覆盖之前，最多保留 128 条有效的选择器匹配规则，包括生成的兼容规则。达到上限后，后出现的匹配规则会被忽略；与无关映像的规则不占用名额。
- 肯定式条件和跳过式条件各有八个条件的上限，通用写法、仅参数写法和序列写法共同占用。
- 一条解析后的命令行或参数片段最多支持 512 个词元，其中包括其可执行文件标记（或内部片段占位符）。
- 启用规则上显式写出的选项必须对该动作有效，即便写的都是默认值：`Occurrences` 只用于移除／替换类动作；`Duplicate` 只用于 Add。
- 在资源访问监视器已启用且进程监控开启时，只含原因的 `CustomProcessCommandLine:` 跟踪消息会报告无效或超长的规则、相关规则溢出、词元上限以及被丢弃的计划。这些消息不含规则文本或参数值，也不是持久化的弹窗日志。
- 无效或超长的单条规则会被忽略。准备、动作或发布失败会丢弃私有计划并保留原命令行。这也包括动作期间（而不只是条件期间）的参数模式准备失败。普通的未匹配和结果无变化都不算失败。
- 如果 Add 会插入到某个未闭合的引号参数内部，整个计划会被丢弃并保留原命令行。追加到末尾或追加到该参数之后的场景同样如此；不会自动补上闭合引号。

## 示例

```ini
CustomProcessCommandLine=<Special:Chrome>,Add=--disable-background-networking;Skip=--type=*;Match=Pattern
CustomProcessCommandLine=app.exe,Clear=Arguments;Skip=InputArgCount>8
CustomProcessCommandLine=ping.exe,RemoveSequence=-w *;Match=Pattern
CustomProcessCommandLine=app.exe,Set="--mode clean";If=Empty
CustomProcessCommandLine=app.exe,Add=--box=%SANDBOX%;Expand=y
CustomProcessCommandLine=app.exe,Add=--literal=%SANDBOX%;Expand=n
CustomProcessCommandLine=<Browsers>,Remove=--bad-flag
CustomProcessCommandLine=app.exe,Replace=--mode=old;With=--mode=new
CustomProcessCommandLine=app.exe,Remove=--verbose;Occurrences=Last
CustomProcessCommandLine=app.exe,ReplaceSequence=--profile old;With=--profile new;Occurrences=Last
CustomProcessCommandLine=app.exe,Add=--work;IfSequence=--profile "Work Profile"
CustomProcessCommandLine=app.exe,Add=--literal;IfArg=Empty
CustomProcessCommandLine=app.exe,Remove=--role=worker
CustomProcessCommandLine=app.exe,Add=--worker-mode;IfArg=--role=worker;ConditionSource=Input
CustomProcessCommandLine=app.exe,Replace=--mode=*;With=--mode=new;Match=Pattern;Occurrences=Last
CustomProcessCommandLine=firefox.exe,Add="-P SSH01";If=-no-remote;Skip=-contentproc
CustomProcessCommandLine=*,Id=CommonMode;Order=400;Add=--common-mode
CustomProcessCommandLine=app.exe,Id=CommonMode;Disabled=y
```
