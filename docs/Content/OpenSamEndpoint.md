# Open SAM Endpoint

<div id="opensamendpoint"></div>

`OpenSamEndpoint` relaxes Sandboxie's Security Account Manager (SAM) request filtering for compatibility. Introduced in 0.7.0 / 5.48.0.

## Syntax

```ini
OpenSamEndpoint=(y|n)
```

This box-wide setting defaults to `n` and has no executable selector. The filter was introduced after elevated sandboxed processes could change account or password state. The driver normally filters selected SAMR requests on `\RPC Control\samss lpc`, including account creation and deletion, password changes, group and alias membership, policy changes and other security changes. Since 1.19.2 / 5.74.2, recognized non-SAMR interfaces sharing this endpoint, such as CNG Key Isolation, no longer need the SAM exception for colliding procedure numbers.

## Usage

```ini
[DefaultBox]
OpenSamEndpoint=y
```

This disables the specialized SAM filter for the box. It does not make a closed IPC path reachable or bypass Windows permission checks. Restart affected sandboxed processes after changing the option.

## Chromium elevation services

The current Chromium elevation compatibility template combines settings in this pattern:

```ini
SandboxService=<service>
RunServiceAsSystem=<service>
OpenSamEndpoint=y
```

`SandboxService` places the elevation service in Sandboxie's sandboxed-service model, `RunServiceAsSystem` supplies the required source identity for that service, and `OpenSamEndpoint` removes the SAM filter required by the compatibility flow. `OpenSamEndpoint` alone does not implement DPAPI compatibility or grant access to host credentials. See [Sandboxed Services](SandboxedServices.md).

> [!WARNING]
> This allows requests Sandboxie would otherwise deny. Leave the default in place unless the application needs this exception.

See [System Endpoints](SystemEndpoints.md).
