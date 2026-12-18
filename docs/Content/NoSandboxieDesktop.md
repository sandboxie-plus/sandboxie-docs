# No Sandboxie Desktop

<div id="nosandboxiedesktop"></div>

`NoSandboxieDesktop` skips Sandboxie's normal desktop proxy and GUI bootstrap for a box. It was introduced in 0.4.5 / 5.44.1.

## Syntax

```ini
NoSandboxieDesktop=(y|n)
```

This box-wide debugging option defaults to `n` and does not support a program name.

## Usage

```ini
[DefaultBox]
NoSandboxieDesktop=y
```

SbieSvc skips its desktop setup for the process, and SbieDll disables proxy use and skips selected GUI compatibility hooks. This can change GUI behavior and weaken normal desktop isolation. It does not assign a dedicated desktop to the sandbox.

Application Compartment independently skips these paths. [OpenWndStation](OpenWndStation.md) is a different control with its own token and Job Object effects. Restart the affected sandboxed processes after changes.

See [Sandbox Desktop and Window Station](SandboxDesktop.md).
