# No Add Process To Job

<div id="noaddprocesstojob"></div>

`NoAddProcessToJob` keeps sandboxed processes out of Sandboxie's root Job Object. It was introduced in 0.3.5 / 5.42.1.

## Syntax

```ini
NoAddProcessToJob=y|n
```

This box-wide switch defaults to `n`. To support nested Jobs without losing root Job limits, consider [AllowBoxedJobs](AllowBoxedJobs.md) first.

## Usage

```ini
[DefaultBox]
NoAddProcessToJob=y
```

After restart, affected sandboxed processes are not assigned to Sandboxie's root Job Object. Consequently:

- the root Job's GUI restrictions do not apply to those processes;
- [Process Memory Limit](ProcessMemoryLimit.md), [Total Memory Limit](TotalMemoryLimit.md), [Process Number Limit](ProcessNumberLimit.md), and [CPU Rate Limit](CpuRateLimit.md) do not apply through that root Job;
- collective termination through the root Job is not available as the normal mechanism;
- sandboxed applications can use their own Job Objects without those Jobs being nested beneath Sandboxie's root Job.

This setting does not disable Sandboxie. File-system, registry, IPC, network, token, GUI, and other independent restrictions remain governed by their own settings and implementation.

## Version history

- **Changed in 0.5.5 / 5.46.4:** Chrome and related applications gained fuller use of the Job system with this option enabled.

See also: [Job Objects](JobObjects.md).
