# 崩溃与调试器诊断

Sandboxie 的崩溃转储和调试器等待选项与[跟踪日志监控](SandboxieTrace.md)是分开的。小型转储设置会在符合条件且无人处理的崩溃之后生成文件；调试器等待设置则在 Sandboxie DLL 初始化早期暂停匹配的进程，好让调试器挂接上去。

## 小型转储崩溃诊断

### EnableMiniDump

`EnableMiniDump` 按映像生效，默认关闭：

```ini
EnableMiniDump=y
EnableMiniDump=program.exe,y
```

对匹配的沙盒化进程，Sandboxie 会安装一个进程内的未处理异常转储处理器，它使用 Windows DbgHelp 的 `MiniDumpWriteDump` 支持。只有走到这条顶层未处理异常路径的崩溃才会产生转储。这项设置并不保证每一次崩溃或每一种终止方式都能得到转储，也不会自动覆盖未沙盒化的 SandMan、SbieSvc、SbieDrv 或每一个 Sandboxie 组件。

转储文件写在沙盒内，形式为：

```text
<sandbox root>\<image-name>.<unique counter>.dmp
```

后缀是运行时生成的唯一值。崩溃的沙盒化进程用自己当前的权限写出该文件。

改动 `EnableMiniDump` 后要重启匹配的进程。`EnableMiniDump` 和 `MiniDumpFlags` 在 Sandboxie Plus 1.0.5 和 Sandboxie Classic 5.55.5 中引入。

### MiniDumpFlags

`MiniDumpFlags` 控制请求的转储类型：

```ini
MiniDumpFlags=Extended
MiniDumpFlags=0xAABBCCDD
```

如果设置缺失，或包含无法识别的普通文本，Sandboxie 使用内置的默认标志。`Extended` 请求详细得多的转储。高级用户也可以直接给出十六进制的 Windows `MINIDUMP_TYPE` 位掩码。

扩展式或全内存式转储可能很大，并可能包含敏感内存内容，例如应用数据、文档内容、凭据或进程中的其它机密信息。分享前请先检查转储内容；除非确有排查需要，不要把 `Extended` 当作日常默认值。

## 等待调试器

### WaitForDebugger

用 `WaitForDebugger` 按精确的映像名称选择可执行文件：

```ini
WaitForDebugger=program.exe
```

可以写多条。匹配不区分大小写，不支持通配符。匹配的进程会在 Sandboxie DLL 初始化极早期暂停，直到调试器挂接。

这里没有超时。如果没有调试器挂接，进程可能一直停在那里。

### WaitForDebuggerAll

```ini
WaitForDebuggerAll=y
```

这会让每个受影响的沙盒化进程都等待调试器。它默认关闭，只应在特意做开发或排查时打开：误开会导致沙盒化应用无法正常启动。

### WaitForDebuggerCmdLine

```ini
WaitForDebuggerCmdLine=some argument
```

可以写多条。每条都作为不区分大小写的子串去匹配进程命令行。尽管历史上的元数据把它描述为模式，它并没有实现通配符或正则表达式语法。

`WaitForDebugger`、`WaitForDebuggerAll` 和 `WaitForDebuggerCmdLine` 是彼此并列的选择器，任一匹配都能触发等待。

### WaitForDebuggerSilent

调试器挂接之后的行为取决于 `WaitForDebuggerSilent`：

* 启用静默模式时，进程直接继续运行，Sandboxie 不主动触发断点。
* 未启用静默模式时，Sandboxie 触发一个调试断点，让已挂接的调试器停在那里。

如果 `WaitForDebuggerSilent` 缺失，当前运行时采用静默继续。要在挂接后请求断点，请配置：

```ini
WaitForDebuggerSilent=n
```

SandMan 没有 **继续** 之类的操作。挂接调试器就会解除最初的等待；使用断点模式时，从调试器中继续执行即可。

## SandMan 配置

SandMan 的 **沙盒选项 > 高级选项 > 调试 > 调试选项** 通用设置编辑器至少会列出 `EnableMiniDump` 和 `WaitForDebugger`。它没有为 `MiniDumpFlags`、`WaitForDebuggerAll`、`WaitForDebuggerCmdLine` 或 `WaitForDebuggerSilent` 提供专门的复选框。

没有发现 Sandboxie Control Classic 为这些选项提供等效的专用设置面板。兼容的手动 INI 设置由共享运行时读取。

## 应用更改

这些选项在进程初始化期间评估。改动后要重启匹配的沙盒化进程；重建受影响的沙盒进程树是最可靠的做法。通常不需要重启 SandMan、服务或驱动程序。

## 相关页面

* [如何使用 WinDbg](HowToUseWinDbg.md)
* [Sandboxie 跟踪](SandboxieTrace.md)
* [Sandboxie Ini](SandboxieIni.md)
