# Is Protect Screen

<div id="isprotectscreen"></div>

`IsProtectScreen` 于 1.13.2 / 5.68.2 引入，用于防止沙盒窗口被捕获。当前配置请使用[覆盖沙盒窗口](CoverBoxedWindows.md)（`CoverBoxedWindows`）。[^1]

<div id="syntax"></div>

## 语法

```ini
IsProtectScreen=y
```

> [!NOTE]
> 这是历史语法，当前版本不再读取该设置。

<div id="version-history"></div>

## 版本历史

- **已变更**：在 1.13.3 / 5.68.3 中修复了窗口保护相关问题。
- **已更名**：在 1.13.6 / 5.68.6 中更名为 `CoverBoxedWindows`。该设置与使用[阻止屏幕截图](BlockScreenCapture.md)限制沙盒化应用程序**主动**捕获屏幕属于不同方向。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L1330-L1407)
