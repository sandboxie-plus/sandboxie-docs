# System Endpoints

Sandboxie permits some IPC and RPC communication with Windows system services while applying specialized message-level filters to sensitive endpoints. The settings on this page disable one of those endpoint-specific filters when required for compatibility.

They do not generically open LSA, SAM, or WPAD. Generic IPC reachability, normal Windows access checks, and unrelated Sandboxie restrictions remain separate.

All three settings are box-wide Boolean options, default to disabled, and are not executable-qualified. They can be inherited through the normal effective Sandboxie configuration, including templates.

## IPC reachability and endpoint filtering

Sandboxie handles generic IPC reachability and endpoint-specific request filtering as separate layers:

```text
sandboxed process
       |
       v
generic IPC path/object policy
       |
       +-- denied -> connection fails
       |
       v
endpoint reachable
       |
       v
endpoint-specific operation filter
       |
       v
request allowed or denied
```

[Open IPC Path](OpenIpcPath.md) can make an IPC object reachable, while [Closed IPC Path](ClosedIpcPath.md) can deny reachability. The `Open...Endpoint` settings documented here affect the later, specialized operation filter. Opening an IPC path does not inherently remove that filter, and an endpoint setting does not inherently make a closed IPC object reachable.

## OpenLsaEndpoint

[`OpenLsaEndpoint`](OpenLsaEndpoint.md) relaxes the fixed LSA operation filter, not the separate password filter.

### Security history

The LSA endpoint filter was introduced in Sandboxie Plus 0.5.4 / Classic 5.46.0 in response to the issue later tracked as security issue ID-8 / CVE-2019-13502. The filter remains enabled by default; `OpenLsaEndpoint=y` is a compatibility relaxation for software that requires an operation the filter would otherwise deny.

## OpenSamEndpoint

[`OpenSamEndpoint`](OpenSamEndpoint.md) relaxes the SAMR operation filter. It is not a general switch for all interfaces sharing the port.

### Chromium elevation services

The Chromium elevation template combines the SAM exception with sandboxed service and identity settings. See [`OpenSamEndpoint`](OpenSamEndpoint.md) for the combination. The exception alone does not provide DPAPI compatibility.

## OpenWPADEndpoint

[`OpenWPADEndpoint`](OpenWPADEndpoint.md) asks the service to omit the WPAD message filter during dynamic registration. It is not a proxy or Internet permission.

The normal lookup and registration sequence is:

```text
SbieDll
  |
  v
requests dynamic RPC endpoint resolution
  |
  v
SbieSvc / EpMapperServer
  |
  v
resolves the WPAD service endpoint
  |
  v
registers endpoint + filter with SbieDrv
  |
  v
driver applies the message filter
```

## Fixed and dynamic implementations

The settings have conceptually similar effects but use different implementation paths:

| Setting | Endpoint handling | Effect when enabled |
| --- | --- | --- |
| `OpenLsaEndpoint` | Fixed endpoint filtered directly in SbieDrv | Skips the specialized LSA operation filter |
| `OpenSamEndpoint` | Fixed endpoint filtered directly in SbieDrv | Skips the specialized SAM request filter |
| `OpenWPADEndpoint` | Dynamic endpoint resolved through SbieDll and SbieSvc, then registered with SbieDrv | Requests WPAD registration without its specialized message filter |

## BlockPassword relationship

[`BlockPassword`](BlockPassword.md) controls a separate legacy LSA authentication and password-related filter. Current runtime still consults it, although it was superseded for the modern password-change compatibility case by `OpenSamEndpoint`. It is not an alias for `OpenLsaEndpoint` or `OpenSamEndpoint`. `OpenLsaSSPI` has not been confirmed as a current INI setting.

## SandMan configuration

The controls are under **Sandbox Options > General Options > Isolation**:

| Setting | Current label |
| --- | --- |
| `OpenLsaEndpoint` | Open access to Windows Local Security Authority |
| `OpenSamEndpoint` | Open access to Windows Security Account Manager |
| `OpenWPADEndpoint` | Open access to Proxy Configurations |

The labels are broader than the exact operation-filter behavior described on this page. The controls load unchecked by default, write `y` when enabled, and remove the explicit key when disabled. They are disabled when `NoSecurityIsolation` / Application Compartment behavior is active. This UI state should not be interpreted as a guarantee that every endpoint path is unrestricted in that mode.

These controls are not currently offered by the New Box Wizard.

## Applying changes

The LSA and SAM settings are cached during IPC initialization for a sandboxed process. Restart affected sandboxed processes, or recreate the sandboxed process tree, after changing them.

Configure `OpenWPADEndpoint` before starting affected applications. Restarting the affected sandboxed process tree is recommended after changing it. The dynamic endpoint is resolved and registered separately, and its current caching behavior should not be treated as a guarantee that restarting only one application always rebuilds the global endpoint-filter state.

A SandMan, SbieSvc, or driver restart is not universally required by these settings.

## Failure behavior

LSA and SAM operations selected by their normal specialized filters are denied. If WPAD endpoint resolution or registration fails, the corresponding RPC or binding operation can fail; no unrestricted fallback has been established. Generic IPC policy can also deny communication before endpoint-specific filtering is reached. The observable error depends on the failed layer, so one error code does not describe every case.

## Sandboxie Plus and Classic

Runtime support is implemented in shared Sandboxie components. SandMan provides the controls described above, and compatible manual settings can be consumed by the shared runtime. This does not imply that Sandboxie Control Classic provides equivalent current controls.

## Version history

| Setting | Introduced |
| --- | --- |
| `OpenLsaEndpoint` | Sandboxie Plus 0.5.4 / Classic 5.46.0 |
| `OpenSamEndpoint` | Sandboxie Plus 0.7.0 / Classic 5.48.0 |
| `OpenWPADEndpoint` | Sandboxie Plus 1.15.0 / Classic 5.70.0 |

## Related pages

- [RPC Compatibility](RpcCompatibility.md)
- [Open IPC Path](OpenIpcPath.md)
- [Closed IPC Path](ClosedIpcPath.md)
- [Block Password](BlockPassword.md)
- [Sandboxed Services](SandboxedServices.md)
- [Sandboxie Ini](SandboxieIni.md)
