<div id="usesbiewndstation"></div>

# Use Sbie Window Station

`UseSbieWndStation`, available since 0.7.3 / 5.49.5, lets Sandboxie return its dummy Window Station when an application's `CreateWindowStationA/W` call fails. It is a compatibility setting in [Sandboxie Ini](SandboxieIni.md), enabled by default, with box-wide and per-image forms.[^1][^2]

## Syntax

`UseSbieWndStation=(y|n)`

`UseSbieWndStation=<program>,(y|n)`

- `y` allows the dummy-station fallback. This is the default when no matching configuration overrides it.
- `n` disables the setting-controlled fallback for the affected programs, subject to the built-in exceptions below.
- `<program>` selects an executable image, for example `program.exe`. The image-aware reader also supports process groups, wildcards, and negated selectors. A matching positive image/group rule takes priority over a negated rule, which takes priority over an all-program `*` selector or unqualified value; later entries of equal priority in the configuration enumeration win.[^3]

## Usage

Disable the general fallback in one sandbox:

```ini
[DefaultBox]
UseSbieWndStation=n
```

Or keep the enabled default and disable it only for one executable:

```ini
[DefaultBox]
UseSbieWndStation=program.exe,n
```

Restart affected applications after changing the setting so the dummy objects and hooks have a predictable initialization state.

## Compatibility behavior and limits

The `CreateWindowStationA/W` wrappers first call the real Windows API. If it succeeds, they return the newly created Window Station unchanged. Only after failure do they return the dummy Window Station, and only if that handle is available and the setting or a built-in exception permits it. Otherwise the wrapper logs the failure and returns a null handle.[^2]

The dummy station is a real, non-interactive Windows object. This setting does not:

- force every process onto that station;
- create a permanent Window Station unique to each sandbox;
- control the `CreateDesktop` retry path;
- change the process token or Job Object UI limits.

> [!NOTE]
> `UseSbieWndStation=n` does not disable this fallback for processes internally classified as Chrome or Firefox image types. Those exceptions are separate from the setting.[^2]

With [OpenWndStation](OpenWndStation.md) enabled, the normal Desktop and Window Station hook group is not installed, so this setting does not restore that wrapper path. Application Compartment mode also skips that group.[^4]

See [Sandbox Desktop and Window Station](SandboxDesktop.md) for how the dummy objects relate to normal GUI initialization. [UseSbieDeskHack](UseSbieDeskHack.md) controls different compatibility workarounds.

## Sandbox Options

In SandMan, open **Sandbox Options > Various Options > Compatibility** and use:

**Emulate sandboxed window station for all processes**

The label is broader than the implemented behavior: the setting primarily controls the fallback after `CreateWindowStation` failure, not the normal Window Station of every process.

The checkbox is checked by default. Clearing it writes `UseSbieWndStation=n`; checking it removes the unqualified box value instead of writing `y`. Image-specific entries remain, and inherited values can become effective. SandMan also supports image-aware editing for this option.[^5]

The runtime support is shared by Sandboxie components; this SandMan control does not establish UI parity with Sandboxie Control Classic.

## Version history

- **Changed in 1.0.6 / 5.55.6:** Enabled by default.[^6]

## Related pages

- [Sandbox Desktop and Window Station](SandboxDesktop.md)
- [OpenWndStation](OpenWndStation.md)
- [Use Sbie Desk Hack](UseSbieDeskHack.md)
- [Special Image](SpecialImage.md)

[^1]: Source: [0.7.3 / 5.49.5 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L3925-L3928).
[^2]: Source: [CreateWindowStationA/W wrappers and enabled fallback default](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L614-L649), 1.19.1 / 5.74.1.
[^3]: Source: [Image-selector matching and priority](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L257-L315) and [effective-value selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L418-L450).
[^4]: Source: [Desktop and Window Station hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L250).
[^5]: Source: [SandMan image-aware option](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L74-L75), [loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L204-L205), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L450-L451), and [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199).
[^6]: Source: [1.0.6 / 5.55.6 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L3173-L3184).
