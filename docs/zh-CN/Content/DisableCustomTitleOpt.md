# 禁用自定义标题优化

_DisableCustomTitleOpt_ 是 [Sandboxie Ini](SandboxieIni.md) 中的一项沙盒设置。名字容易引起误解：它并不会关掉应用的自定义标题栏，关掉的是 Sandboxie 针对自定义标题栏或自绘标题栏所做的规避优化。

实际效果是：那些原本会被跳过的窗口，Sandboxie 现在会尝试给它们加上 `[#]` 或沙盒名标题标记。

```ini
[DefaultBox]
DisableCustomTitleOpt=y
```

也可以关闭该设置，或只对某个程序生效：

```ini
DisableCustomTitleOpt=n
DisableCustomTitleOpt=program.exe,y
```

## 默认行为

设置缺失或为 `n` 时，Sandboxie 用基于几何特征的启发式规则判断窗口是否可能使用了自定义或自绘标题栏，并避免改动这类窗口的标题。用 Delphi VCL、Qt、Electron 等框架构建的应用就可能属于这一类；Sandboxie 在做这个判断时并不按框架名称识别。

设为 `DisableCustomTitleOpt=y` 后，Sandboxie 跳过这项规避检查，照常处理标题标记。但这并不保证一定会加上标记，窗口还得通过其它标题资格检查。

## 兼容性考虑

加入这项规避行为，是因为改动某些自定义或自绘窗口的标题会引发桌面窗口管理器（DWM）大量重绘，导致 CPU 占用偏高。启用 _DisableCustomTitleOpt_ 可能让受此影响的应用重新出现这个问题，但并不意味着所有 VCL、Qt、Electron 或其它自定义标题应用都会受影响。

这项设置只管 Sandboxie 的标题标记和改标题逻辑。以下内容它都管不到：

- 沙盒彩色边框或边框叠加层；
- 窗口类重命名；
- 托盘图标装饰；
- 应用自身的自定义标题栏。

[`BoxNameTitle`](BoxNameTitle.md) 等彼此独立的标题规则照常生效。

## 应用更改

该设置在进程初始化其 GUI 标题处理时读取。改动后要重启受影响的应用。

SandMan 和 Sandboxie Control Classic 都没有为这项设置提供专门的控件。请手工修改 `Sandboxie.ini`，或通过 INI 编辑器配置。

## 版本历史

- Sandboxie Plus 1.17.6 / Classic 5.72.6 引入自定义标题规避行为，以解决 DWM 重绘过于频繁的问题。
- Sandboxie Plus 1.17.8 / Classic 5.72.8 加入 _DisableCustomTitleOpt_ 作为退出口。

## 相关配置

- [标题栏中的沙盒名称](BoxNameTitle.md)
- [Sandboxie Ini](SandboxieIni.md)
