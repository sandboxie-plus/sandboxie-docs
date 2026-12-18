# Copy Device Groups

<div id="copydevicegroups"></div>

`CopyDeviceGroups` requests device groups during reconstruction when the token constructor supports them. The settings catalog dates the option to 1.17.0 / 5.72.0.

## Syntax

```ini
CopyDeviceGroups=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `CopyDeviceGroups=n`.

## Usage

```ini
[DefaultBox]
CopyDeviceGroups=y
```

*CopyDeviceGroups* requests preservation of the source token's `TokenDeviceGroups` during modern token reconstruction. It is a box-wide Boolean setting: applicable enabled templates and `GlobalSettings` fallback can contribute to the effective configuration, but executable-specific selectors are not supported.

It applies to the modern reconstruction described under [Token processing stages](AdvancedTokenSettings.md#token-processing-stages), not legacy filtering or the duplication selected by *UnrestrictedToken*. An explicit `UseCreateToken=y` is not required: the modern path can also be selected by *SandboxieAllGroup* or when the legacy filter is unavailable. Enabling *CopyDeviceGroups* does not itself select that path.

*ReplicateToken* enables the device-group copy decision even when `CopyDeviceGroups=n` is explicitly configured. These settings are not aliases: *CopyDeviceGroups* requests only this optional field, not the broader preservation performed by *ReplicateToken*.

Retrieval is best effort. Sandboxie needs a usable source-token handle and must successfully query and allocate space for the device-group information. If the handle is unavailable, allocation fails, or the queries cannot retrieve the information, construction can continue without it.

Transfer also depends on the available token constructor. The extended `ZwCreateTokenEx` path accepts device groups; the older `ZwCreateToken` fallback does not. A failure of the extended constructor does not automatically trigger a retry without device groups. Enabling the setting therefore does not guarantee preservation on every supported system.

Device groups are distinct from ordinary token groups (`TokenGroups`), token security attributes (`TokenSecurityAttributes`), and AppContainer capabilities. They are not a list of hardware devices. This setting does not control ordinary group membership or deny-only conversion, *SandboxieAll* group insertion, user SID substitution, integrity reduction, privilege reduction, or the separate *CopyTokenAttributes* operation.

Preserving device-group information does not itself restore administrator privileges, change device ACLs, disable Sandboxie device restrictions or file and Registry virtualization, bypass other security controls, or grant unrestricted host-device access. It does not guarantee application compatibility.

See [Advanced Token Settings](AdvancedTokenSettings.md).
