# Sandbox Desktop and Window Station

## Overview

Sandboxie does not normally give every sandbox its own persistent Windows Window Station and Desktop. Instead, it uses temporary dummy GUI objects and controlled handle substitution during GUI initialization and compatibility handling. A normal sandboxed GUI process ultimately connects to the interactive Window Station and Desktop rather than remaining on a dedicated per-sandbox Win32 desktop.

This page describes that architecture and three settings that affect it:

| Setting | Default | Scope | Current role |
| --- | --- | --- | --- |
| [OpenWndStation](OpenWndStation.md) | `n` | Box-wide | Broad compatibility relaxation of the Desktop/Window Station isolation path |
| [UseSbieWndStation](UseSbieWndStation.md) | `y` | Box-wide or image-aware | Dummy Window Station fallback after `CreateWindowStation` fails |
| [UseSbieDeskHack](UseSbieDeskHack.md) | `y` | Box-wide or image-aware | Window-object security and `CreateDesktop` compatibility workarounds |

`OpenWndStation` changes token construction, GUI initialization, hook installation, and Job Object UI limits. The two `UseSbie*` settings instead provide narrower compatibility fallbacks within the normal model.

## Windows object model

The Windows GUI object hierarchy relevant to these settings is:

```text
Session
  |
  +-- Window Station
        |
        +-- Desktop
              |
              +-- windows / GUI objects
```

A process is associated with a Window Station, and each GUI thread is associated with a Desktop. The interactive Window Station is normally named `WinSta0`; desktops belonging to that station can display interactive user-interface elements and receive user input.

## Normal Sandboxie GUI initialization

With the default setting:

```ini
OpenWndStation=n
```

Sandboxie initializes a GUI process through this high-level flow:

```text
restricted sandboxed process
        |
        v
Sandboxie obtains GUI objects and handles through SbieSvc
        |
        v
temporary dummy Window Station and Desktop bootstrap
        |
        v
first GUI conversion
        |
        v
Sandboxie applies handles for the real interactive
Window Station and Desktop
        |
        v
normal sandboxed GUI execution
```

The main components have distinct responsibilities:

- SbieDll installs GUI and API hooks, coordinates the bootstrap, substitutes selected handles, and implements compatibility fallbacks.
- SbieSvc and its GuiServer create or obtain the dummy GUI objects, duplicate appropriate handles for the process, and apply relevant Job Object UI restrictions.
- The driver participates in token construction and the token behavior required by this model.
- Separate Win32k hook and filter mechanisms exist, but they are not the main implementation of the three settings on this page.

## Dummy Window Station

Sandboxie's dummy Window Station is a real, non-interactive Win32 Window Station object, not an invented pseudo-handle. It contains a real Desktop and is accessible to the restricted process during GUI bootstrap and compatibility fallbacks.

The dummy station is not a permanent, unique Window Station assigned to each sandbox, and its Desktop is not the application's final interactive desktop. Sandboxie can reuse the dummy object when an application cannot create or query a GUI object normally under its restricted token.

## `OpenWndStation`

[OpenWndStation](OpenWndStation.md) is the broad compatibility relaxation among these settings. It is box-wide and disabled by default. Enabling it skips the normal dummy-object bootstrap, changes selected hooks, and relaxes token and Job Object restrictions; it does not give the process an unchanged host token or unrestricted access to GUI objects.

### Token and integrity behavior

