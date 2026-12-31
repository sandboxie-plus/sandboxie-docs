# 允许强制运行沉浸式应用

<div id="allowforceimmersive"></div>

当 Sandboxie 识别到沉浸式应用（Immersive Application）时，`AllowForceImmersive` 用于允许常规强制规则选择生效。这是一项全局设置，设置目录将其标注为自 1.16.0 / 5.71.0 起可用。

## 语法

```ini
AllowForceImmersive=y|n
```

默认值为 `n`。在 Windows 8 及更高版本上，驱动会检查 AppContainer 状态，并识别某些由系统进程拉起且带有 `-ServerName:` 参数的启动行为。默认情况下，驱动会忽略对此类启动的常规强制规则选择。对于由非沙盒父进程发起的普通启动，此检查不会终止进程；除非有其他策略介入，该进程可以继续在所选沙盒之外运行。[^1]

## 用法

```ini
[GlobalSettings]
AllowForceImmersive=y
```

SandMan 中没有针对此设置的专用控件。启用后，匹配的[强制文件夹](ForceFolder.md)或[强制程序](ForceProcess.md)规则即可为沉浸式应用选择沙盒。其他启动策略仍然适用。启用此设置不保证兼容所有 UWP 或 AppContainer 应用。

另请参阅：[程序强制运行控制](ProgramForcingControls.md)。

[^1]: [驱动强制规则选择](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_force.c#L295-L305)
