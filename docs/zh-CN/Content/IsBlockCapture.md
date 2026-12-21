# Is Block Capture

<div id="isblockcapture"></div>

`IsBlockCapture` 是[阻止屏幕截图](BlockScreenCapture.md)（`BlockScreenCapture`）的原始名称。1.13.4 / 5.68.4 发布说明将其描述为用于限制沙盒化程序进行屏幕捕获。[^1]

<div id="syntax"></div>

## 语法

```ini
IsBlockCapture=y
```

> [!NOTE]
> 这是历史语法，当前版本不再读取该设置。

<div id="version-history"></div>

## 版本历史

- **已更名**：在 1.13.6 / 5.68.6 中更名为 `BlockScreenCapture`，该版本同时修正了 Windows 7 兼容性。新配置请使用当前名称。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L1329-L1374)
