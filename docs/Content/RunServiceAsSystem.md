# Run Service As System

<div id="runserviceassystem"></div>

`RunServiceAsSystem` selects the SYSTEM source token for named sandboxed services. It was introduced in 0.5.4b / 5.46.1.

## Syntax

```ini
RunServiceAsSystem=<service-name>
```

Use the Windows service name, not its executable. Matching is exact and case-insensitive. Repeat the key for each service. The list is empty by default; wildcards, negation and executable qualifiers are not supported.

## Usage

```ini
[DefaultBox]
SandboxService=ServiceName
RunServiceAsSystem=ServiceName
```

The example selects the named service for sandboxed handling and requests SYSTEM as its source identity. `RunServiceAsSystem` alone does not move a host service into the sandbox. The named exception is checked before [RunServicesAsSystem](RunServicesAsSystem.md); it can also affect the service launch checks when rights are dropped. Use only for services that require it. A new service launch is needed to change the source token.

See [Sandboxed Services](SandboxedServices.md).
