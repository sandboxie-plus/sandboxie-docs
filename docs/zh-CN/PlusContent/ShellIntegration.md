# 系统集成

在 SandMan 中打开 **选项 > 全局设置 > 系统集成**。在 **Windows Shell** 中配置启动方式与文件资源管理器命令，在 **任务栏托盘** 中调整窗口行为，或在 **运行菜单** 中管理所有沙盒共享的快捷项。

## 选择 SandMan 的启动时机

**Windows Shell** 下的两个启动选项相互独立：

- **随系统启动沙盒管理器**：在登录 Windows 时自动启动 SandMan。
- **随沙盒化应用启动沙盒管理器**：允许 Sandboxie 按需启动 SandMan。如果希望仅按需启动而不随每次登录自启，请取消勾选第一项并完全勾选第二项。

点击 **应用**。如果第二项不可用，请确认 SandMan 已连接到 Sandboxie 服务。复选框呈半选状态表示自动启动已开启，但所配置的代理并非以 `SandMan.exe` 启动；保持半选状态即可保留原有配置。[^1]

第二项对应 `Sandboxie.ini` 中的两条按用户配置：完全勾选时会将 `SbieCtrl_EnableAutoStart` 设为 `y`，并将 `SbieCtrl_AutoStartAgent` 设为 `SandMan.exe -autorun`；取消勾选时仅将 `SbieCtrl_EnableAutoStart` 设为 `n`，不会删除代理命令。服务在启动前会检查当前会话是否已有已注册的界面实例。[^2]

## 添加文件资源管理器命令

在 **Windows Shell** 下勾选 **在资源管理器中添加“在沙盒中运行”右键菜单**，然后点击 **应用**。在文件资源管理器中右键点击程序即可看到 **在沙盒中运行**。该项仅提供按需启动入口，并非强制程序每次都在沙盒中运行的规则。取消勾选并应用即可移除该右键命令。

## 将 SandMan 保留在系统托盘

在 **任务栏托盘** 中，确保已启用托盘图标，并将 **当关闭主窗口时** 设为 **关闭时最小化到托盘**。点击 **应用**，随后关闭主窗口并尝试从托盘重新打开。**最小化到托盘** 单独控制窗口最小化按钮的行为。

如需固定常用沙盒、筛选显示列表或调整图标点击行为，请参阅[系统托盘菜单](SystemTray.md)。

## 为所有沙盒添加运行菜单项

在 **运行菜单** 中点击 **添加程序**，选择目标程序并核对名称与命令行，点击 **应用** 后打开任意沙盒的运行菜单即可查看该项。如需撤销，在全局编辑器中选中该条目点击 **移除** 并再次应用。如需仅针对单个沙盒添加运行命令，请改用 [RunCommand](../Content/RunCommand.md)。

返回[全局设置](GlobalSettings.md)。

[^1]: [SandMan 读取启动选项](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L1405-L1418)与[保存选定状态](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2090-L2098)
[^2]: [服务端的自启检查](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/Sandboxie/core/svc/sbieiniserver.cpp#L1561-L1618)与[代理选择逻辑](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/Sandboxie/core/svc/sbieiniserver.cpp#L1695-L1715)
