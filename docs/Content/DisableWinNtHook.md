# Disable Win Nt Hook

<div id="disablewinnthook"></div>

`DisableWinNtHook` omits selected NT calls from the global low-level hook map. It was introduced in 1.3.0 / 5.58.0.

## Syntax

```ini
DisableWinNtHook=<name-or-pattern>
```

`DisableWinNtHook` is a repeatable pattern setting for the driver's NT syscall map. The map loader reads entries from `[SysCallPresets]`, so the setting is global rather than selected separately for each box or executable. After enumerating presets, the lookup also reads matching entries in `[GlobalSettings]`. Shipped presets already provide entries. Write the syscall entry name without its `Nt` or `Zw` prefix.

## Usage

```ini
[SysCallPresets]
DisableWinNtHook=MapViewOfSection
```

The driver scans `Zw` exports, removes the `Zw` prefix, and marks matching map entries disabled. Entries so marked are omitted when Sandboxie copies syscall information for its low-level hook path. The parser accepts multiple entries and its pattern matcher supports `*` and `?`; matching uses the export-name spelling, including case. A name or pattern matching no known entry has no effect. This is not an image-aware rule: program selectors, process groups, and negated selectors are not parsed here.

This setting does not generically disable Win32 API hooks, nor does it guarantee that every higher-level API using a named syscall becomes unhooked. `DisableWin32Hook` is a separate Win32k map control discussed in [Win32k Hooks](Win32kHooks.md).

Reload the configuration and restart affected programs. Existing hooks and loader state are not rebuilt.

## Version history

- **Changed in 1.15.9 / 5.70.9:** The map can be updated without reloading the driver.

See [Hook and Loader Compatibility](HookAndLoaderCompatibility.md).
