# Ignore Win32 Hook Blacklist

<div id="ignorewin32hookblacklist"></div>

`IgnoreWin32HookBlacklist` controls the stability exclusions applied before the Win32k hook patterns. It was introduced in 1.0.4 / 5.55.4.

## Syntax

```ini
IgnoreWin32HookBlacklist=(y|n)
```

This is a global driver initialization option, not a per-program rule.

## Usage

```ini
[GlobalSettings]
IgnoreWin32HookBlacklist=n
```

The default `n` keeps the built-in exclusions. With `y` those calls become eligible for ordinary selection, but they are not automatically selected. [EnableWin32Hook](EnableWin32Hook.md) and [DisableWin32Hook](DisableWin32Hook.md) still apply.

> [!WARNING]
> Some calls are excluded because they can cause system crashes or involve callbacks into user code. Keep the exclusions in place.

See [Win32k Hooks](Win32kHooks.md).
