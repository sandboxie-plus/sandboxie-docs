# Sandboxed Services

Sandboxie can intercept and emulate selected Windows Service Control Manager (SCM) operations so that certain services run as processes associated with a sandbox. This is a combination of SbieDll API interception, sandboxed service configuration and state, privileged operations performed by SbieSvc, and access to the real Windows SCM when a host-service operation is required.

It is not a complete clone or full virtualization of the Windows SCM. Sandboxie selectively intercepts and emulates SCM operations, keeps sandboxed-service configuration and state in the sandbox, and uses SbieSvc for privileged operations or communication with the real SCM.

## SandboxService

[SandboxService](SandboxService.md) routes named services through Sandboxie's sandboxed service model. It does not select the service identity.

## What makes a service sandboxed

Sandboxie can classify a service as sandboxed when, among other internal paths:

- it was created within the sandbox and appears in the sandboxed service state;
- its name matches a `SandboxService` entry;
- Sandboxie has built-in handling for that service.

The built-in cases are implementation details and should not be treated as a general list of services supported by `SandboxService`.

## Starting a sandboxed service

When an intercepted `StartService` request targets a service classified as boxed, Sandboxie does not simply ask the host SCM to start the existing host instance. At a high level, the flow is:

```text
sandboxed StartService request
       |
       v
Sandboxie classifies service as boxed
       |
       v
virtual state -> START_PENDING
       |
       v
SbieSvc launches service executable through Sandboxie
       |
       v
service process becomes associated with the box
       |
       v
sandboxed service state -> RUNNING
```

The diagram summarizes Sandboxie's state handling rather than specifying exact Windows SCM timing.

An already running host service is not automatically moved into the sandbox, terminated, or adopted as the sandboxed instance. Whether a service supports a separate sandboxed instance depends on that service. If the service is missing or cannot be started through the sandboxed-service path, the operation fails rather than deliberately falling back to starting the real host service.

## Sandboxed SCM model

SbieDll intercepts service open, create, start, query, and dispatcher paths. Service configuration created inside a sandbox can be stored through virtualized registry state, and Sandboxie maintains synthetic handles or service state where required. SbieSvc performs privileged actions and communicates with the real SCM when an operation is intended for a host service.

This division allows a sandboxed process to use familiar SCM APIs without implying that every SCM behavior is fully virtualized.

## RunServiceAsSystem

[RunServiceAsSystem](RunServiceAsSystem.md) selects the SYSTEM source token for named sandboxed services. It does not change how the service is classified.

## RunServicesAsSystem

[RunServicesAsSystem](RunServicesAsSystem.md) selects a SYSTEM source token broadly for sandboxed services.

### Selective and broad forms

Named entries do not cancel broad selection for other services. Prefer the selective form when only specific services require SYSTEM.

## RunRpcssAsSystem

[RunRpcssAsSystem](RunRpcssAsSystem.md) starts the sandbox-associated RpcSs process from a SYSTEM source token.

### Application Compartment and OriginalToken

In either mode, `MsiInstallerExemptions=y` or `RunServicesAsSystem=y` also selects the SYSTEM source for RpcSs. This is not a separate DcomLaunch rule.

### SandMan control

