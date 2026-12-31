# 动态映像检测

允许 Sandboxie 根据应用程序加载的 DLL 识别此前尚未归类的应用程序。该检测默认启用，且可针对单个程序单独调整。[^1]

## 语法

```ini
DynamicImageDetection=[<program>,](y|n)
```

## 用法

```ini
[DefaultBox]
DynamicImageDetection=example.exe,n
```

保存此更改后重新启动 `example.exe` 实例，Sandboxie 将不再对该进程执行这一延迟检测步骤。既有的映像分类以及独立的早期 [Electron 检测](UseElectronDetection.md)不受影响。

启用检测后，加载 `mozglue.dll` 可将进程识别为 Firefox 系列应用；加载 `chrome_elf.dll` 或符合条件的重命名 `_elf.dll` 可将其识别为 Chromium 系列应用。加载器会对重命名模块检查可执行文件基名或特征导出函数。这些分类仅用于选择兼容性行为，并不验证程序的真实身份。

当初始的[特殊映像](SpecialImage.md)设为 `none` 时，进程保持未归类状态，因此延迟检测仍可生效。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr.c#L1128-L1168)
