# Sandbox Service

<div id="sandboxservice"></div>

`SandboxService` routes named services through Sandboxie's sandboxed service model. It was introduced in 0.5.5 / 5.46.4.

## Syntax

```ini
SandboxService=<service-name>
```

Use the Windows service name, not its executable. Matching is exact and case-insensitive. Repeat the key for each service. The list is empty by default; wildcards, negation and executable qualifiers are not supported.

## Usage

```ini
[DefaultBox]
SandboxService=ServiceOne
SandboxService=ServiceTwo
```

The two entries select separate service names. They neither start the services automatically nor move an existing host service. A later start uses the sandboxed service path, which can fail if the service cannot run there. This does not request SYSTEM identity. See [RunServiceAsSystem](RunServiceAsSystem.md) for that separate decision.

See [Sandboxed Services](SandboxedServices.md).
