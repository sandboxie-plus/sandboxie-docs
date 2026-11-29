# 使用拖放变通方案

*UseDragDropHack* 控制 Sandboxie 的一项兼容变通，用于把文件拖放到注册了 OLE 放置目标的沙盒化应用窗口上。它把一次窗口消息形式的文件放置桥接到该目标；它既不是访问宿主文件的通用许可，也不是所有拖放操作的开关。

## 配置与默认值

```ini
[DefaultBox]
UseDragDropHack=y
```

当前运行时把缺失的有效值当作 `y`：默认就会请求这个变通方案。这与设置元数据不一致，元数据里写的是 `[bN]`。显式写 `n` 会对匹配的进程关闭这条兼容路径，但不会普遍禁用拖放。

该设置也支持带可执行文件限定的值：

```ini
[DefaultBox]
UseDragDropHack=example.exe,n
```

映像名称的查找支持不区分大小写的程序名模式和已配置的进程组。某个具体程序、模式或组的正匹配优先于否定匹配，两者又都优先于通用值。`*,` 选择器与未限定值优先级相同。同一优先级内的多个匹配，后列出的条目会覆盖先列出的。沙盒配置还可能从模板或 `[GlobalSettings]` 继承条目，所以排查覆盖问题时请检查实际生效的配置。

例如，可选的 `OfficeLicensing` 兼容模板里含有 `UseDragDropHack=excel.exe,n`。当该模板应用于某个沙盒时，就能对 Excel 关掉这个变通方案。模板称其为 Excel 兼容性修复，但没有说明它具体解决的是什么故障。

## 变通方案的工作方式

钩子安装到位后，Sandboxie 先调用真正的 OLE `RegisterDragDrop`。注册成功后，如果窗口原本不接受 `WM_DROPFILES`，该变通方案会加上 `WS_EX_ACCEPTFILES`，把应用的 `IDropTarget` 与窗口关联起来，并安装 Sandboxie 的窗口过程处理。收到兼容的文件放置消息时，Sandboxie 构造一个 OLE 数据对象，并调用目标的 `DragEnter`、`DragOver` 和 `Drop` 方法。`RevokeDragDrop` 成功时会移除添加的关联和窗口样式。

这只是覆盖范围内文件放置路径的兼容桥接，并不保证每个应用或每种数据格式都能用。沙盒常规的文件访问与恢复规则依然独立生效。

## 条件与限制

只有当 Sandboxie 的 OLE 初始化运行、且其 COM 代理路径处于活动状态时，才会安装 `RegisterDragDrop` 和 `RevokeDragDrop` 钩子。即便配置了 `UseDragDropHack=y`，`DisableComProxy=y` 或开放 COM 模式也会绕过那个安装钩子的分支。

启用 `OpenWinClass=*` 时，Sandboxie 也不会安装这个变通方案：它所需的属性钩子和窗口过程钩子在该模式下不可用。只开放某些窗口类的规则与“开放所有类”不是一回事。这并不意味着 `OpenWinClass=*` 会禁用所有形式的拖放。更宽泛的窗口访问设置参见[开放窗口类](OpenWinClass.md)。

有些类型的应用在文件放置消息走到这条路径之后还有额外处理。这些处理并不使该设置变成浏览器专用，也不保证各应用表现完全一致。

## 用户界面与应用更改

SandMan 和 Sandboxie Control Classic 目前都没有为 `UseDragDropHack` 提供专用复选框。在 SandMan 中，请通过 **沙盒选项 > 编辑 ini 节 > 编辑 ini** 修改。

该选项是在沙盒化进程里 SbieDll 初始化其 `ole32.dll` 钩子时读取的，而不是每次放置时读取。改动后要重启受影响的沙盒化应用，好让它们的 OLE 钩子使用新值。通常不需要重启 SandMan、服务或驱动程序。

## 版本历史

设置元数据把 Sandboxie Plus 1.9.6 列为引入版本。1.9.6 的源码改动加入了配置检查以及 Excel 模板中的例外。底层的拖放桥接本身早于这项设置。

## 相关页面

- [开放窗口类](OpenWinClass.md)
- [Sandboxie Ini](SandboxieIni.md)
