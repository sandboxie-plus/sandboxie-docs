# Disable Mitigation Clearing

`DisableMitigationClearing` is a global Sandboxie setting, available since Sandboxie Plus 1.19.2 / Classic 5.74.2, that prevents the driver from clearing selected process-mitigation fields while starting a sandboxed process.

## Syntax

```ini
[GlobalSettings]
DisableMitigationClearing=y|n
```

The default is `n`, which preserves Sandboxie's normal mitigation-clearing behavior. Set it to `y` to leave dynamic-code, Control Flow Guard (CFG), and signature-level mitigation settings unchanged at process creation.

## Usage

```ini
[GlobalSettings]
DisableMitigationClearing=y
```

This setting is read by the driver when a sandboxed process is created. Restart affected processes after changing it.

It is an administrative fallback for systems where Sandboxie's existing offset-based mitigation clearing is unsuitable or must not be performed, such as when dynamic driver offset data is stale or deliberately disabled. It does not disable primary-token replacement or any other Sandboxie isolation mechanism.

> [!WARNING]
> Leaving process mitigations unchanged can alter application behavior and may expose differences in security policy. Use this setting only for compatibility or diagnostic reasons and test the affected software.

## Effect

With `DisableMitigationClearing=n`:

- the driver may clear dynamic-code restrictions, CFG state, and signature-level checks for a sandboxed process;
- Sandboxie's existing primary-token replacement and box isolation continue to apply.

With `DisableMitigationClearing=y`:

- the driver does not use the mitigation-field offsets to clear dynamic-code, CFG, or signature-level state;
- it does not call `ProcessMitigationPolicy` to turn off dynamic-code policy;
- it still replaces the primary token and performs the remaining process initialization required for sandboxing.

The setting affects only the mitigation-clearing fallback. It does not enable Windows protections that are absent and does not promise identical mitigation behavior across Windows builds or architectures.

## Related configuration

- [Sandboxie Ini](SandboxieIni.md)
- [Token Magic](TokenMagic.md)
- [Isolation Mechanism](IsolationMechanism.md)
