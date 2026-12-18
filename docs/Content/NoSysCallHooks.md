# No System Call Hooks

<div id="nosyscallhooks"></div>

`NoSysCallHooks` skips low-level syscall-stub setup for new processes in the box. It was introduced in 0.4.5 / 5.44.1.

## Syntax

```ini
NoSysCallHooks=(y|n)
```

## Usage

```ini
[DefaultBox]
NoSysCallHooks=y
```

`NoSysCallHooks` is a box-wide Boolean option, disabled by default. When enabled, Sandboxie skips the low-level syscall-stub initialization for newly started processes in that box. It also skips selected SbieDll secure hooks for `NtOpenProcess`, `NtOpenThread`, and `NtDuplicateObject`, and the related WoW64 syscall fix-up. Application Compartment mode independently skips the low-level path and those selected secure hooks.

This does **not** disable every Sandboxie hook or the rest of process injection. Other SbieDll hooks and independent driver controls still have their own initialization paths. Use this option only for a diagnosed compatibility problem; it is not a way to turn off all API interception while keeping otherwise unchanged sandbox behavior.

Reload the configuration and restart affected programs. Existing hooks and loader state are not rebuilt.

See [Hook and Loader Compatibility](HookAndLoaderCompatibility.md).
