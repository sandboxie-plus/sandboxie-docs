# Auto Recover

`AutoRecover` is a sandbox setting in [Sandboxie Ini](SandboxieIni.md). With `AutoRecover=y`, SbieDll initializes process-side [Immediate Recovery](ImmediateRecovery.md) detection using the effective [RecoverFolder](RecoverFolder.md) and [AutoRecoverIgnore](AutoRecoverIgnore.md) entries. It reports eligible files to the recovery UI; it does not itself move files to the host.

## Syntax

```ini
AutoRecover=(y|n)
```

## Configuration

**Sandboxie Plus:** Open **Sandbox Options > File Options > [File Recovery](../PlusContent/FileRecovery.md)**. Under **Immediate Recovery**, enable the prompt to receive recovery offers. Clear it to stop automatic offers without disabling [Quick Recovery](QuickRecovery.md). Choose the monitored locations under **Quick Recovery** on the same page.

**Sandboxie Classic:** In [Sandboxie Control](SandboxieControl.md), open [Sandbox Settings > Recovery > Immediate Recovery](RecoverySettings.md#immediate-recovery).

## Example

```ini
[DefaultBox]
AutoRecover=y
```

When no effective value is present, the detector's runtime fallback is disabled. Classic new-box defaults explicitly enable it, and the current SandMan new-box wizard offers it enabled by default. [Quick Recovery](QuickRecovery.md) remains available when `AutoRecover=n` because its SandMan scan is separate. Restart affected sandboxed processes after changing automatic detection settings.

See [File Recovery Architecture](RecoveryArchitecture.md) for the complete workflow.
