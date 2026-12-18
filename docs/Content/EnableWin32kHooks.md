# Enable Win32k Hooks

<div id="enablewin32khooks"></div>

`EnableWin32kHooks` makes Win32k hook support available to eligible processes on Windows build 14393 and later.

## Syntax

```ini
EnableWin32kHooks=(y|n)
```

The global setting controls driver initialization. SbieDll also checks the effective setting for each box. A box entry cannot initialize missing driver support.

## Usage

```ini
[GlobalSettings]
EnableWin32kHooks=y
```

The current runtime default is enabled. The driver initializes Win32k system-call support only on Windows build 14393 or later and when `EnableWin32kHooks` is enabled. This makes the mechanism available; it does not force hooks into every sandboxed process.

Disabling the setting prevents the later per-process Win32k hook path from being installed. Current setting metadata classifies this global control as advanced and experimental.

SandMan exposes it under **Global Settings > Advanced Config > Sandboxie Config** with the label:

> Hook selected Win32k system calls to enable GPU acceleration (required for chrome, firefox and more)

The control is unavailable on Windows builds older than 14393. The UI label describes the compatibility motivation, but global enablement alone does not select every application or guarantee GPU acceleration.

Clearing the checkbox writes `n`; selecting it removes the explicit override. Reloading approval maps does not initialize a missing driver table. If support was disabled at driver startup, the driver must initialize again with the setting enabled.

## Version history

- **Changed in 1.0.4 / 5.55.4:** Global support became enabled by default.

See [Win32k Hooks](Win32kHooks.md).
