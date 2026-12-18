# Use Sbie Desk Hack

<div id="use-sbiedesk-hack"></div>

`UseSbieDeskHack`, available for broader process use since 1.1.2 / 5.56.2, enables compatibility workarounds for selected Window-object security queries and Desktop creation under Sandboxie's restricted token. It is a setting in [Sandboxie Ini](SandboxieIni.md), enabled by default, with box-wide and per-image forms.[^1][^2]

## Syntax

`UseSbieDeskHack=(y|n)`

`UseSbieDeskHack=<program>,(y|n)`

- `y` enables the setting-controlled workarounds. This is the default when no matching configuration overrides it.
- `n` disables those workarounds for the affected programs, subject to built-in exceptions below.
- `<program>` selects an executable image, for example `program.exe`. The image-aware reader also supports process groups, wildcards, and negated selectors. Positive image/group rules take priority over negated rules, then all-program `*` selectors or unqualified values; later entries of equal priority in the configuration enumeration win.[^3]

## Usage

Disable the general workaround in one sandbox:

```ini
[DefaultBox]
UseSbieDeskHack=n
```

Or keep the enabled default and disable it only for one executable:

```ini
[DefaultBox]
UseSbieDeskHack=program.exe,n
```

Restart affected applications or their sandboxed process tree after changing this setting. It affects hook installation as well as runtime retries.

## Security-information queries

Sandboxie can retry selected failed Window-object DACL queries against its dummy Window Station. This covers specific `GetSecurityInfo` and related NTMARTA compatibility paths, not every security-descriptor request. Narrow `SetSecurityInfo` handling also exists for selected internally classified browser images; it is not universal fake-success behavior.[^2]

## Desktop creation

The `CreateDesktopA/W` wrappers follow this sequence:[^4]

1. Call the normal Windows API and return immediately if it succeeds.
2. If a dummy Window Station is available, temporarily switch to it and retry the original call. This retry does not depend on `UseSbieDeskHack`.
3. If the call still fails and the setting or a built-in image exception applies, retry with null device, display-mode, and security-attribute parameters.
4. Restore the previous Window Station when one was saved. Return a successful Desktop handle or use Sandboxie's final compatibility fallback.

The final fallback logs the failure and returns an event handle rather than a real Desktop handle. Applications must not interpret it as successful creation of a usable Windows Desktop. Disabling this setting does not remove that final fallback.[^4]

Sandboxie does not install an equivalent `CreateDesktopEx` hook in this hook group. The separate `OpenDesktop` wrapper can return a duplicated handle to the real interactive Desktop for the normal `Default` path; it is not controlled by this setting.[^5]

> [!NOTE]
> `UseSbieDeskHack=n` does not disable every related workaround for processes internally classified as Chrome, Firefox, or Acrobat Reader image types. Those built-in exceptions are independent of the configured value.[^2][^4]

With [OpenWndStation](OpenWndStation.md) enabled, the normal Desktop hook group and the relevant security-information hooks are not installed. Application Compartment mode also bypasses the normal Desktop hook group. This option does not restore either path.[^2][^5]

## Sandbox Options

In SandMan, open **Sandbox Options > Various Options > Compatibility** and use:

**Use desktop object workaround for all processes**

The checkbox is checked by default. Clearing it writes `UseSbieDeskHack=n`; checking it removes the unqualified box value instead of writing `y`. Image-specific entries remain, and inherited values can become effective. SandMan also supports image-aware editing for this option.[^6]

The runtime support is shared by Sandboxie components; this SandMan control does not establish an equivalent control in Sandboxie Control Classic.

## Version history

- **Changed in 1.8.2 / 5.63.2:** Enabled by default.[^7]

## Related pages

- [Sandbox Desktop and Window Station](SandboxDesktop.md)
- [OpenWndStation](OpenWndStation.md)
- [Use Sbie Window Station](UseSbieWndStation.md)
- [Special Image](SpecialImage.md)

[^1]: Source: [1.1.2 / 5.56.2 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L2761-L2772).
[^2]: Source: [ADVAPI security-information wrappers](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L508-L547), [NTMARTA security-information wrappers](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L733-L769), [ADVAPI hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L244-L253) and [NTMARTA hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L685-L688), 1.19.1 / 5.74.1.
[^3]: Source: [Image-selector matching and priority](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L257-L315) and [effective-value selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/config.c#L418-L450).
[^4]: Source: [CreateDesktopA/W retries and final fallback](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L657-L750).
[^5]: Source: [Hook selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L280) and [OpenDesktop handling](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L755-L850).
[^6]: Source: [SandMan image-aware option](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L74-L75), [loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L204-L205), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L450-L451), and [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199).
[^7]: Source: [1.8.2 / 5.63.2 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L2034-L2048).