See [the RpcSs checkbox](RunRpcssAsSystem.md#sandman-control) for its automatic disablement in Application Compartment.

## What "as SYSTEM" means

For this service-start path, Sandboxie obtains a source token from SbieSvc, which runs as LocalSystem, duplicates a primary token, adjusts its session, and uses it to launch the sandboxed service process. Sandboxie also applies its service-side privilege stripping by default where applicable.

"Run as SYSTEM" therefore describes the source identity used to start the sandboxed service. It does not mean an unrestricted LocalSystem process running outside the sandbox.

In a normal isolation box:

- the process remains associated with the sandbox;
- the normal Sandboxie token and isolation pipeline can still apply;
- file, registry, IPC, and other isolation mechanisms remain separate.

`NoSecurityIsolation` / Application Compartment changes later token and isolation behavior, so the settings on this page do not guarantee one identical final token under every box mode.

## Related special cases

[Msi Installer Exemptions](MsiInstallerExemptions.md) can alter MSIServer handling, and CryptSvc has current special-case behavior. These mechanisms are related to service identity but are not general replacements for the settings documented here.

## Chromium elevation template

The current `Chromium_Elevation` template uses this pattern:

```ini
OpenSamEndpoint=y

SandboxService=MicrosoftEdgeElevationService
RunServiceAsSystem=MicrosoftEdgeElevationService

SandboxService=MicrosoftEdgeDevElevationService
RunServiceAsSystem=MicrosoftEdgeDevElevationService

SandboxService=MicrosoftCopilotElevationService
RunServiceAsSystem=MicrosoftCopilotElevationService

SandboxService=GoogleChromeElevationService
RunServiceAsSystem=GoogleChromeElevationService

SandboxService=GoogleChromeDevElevationService
RunServiceAsSystem=GoogleChromeDevElevationService

SandboxService=BraveElevationService
RunServiceAsSystem=BraveElevationService
```

The template supplies three separate parts of the compatibility flow:

`SandboxService`
: Routes the named elevation service through Sandboxie's sandboxed-service model.

`RunServiceAsSystem`
: Uses the SYSTEM source identity only for that named elevation service.

`OpenSamEndpoint`
: Removes the SAM message filter required by this compatibility flow. See [System Endpoints](SystemEndpoints.md).

The template moved from broad `RunServicesAsSystem=y` behavior to selective `RunServiceAsSystem=...` entries. This limits SYSTEM-source selection to the named elevation services instead of applying the broad setting to other sandboxed services.

The template is maintained by Sandboxie and normally does not need to be copied manually.

## DPAPI relationship

Sandboxie has separate DPAPI compatibility and proxy handling. Recent Chromium elevation work adjusted the identity used for DPAPI scenarios involving services running as SYSTEM.

`OpenSamEndpoint` does not implement DPAPI and does not decrypt credentials. Compatibility still depends on the effective Windows identity, Windows DPAPI rules, Chromium behavior and policy, app-bound encryption or related mechanisms, and the availability and configuration of the elevation service. The settings on this page do not guarantee access to host credentials.

## Failure behavior

The sandboxed-service path has no general fallback that starts the real host service after a boxed launch fails:

- a nonexistent or unavailable service fails to start;
- driver services and unsupported non-Win32 service types are rejected by the boxed-service path;
- an already running host instance is not automatically adopted;
- failure to obtain or duplicate the SYSTEM source token, or to create the sandboxed process, causes the service start to fail;
- no intentional fallback to a different, less-restricted host token was identified.

The exact Windows error can depend on the point of failure.

## Applying changes

`SandboxService` is evaluated during service classification and start operations. A new value can affect later starts, but it does not move an already running service instance.

`RunServiceAsSystem` and `RunServicesAsSystem` are relevant when the service process is started. Changing either setting does not retroactively replace an already assigned service token.

Restart the affected sandboxed service or process after changing service identity settings. Recreate the sandboxed process tree when a clean configuration test is required. A SandMan, SbieSvc, or driver restart is not normally required.

## SandMan configuration

The [broad service checkbox](RunServicesAsSystem.md#sandman-control) uses inverted wording. `SandboxService` and `RunServiceAsSystem` have no dedicated current SandMan controls; they are manual or template settings. The New Box Wizard does not expose these controls.

## Sandboxie Plus and Classic

The runtime is implemented in shared Sandboxie components. SandMan provides the current `RunServicesAsSystem` control, while `SandboxService` and `RunServiceAsSystem` remain manual or template settings. This does not imply equivalent current controls in Sandboxie Control Classic.

## Version history

| Setting or change | Introduced |
| --- | --- |
| `RunServicesAsSystem` | Sandboxie Plus 0.5.4 / Classic 5.46.0 |
| `RunServiceAsSystem` | Sandboxie Plus 0.5.4b / Classic 5.46.1 |
| `SandboxService` | Sandboxie Plus 0.5.5 / Classic 5.46.4 |
| `RunRpcssAsSystem` | 0.9.7 / 5.52.1 |
| Chromium elevation and DPAPI compatibility work | Sandboxie Plus 1.18.0 / Classic 5.73.0 era |
| Selective Chromium elevation template | Sandboxie Plus 1.18.1 / Classic 5.73.1 |

These service settings predate their current Chromium elevation use.

## Related pages

- [RPC Compatibility](RpcCompatibility.md)
- [System Endpoints](SystemEndpoints.md)
- [Service Programs](ServicePrograms.md)
- [Start Service](StartService.md) — a lifecycle/startup setting, not an equivalent of `SandboxService`
- [Msi Installer Exemptions](MsiInstallerExemptions.md)
- [Sandboxie Ini](SandboxieIni.md)
