# Open Window Station

<div id="openwndstation"></div>

`OpenWndStation` relaxes Sandboxie's normal Desktop and Window Station isolation path for compatibility. It is a box-wide setting in [Sandboxie Ini](SandboxieIni.md), disabled by default. It changes GUI initialization, selected API hooks, token handling, and Job Object UI limits; it does not create a separate desktop for the sandbox.[^1][^2][^3]

## Syntax

`OpenWndStation=(y|n)`

- `y` enables the compatibility relaxation for the sandbox.
- `n` retains the normal Desktop and Window Station isolation path. This is the default when no effective configuration overrides it.

This setting does not support the `program.exe,value` form used by [UseSbieWndStation](UseSbieWndStation.md) and [UseSbieDeskHack](UseSbieDeskHack.md).

## Usage

```ini
[DefaultBox]
OpenWndStation=y
```

Use this only when an application needs the broader compatibility path. To restore the normal path, use `OpenWndStation=n` or remove the entry if no global or template value enables it.

> [!WARNING]
> Enabling this setting reduces desktop isolation, including selected token and Job Object restrictions. It is broader than the two `UseSbie*` compatibility settings, not an equivalent replacement for them.

Restart the affected sandboxed process tree after changing the setting. Existing processes do not have their tokens, GUI bootstrap, or Job Object setup rebuilt by editing the INI file.

## GUI initialization and hooks

Normally, Sandboxie uses temporary dummy GUI objects during initialization before substituting handles for the real interactive Window Station and Desktop. With `OpenWndStation=y`, it skips that dummy-object bootstrap path so Windows can connect the process more directly to the interactive objects.[^1]

The `Gui_InitEnum` group of Desktop and Window Station hooks is not installed. This includes the normal `CreateWindowStation`, `CreateDesktop`, and `OpenDesktop` compatibility wrappers. The related security-information hooks used by `UseSbieDeskHack` are also gated off.[^1][^4]

This does not disable all GUI hooks or independent window-class, window-message, or clipboard policies. With `NoSecurityIsolation=y`, the normal GUI bootstrap, token replacement, and related Job Object UI-limit path are already bypassed, making `OpenWndStation` largely redundant for those mechanisms. See [Sandbox Desktop and Window Station](SandboxDesktop.md) for the shared architecture and interactions.

## Token and integrity behavior

In the normal restricted-token path, Sandboxie uses Untrusted integrity and restricts the logon-SID group. `OpenWndStation=y` selects Low integrity instead and preserves the group marked with `SE_GROUP_LOGON_ID`.[^2]

Two related token options affect this distinction:

- `NoUntrustedToken=y` independently selects Low rather than Untrusted integrity.
- `KeepTokenIntegrity=y` preserves the source integrity level, superseding that Low-versus-Untrusted choice.

These changes do not preserve every property of the original token. Administrator groups, privileges, and other token restrictions remain separate.

## Job Object UI restrictions

With `OpenWndStation=y`, Sandboxie omits the normal basic UI-limit set applied through its Job Object setup:[^3]

- `JOB_OBJECT_UILIMIT_EXITWINDOWS`;
- `JOB_OBJECT_UILIMIT_HANDLES`;
- `JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS`;
- `JOB_OBJECT_UILIMIT_READCLIPBOARD`.

The process may still belong to a Sandboxie Job Object. Omitting these limits does not disable every clipboard hook, remove filesystem, registry, IPC, or network isolation, or grant unrestricted access to GUI objects.

## Sandbox Options

If **Security Isolation** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

In SandMan, open **Sandbox Options > Security Options > Security Isolation > Desktop Isolation** and use:

**Open Window Station (improves compatibility by reducing desktop isolation)**

Checking the box writes `OpenWndStation=y`. Clearing it removes the explicit box value rather than writing `n`, so an inherited global or template value can become effective. The unchecked state corresponds to the runtime's disabled default only when no inherited value enables it.[^5]

The runtime behavior is in shared Sandboxie components; this SandMan control does not establish an equivalent control in Sandboxie Control Classic.

## Version history

- **Changed in 1.15.6 / 5.70.6:** Fixed a Windows 10 BSoD involving `OpenWndStation=y` and applications calling `CreateDesktopA/W`. The current path omits the relevant Job Object UI limits; the old failure is not a current documented limitation.[^6]
- **Changed in 1.16.7 / 5.71.7:** Fixed the interaction with `SandboxieAllGroup=y` by preserving the logon SID before adding the Sandboxie group.[^7]

## Related pages

- [Sandbox Desktop and Window Station](SandboxDesktop.md)
- [Use Sbie Window Station](UseSbieWndStation.md)
- [Use Sbie Desk Hack](UseSbieDeskHack.md)
- [Advanced Token Settings](AdvancedTokenSettings.md)
- [Open Win Class](OpenWinClass.md)
- [No Rename Win Class](NoRenameWinClass.md)

[^1]: Source: [GUI initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/gui.c#L963-L977) and [Desktop/Window Station hook initialization](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/guienum.c#L228-L250), 1.19.1 / 5.74.1.
[^2]: Source: [Token integrity selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L1320-L1351), [integrity-preservation override](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L2344-L2359), and [logon-SID preservation](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/drv/token.c#L1424-L1433).
[^3]: Source: [GuiServer Job Object UI restrictions](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/svc/GuiServer.cpp#L1070-L1092).
[^4]: Source: [ADVAPI security-information hook gate](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L244-L253) and [NTMARTA hook gate](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/Sandboxie/core/dll/advapi.c#L685-L688).
[^5]: Source: [SandMan loading](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L229), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L501), and [checkbox write/reset helper](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/SandboxiePlus/SandMan/Windows/OptionsWindow.cpp#L1165-L1199).
[^6]: Source: [1.15.6 / 5.70.6 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L878-L896).
[^7]: Source: [1.16.7 / 5.71.7 changelog](https://github.com/sandboxie-plus/Sandboxie/blob/ada9496e372a509e43463915568420788e33340d/CHANGELOG.md#L561-L570).
