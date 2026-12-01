# 使用 Electron 检测

_UseElectronDetection_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置，自 Sandboxie Plus 1.17.4 起提供。它会启用一项早期启发式判断，把符合条件的 Chromium 风格应用归类为 Chrome，从而套用 Sandboxie 的兼容处理。

```ini
[DefaultBox]
UseElectronDetection=y
```

该设置默认启用。设为 _n_ 可关闭这项早期的文件布局启发式判断：

```ini
[DefaultBox]
UseElectronDetection=n
```

## 检测行为

这项启发式判断在进程初始化早期执行。它不解析 Electron 元数据，也不直接检测 WebView2，而是检查应用可执行文件附近是不是 Chromium 风格的文件布局。

当前实现会检查可执行文件所在目录及其 `app`、`resources` 子目录，查找特征性的打包文件，包括：

- `chrome_100_percent.pak`
- `chrome_200_percent.pak`
- `resources.pak`
- `chrome_elf.dll`

目前命中其中任意一个就足以判为匹配。这些文件名解释了该启发式判断的行为，但不应被当作固定不变的应用识别规范。

显式的 [SpecialImage](SpecialImage.md) 配置和内置映像分类会先于这项启发式判断评估。只有在进程尚未获得其它分类时才会使用自动检测；它不会覆盖显式分类。

进程匹配后，Sandboxie 会对该进程套用现有的 Chrome 导向进程分类。这个分类会影响 Chromium 相关的兼容处理，例如钩子选择、命令行处理、桌面或 Window Station 兼容性、令牌处理，以及[使用 Chrome 安全首选项变通方案](UseChromeSecurePreferencesHack.md)。它不会关闭沙盒隔离，也不会授予宽泛的宿主访问权。

## 检测的局限

这是基于文件布局的启发式判断，不是精确的 Electron 识别。它既可能漏掉 Electron 应用，也可能匹配到其它基于 Chromium 的安装包。

误判是可能的，因为这些特征文件并非 Electron 独有。用 CEF、NW.js、WebView2 或其它 Chromium 组件构建的应用也可能采用类似布局，但没有任何特定产品保证一定匹配。

以下情况可能漏判：

- 应用采用了不同的打包方式。
- 预期的文件被改了名。
- 文件存放在被检查目录之外。
- 相关 Chromium 组件直到运行时较晚阶段才出现。

关闭 _UseElectronDetection_ 只会关掉这项早期的文件布局检查。如果之后加载了 Chromium 相关模块，Sandboxie 另一套独立的 `DynamicImageDetection` 机制仍可能对进程进行分类。

分类是逐个进程分别做的。子进程会跑自己的分类逻辑，而不是直接继承父进程在内存里的分类结果。

## 应用更改

该设置在进程初始化早期读取。改动它不会重新分类已在运行的应用。改动后要重启受影响的应用及其相关子进程。SandMan 本身无需重启。

## Sandboxie Plus 界面

该设置位于：

**沙盒选项 > 各种选项 > 兼容性**

复选框标签为 **Use heuristics to identify Electron/Chromium based processes**，默认勾选，没有专门的工具提示。取消勾选会写入一个关闭的覆盖值；正常的勾选状态依赖默认的启用行为。

## 诊断

Sandboxie 还有一项独立的、基于命令行的诊断：当某个进程看起来基于 Chromium 却没有 Chrome 分类时，它可能报出 `SBIE2189`。这项诊断与 _UseElectronDetection_ 用的不是同一套算法，该设置也不会直接发出这条消息。

经用户确认后，疑难解答程序可能为受影响的可执行文件添加一条带映像限定的 `SpecialImage=chrome,<program>`。

## 版本历史

_UseElectronDetection_ 在 Sandboxie Plus 1.17.4 中引入并默认启用。在配置元数据中，它取代了较早的 _UseElectronWorkaround_ 设置，后者在同一版本中被移除。旧设置采用的是另一种兼容机制，并不是 _UseElectronDetection_ 的别名。

## 相关配置

- [Sandboxie Ini](SandboxieIni.md)
- [特殊映像分类](SpecialImage.md)
- [自定义 Chromium 启动参数](CustomChromiumFlags.md)
- `DynamicImageDetection`
