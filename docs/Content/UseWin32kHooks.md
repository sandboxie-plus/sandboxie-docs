# Use Win32k Hooks

<div id="usewin32khooks"></div>

`UseWin32kHooks` selects sandboxed applications for Win32k hooks when driver support is available. It was introduced in 1.0.11 / 5.55.11.

## Syntax

```ini
UseWin32kHooks=(y|n)
UseWin32kHooks=<program>,(y|n)
```

Use a [program name prefix](ProgramNamePrefix.md) to override the box choice for a matching executable.

## Usage

```ini
[DefaultBox]
UseWin32kHooks=program.exe,y
```

The process setting requires global `EnableWin32kHooks=y`. A value without an executable qualifier can set the behavior for the box, while a qualified entry can target a particular executable.

When no applicable `UseWin32kHooks` value is present, the current default is enabled only for processes Sandboxie classifies with its Google Chrome/Chromium image type. Current templates and application-detection logic can classify other browser or Electron processes into that type. This classification is maintained by the project and should not be treated as a fixed list of applications.

In SandMan, `UseWin32kHooks` is available through the per-process advanced option editor under **Sandbox Options > Advanced Options > Miscellaneous**. Its description notes that global Win32k hook support must be enabled first. It is not a dedicated normal checkbox.

The process must be marked hookable on Windows build 14393 or later. Application Compartment and [NoSysCallHooks](NoSysCallHooks.md) skip this path. Restart the application to apply the new choice.

## Version history

- **Changed in 1.16.6 / 5.71.6:** The default temporarily covered all processes.
- **Changed in 1.16.7 / 5.71.7:** Compatibility problems prompted a return to selective activation.

See [Win32k Hooks](Win32kHooks.md).
