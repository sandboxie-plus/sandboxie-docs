# Run Services As System

<div id="runservicesassystem"></div>

`RunServicesAsSystem` selects a SYSTEM source token broadly for sandboxed services. It was introduced in 0.5.4 / 5.46.0.

## Syntax

```ini
RunServicesAsSystem=(y|n)
```

The box-wide switch defaults to `n`.

## Usage

```ini
[DefaultBox]
RunServicesAsSystem=y
```

Its default is `n` (disabled). When enabled, the service-start path can select SYSTEM identity broadly for sandboxed services, subject to current special-case logic.

The historical metadata wording that refers to RpcSs and DcomLaunch is not a complete description of current executable behavior. The setting is neither limited to those two names nor an unconditional guarantee that every sandboxed service will use SYSTEM regardless of special cases.

### Selective and broad forms

`RunServiceAsSystem=<name>` targets only named services. `RunServicesAsSystem=y` enables broader SYSTEM-source selection, so services not named by the selective setting can still use the broad path where current logic permits. Adding a selective entry does not cancel the global setting for other services.

The selective form is useful when only particular services require the SYSTEM source identity.

With dropped rights the broad path makes an exception for `CryptSvc`. A named exception or the MSI exemption is evaluated first. SYSTEM here is a source identity, not an unrestricted host process. Restart the affected sandboxed service after changes.

### SandMan control

The broad setting is exposed under **Sandbox Options > Security Options > Advanced Security** with the label:

> Do not start sandboxed services using a system token (recommended)

The checkbox has inverted semantics relative to `RunServicesAsSystem`:

- when selected, the explicit box override is removed, so inherited settings may still apply;
- when cleared, SandMan can write `RunServicesAsSystem=y`.

See [Sandboxed Services](SandboxedServices.md).
