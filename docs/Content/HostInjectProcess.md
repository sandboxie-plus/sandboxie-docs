# Host Inject Process

<div id="hostinjectprocess"></div>

`HostInjectProcess` selects a host executable for Sandboxie integration without putting it in a sandbox.

## Syntax

```ini
HostInjectProcess=<image-pattern>
HostInjectProcess=<image-pattern>|<service-name>
```

The pipe is a literal separator. Repeat the entry for additional targets. No target is selected by this list without a matching rule.

## Usage

These are alternative forms, not two entries to combine for the same target:

```ini
HostInjectProcess=program.exe
HostInjectProcess=program.exe|ServiceName
```

The first matches an executable only. The second also identifies a service for restart handling, as in this Office template example:

```ini
[DefaultBox]
HostInjectProcess=OfficeClicktoRun.exe|ClickToRunSvc
```

The shipped Office template names the Click-to-Run executable and its service. The DLLs come from the selected box's architecture-specific list. Restart the target after configuration changes. Use only trusted components: a host-injected process remains outside the sandbox.

The executable portion is matched case-insensitively against the base image name, not a full path. Sandboxie's normal pattern wildcards can be used, and multiple entries can be configured.

The optional value after `|` is the service name used for service lifecycle and restart handling. It is not an alternative process selector and does not participate in the driver's executable match. A service name without an executable pattern is therefore not useful configuration.

Host-injection settings can enter a box's effective configuration through normal configuration and template inheritance. If multiple enabled boxes provide a matching rule, the process is associated with one matching configuration; Sandboxie does not merge host-DLL lists from several boxes. Avoid competing matches in multiple boxes. `GlobalSettings` may participate through normal configuration fallback, but it does not itself become the process's sandbox.

See [Host Injection](HostInjection.md).
