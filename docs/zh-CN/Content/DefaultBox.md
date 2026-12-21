# 默认沙盒

<div id="defaultbox"></div>

选择在未指定其他沙盒时 `Start.exe` 初始使用的沙盒。SandMan 在需要默认选择时也会读取该全局设置。[^1]

<div id="syntax"></div>

## 语法

```ini
DefaultBox=<沙盒名称>
```

<div id="usage"></div>

## 用法

```ini
[GlobalSettings]
DefaultBox=BrowserBox
```

请填写现有沙盒的真实名称，而非其[别名](BoxAlias.md)。当该条目缺失或为空时，`Start.exe` 会回退为名称 `DefaultBox`。显式指定沙盒可以覆盖此初始选择。该条目本身不会创建沙盒，也不会强制应用程序在其中运行。

配置示例中的 `[DefaultBox]` 节仅指代某一个具体沙盒；修改该全局条目并不会重命名该配置节或移动其中的设置。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/apps/start/start.cpp#L2784-L2788)
