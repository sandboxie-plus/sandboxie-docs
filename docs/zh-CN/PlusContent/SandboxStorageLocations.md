# 沙盒存储位置

在 SandMan 中打开 **选项 > 全局设置 > 高级选项**。使用 **沙盒配置** 选择默认沙盒和存储路径，使用 **Sandboxie.ini** 从外部文件加载沙盒定义。

## 选择默认沙盒

在 **沙盒配置** 中，于 **默认沙盒** 下拉列表选择一个已有沙盒并点击 **应用**。这会修改未指定沙盒时的[默认目标](../Content/DefaultBox.md)，不会改变任何沙盒的文件存放路径。

## 更改 Sandboxie 查找沙盒数据的位置

> [!WARNING]
> 更改文件系统根目录不会自动移动已有内容，使用新位置的沙盒可能会显示为空。修改前请先记录原始路径，以便必要时恢复。[^1]

1. 在 **沙盒配置** 中找到 **沙盒文件系统根目录**，修改盘符或上级目录，并保留路径中的 `%USER%` 和 `%SANDBOX%` 变量，以区分不同用户和沙盒。
2. 如果只是想更换存储磁盘，请不要修改注册表根目录与 IPC 根目录——它们是 Windows 对象命名空间中的名称，而非该磁盘上的文件夹。
3. 点击 **应用** 并查看确认提示。再次使用沙盒前先核对沙盒目录；若发现文件缺失，请在创建新内容前恢复原始根目录并检查旧位置。

全局路径适用于继承它的所有沙盒。如果某个沙盒仍在使用其他位置，请检查该沙盒自身的设置。有关路径格式，请参阅 [FileRootPath](../Content/FileRootPath.md)、[KeyRootPath](../Content/KeyRootPath.md) 与 [IpcRootPath](../Content/IpcRootPath.md)。

## 加载便携沙盒配置

在 **Sandboxie.ini** 页面，可通过以下方式维护 **导入路径（Import Path）** 列表：

- **添加便携沙盒**：选择一个现有的 INI 文件。
- **创建便携沙盒**：创建一个新的 INI 文件，并以文件名自动命名一个已启用的沙盒。例如 `Test Box.ini` 会生成名为 `Test_Box` 的配置节。请选用尚未被占用的文件名。
- **添加便携根目录**：添加一个用于检索便携配置的目录。建议使用专用文件夹，不要与无关文件混放。

点击 **应用** 保存 [ImportBox](../Content/ImportBox.md) 条目。如需停止从某路径导入，选中该项后点击 **移除** 并应用更改。移除条目不会删除外部文件本身。[^2]

> [!IMPORTANT]
> 针对 `Sandboxie.ini` 的[配置保护](../Content/ConfigurationProtection.md)不会保护这些外部配置文件。请确保只使用受信任用户才能修改的文件和目录。

[^1]: [SandMan 更改文件根目录时的确认逻辑](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2467-L2492)
[^2]: [便携沙盒与目录操作逻辑](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2772-L2832)
