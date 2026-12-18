# Always Use Win32k Hooks

<div id="alwaysusewin32khooks"></div>

`AlwaysUseWin32kHooks` was a per-program Win32k hook override. It was introduced in 1.0.3 / 5.55.3.

## Syntax

```ini
AlwaysUseWin32kHooks=<program>,y
```

> [!NOTE]
> This is historical syntax from the release notes. Current builds do not read this key.

Use [UseWin32kHooks](UseWin32kHooks.md) for current process selection. The global [EnableWin32kHooks](EnableWin32kHooks.md) switch controls availability separately.

## Version history

- **Removed in 1.0.11 / 5.55.11:** The old override no longer selects hooks.

See [Win32k Hooks](Win32kHooks.md).
