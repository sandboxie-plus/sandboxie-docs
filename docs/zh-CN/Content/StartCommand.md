# 启动命令

<div id="startcommand"></div>

`StartCommand` 曾在沙盒启动时通过 `Start.exe` 运行指定命令。它于 0.9.5 / 5.51.5 引入，属于自动启动项，而非[运行命令](RunCommand.md)菜单项。[^1]

<div id="syntax"></div>

## 语法

```ini
StartCommand=<命令>
```

> [!NOTE]
> 这是历史语法，当前版本不再读取该设置。

<div id="version-history"></div>

## 版本历史

- **已取代**：自 1.0.10 / 5.55.10 起由增强后的[启动程序](StartProgram.md)（`StartProgram`）设置取代。发布说明给出的迁移写法为 `StartProgram=%SbieHome%\Start.exe ...`，将省略号替换为原本要传给 `Start.exe` 的参数即可。[^2]

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L3589)
[^2]: [启动项迁移说明](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L3098-L3099)