In the normal restricted-token path, enabling `OpenWndStation` selects Low instead of Untrusted integrity and preserves the logon-SID group. `NoUntrustedToken` and `KeepTokenIntegrity` can independently affect the integrity outcome. See [token and integrity behavior](OpenWndStation.md#token-and-integrity-behavior) for the details and limits.

### Job Object UI restrictions

Enabling `OpenWndStation` omits the normal basic Job Object UI-limit set through this path, not Job Object membership itself. See [Job Object UI restrictions](OpenWndStation.md#job-object-ui-restrictions) for the affected limits.

### GUI-hook boundary

With `OpenWndStation=y`, the normal Desktop and Window Station hook group is not installed, so the two `UseSbie*` settings do not restore those wrappers. Other GUI hooks, window-class policies, clipboard handling, and non-GUI isolation remain independent. See [GUI initialization and hooks](OpenWndStation.md#gui-initialization-and-hooks).

## `UseSbieWndStation`

[UseSbieWndStation](UseSbieWndStation.md) is enabled by default and supports box-wide and image-aware configuration. After an application's `CreateWindowStationA/W` call fails, the wrapper can return the dummy Window Station when it is available.

This is a compatibility fallback, not a separate persistent station for each sandbox. It does not control Desktop creation, token construction, or Job Object UI limits. Chrome and Firefox image types retain a built-in fallback even when the configured value is `n`. See the standalone reference for syntax, examples, GUI controls, and version history.

## `UseSbieDeskHack`

[UseSbieDeskHack](UseSbieDeskHack.md) is enabled by default and supports box-wide and image-aware configuration. It provides selected Window-object security-query workarounds and an additional Desktop-creation retry. Chrome, Firefox, and Acrobat Reader image types retain related built-in exceptions even when the configured value is `n`.

### Security-information queries

Selected failed Window-object DACL queries can be retried against the dummy Window Station. This is not redirection of every security-descriptor request or universal fake-success behavior. See [security-information queries](UseSbieDeskHack.md#security-information-queries).

### `CreateDesktop` compatibility

Desktop creation first tries the normal API, then retries with the dummy Window Station when available. `UseSbieDeskHack` controls an additional simplified-parameter retry, not every retry or final fallback. The normal hook group does not include `CreateDesktopEx`.

With `OpenWndStation=y`, the normal `CreateDesktop` and `OpenDesktop` wrappers are not installed. See [Desktop creation](UseSbieDeskHack.md#desktop-creation) for the sequence, return-handle limitations, and separate `OpenDesktop` behavior.

## Interactions and boundaries

### `NoSecurityIsolation`

With `NoSecurityIsolation=y`, important normal paths are already bypassed, including primary-token replacement, the normal Sandboxie GUI bootstrap, the relevant Desktop and Window Station hook set, and the same Job UI-restriction path. `OpenWndStation` is therefore largely redundant for those particular mechanisms.

Application Compartment mode can still retain independent GUI, window-message, and window-class policies. It should not be described as having no GUI isolation.

### Window-class policy

`OpenWinClass`, `ClosedWinClass`, and `NoRenameWinClass` control related but independent window-policy mechanisms. `OpenWndStation` does not make those settings generally redundant. See [Open Win Class](OpenWinClass.md) and [No Rename Win Class](NoRenameWinClass.md).

### Clipboard

The clipboard is associated with a Window Station, but Sandboxie also implements separate clipboard hooks and proxy behavior. `OpenWndStation` omits `JOB_OBJECT_UILIMIT_READCLIPBOARD`; it does not replace or disable all Sandboxie clipboard handling.

### Win32k and other desktop options

The settings on this page are implemented primarily through SbieDll USER32, ADVAPI, and NTMARTA hooks, SbieSvc/GuiServer behavior, and driver token adjustments. Separate Win32k hook and filter mechanisms are outside this page.

[NoSandboxieDesktop](NoSandboxieDesktop.md) is a separate, broader debugging and compatibility option that can bypass Sandboxie's normal desktop proxy and bootstrap. The Insider-only [UseSandboxDesktop](UseSandboxDesktop.md) control is not evidence of a separate runtime desktop.

Secure-desktop and UAC behavior use a separate flow. See [Prompt On Secure Desktop](PromptOnSecureDesktop.md) and [Use Sandboxie UAC](UseSandboxieUAC.md).

## SandMan configuration

### `OpenWndStation`

The control is under **Sandbox Options > Security Options > Security Isolation > Desktop Isolation**. See [OpenWndStation Sandbox Options](OpenWndStation.md#sandbox-options) for the label and write/reset behavior.

### `UseSbieWndStation`

The control is under **Sandbox Options > Various Options > Compatibility**. Its label describes emulation for all processes, but its current role is the failed-creation fallback described above. See [UseSbieWndStation Sandbox Options](UseSbieWndStation.md#sandbox-options).

### `UseSbieDeskHack`

The control is also under **Sandbox Options > Various Options > Compatibility**. See [UseSbieDeskHack Sandbox Options](UseSbieDeskHack.md#sandbox-options).

Selecting a checkbox's default state can remove an explicit box value and expose inherited configuration; it does not necessarily force the runtime default. The standalone pages explain the individual mappings and image-aware controls.

## Applying configuration changes

`OpenWndStation` affects token construction, GUI initialization, hook installation, and Job Object setup. Recreate or restart the affected sandboxed process tree after changing it; an existing process will not have its token, Job Object, or Desktop bootstrap rebuilt.

`UseSbieWndStation` is consulted during `CreateWindowStation` compatibility handling, but restarting affected applications is recommended so the dummy objects and hooks have a predictable initialization state. `UseSbieDeskHack` affects both hook installation and runtime compatibility retries, so affected applications or process trees should also be restarted after it changes.

A SandMan, SbieSvc, or driver restart is not normally required.

## Failure behavior

Failures can occur while creating dummy GUI objects, obtaining or duplicating real Window Station and Desktop handles, completing GUI bootstrap, or processing native and compatibility calls to `CreateWindowStation`, `CreateDesktop`, and `OpenDesktop`.

Sandboxie retries or applies compatibility fallbacks for some failures, while other failures can cause the individual API call or GUI initialization to fail. Applications should not rely on one universal error code or on the internal form of a compatibility handle.

## Sandboxie Plus and Classic

Runtime support for these settings is implemented in shared Sandboxie components. SandMan provides the current controls, and compatible INI settings can be consumed by the shared runtime. No equivalent current controls were confirmed in the Sandboxie Control Classic interface, so UI parity should not be assumed.

## Version history

The individual references own the verified setting-specific history:

- [OpenWndStation fixes and compatibility changes](OpenWndStation.md#version-history)
- [UseSbieWndStation](UseSbieWndStation.md), introduced in 0.7.3 / 5.49.5; [later default change](UseSbieWndStation.md#version-history)
- [UseSbieDeskHack](UseSbieDeskHack.md), available for broader process use since 1.1.2 / 5.56.2; [later default change](UseSbieDeskHack.md#version-history)

## Related pages

- [Sandboxie Ini](SandboxieIni.md)
- [OpenWndStation](OpenWndStation.md)
- [Use Sbie Window Station](UseSbieWndStation.md)
- [Use Sbie Desk Hack](UseSbieDeskHack.md)
- [Open Win Class](OpenWinClass.md)
- [No Rename Win Class](NoRenameWinClass.md)
- [Prompt On Secure Desktop](PromptOnSecureDesktop.md)
- [Use Sandboxie UAC](UseSandboxieUAC.md)
- [Special Image](SpecialImage.md)
