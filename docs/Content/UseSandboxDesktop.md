# Use Sandbox Desktop

<div id="usesandboxdesktop"></div>

`UseSandboxDesktop` is a stored SandMan option for an isolated desktop. Its presence does not establish that the box runs on a separate desktop.

## Syntax

```ini
UseSandboxDesktop=(y|n)
```

> [!NOTE]
> This is the stored format, not a working configuration example. SandMan hides the control and omits its read and write paths in builds without `INSIDER_BUILD`. No corresponding runtime desktop implementation was found in the current upstream source.

With `INSIDER_BUILD`, SandMan reads a box-wide Boolean with fallback `n`. Checking the option writes `y`; clearing it removes the explicit value. The driver's certificate flag description mentions the name but does not implement desktop creation. Do not rely on this value for desktop isolation.

See [Sandbox Desktop and Window Station](SandboxDesktop.md).
