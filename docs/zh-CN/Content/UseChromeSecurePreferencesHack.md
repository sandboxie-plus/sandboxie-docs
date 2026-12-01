# 使用 Chrome 安全首选项变通方案

_UseChromeSecurePreferencesHack_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。它启用 Sandboxie 针对 Chrome 及部分相关应用所用 Secure Preferences 文件的兼容变通。

```ini
[DefaultBox]
UseChromeSecurePreferencesHack=y
```

该设置既可在全局关闭，也可针对特定可执行文件关闭：

```ini
UseChromeSecurePreferencesHack=n
UseChromeSecurePreferencesHack=browser.exe,n
```

## 范围与默认值

只有被 Sandboxie 内部归类为 Chrome 或 Chromium 应用的进程，才会默认启用这个变通方案。该分类可能来自 [`SpecialImage=chrome`](SpecialImage.md)、内置的应用映射，或兼容的 [Electron/Chromium 检测](UseElectronDetection.md)。它并不限于文件名正好是 `chrome.exe`。

对于符合条件的进程：

- 设置缺失时，变通方案启用；
- `UseChromeSecurePreferencesHack=n` 会关闭它；
- `UseChromeSecurePreferencesHack=y` 会显式启用它。

对无关的进程分类，这项设置不起作用。仅凭分类本身，也不保证应用确实使用 Chrome 的 Secure Preferences 格式，或能从这一变通中受益。

## 兼容行为

当前的变通方案对符合条件的进程结合了三项行为。

### Secure Preferences 迁移

当进程访问名为 `Secure Preferences` 的宿主文件时，Sandboxie 可以把该请求引入其写时复制的[文件迁移](FileMigrationSettings.md)路径。兼容性改动随后会施加在沙盒副本上，而不是有意覆盖宿主文件。

Sandboxie 常规的文件与路径规则依然适用。直接路径或常规路径规则可能改变或绕过这个变通方案所使用的迁移路径。

### 加密哈希成员

在创建沙盒副本时，Sandboxie 可以移除名称以 `_encrypted_hash` 结尾的 JSON 成员。这不是解密，也不会还原受保护的值。

在当前实现中，这条“转换副本”路径适用于大小小于 16 MiB 的非空匹配文件。更大的文件，或无法转换的文件，可能改用常规的迁移行为。不应把该变通视为对今后每一种 Chromium 首选项格式的保证。

### 域成员兼容查询

对符合条件的进程，该变通方案还会让相关的 `IsOS(OS_DOMAINMEMBER)` 兼容查询返回真。它影响的是应用看到的查询结果，不会改变计算机在 Windows 域中的成员身份。

Sandboxie 项目的用意，是配合迁移并调整过的沙盒副本来影响 Chrome 对 Secure Preferences 的校验行为。它不会关闭 Sandboxie 隔离。

## 限制

项目文档所说明的收益，仅限于浏览器设置与扩展的兼容性。这个变通方案并不提供对受保护宿主数据的访问，例如：

- 凭据；
- cookie；
- 已保存的密码；
- 应用绑定加密（Application-Bound Encryption）的密钥或机密。

被归类为 Chrome 或 Chromium 的应用，其文件格式与安全策略可能各不相同。为 Chrome 确认的行为不应假定也同样适用于 Edge、Brave、其它 Chromium 衍生版本或每一个 Electron 应用。

## 模板交互

内置的 `Chromium_Elevation` 模板显式设置：

```ini
UseChromeSecurePreferencesHack=n
```

在采用另一套 Chromium 权限提升兼容机制的场景中，该模板会关掉这个变通方案。那套提升机制是独立的，本设置也不会启用它。

内置的 `Edge_Fix` 模板含有一条针对 Edge `Secure Preferences` 文件的 `NormalFilePath` 规则。这类直接或常规路径规则会改变是否走到常规的沙盒迁移与转换路径；它并不会直接关闭 _UseChromeSecurePreferencesHack_。

## 应用更改

该设置和应用分类在进程初始化时确定。改动配置后要重启受影响的浏览器或应用及其相关子进程。

SandMan 和 Sandboxie Control Classic 都没有为这项设置提供专门的控件。请手工修改 `Sandboxie.ini`、通过 INI 编辑器，或借助适用的模板来配置。

## 版本历史

_UseChromeSecurePreferencesHack_ 在 Sandboxie Plus 1.18.0 / Classic 5.73.0 中公开发布。当前实现沿用同一套整体兼容思路。

## 相关配置

- [特殊映像分类](SpecialImage.md)
- [使用 Electron 检测](UseElectronDetection.md)
- [文件迁移设置](FileMigrationSettings.md)
- [Sandboxie Ini](SandboxieIni.md)
