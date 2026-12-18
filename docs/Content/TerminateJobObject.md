# Terminate Job Object

<div id="terminatejobobject"></div>

`TerminateJobObject` asks the service to terminate the sandbox's root Job before stopping remaining processes individually. It was introduced in 1.15.4 / 5.70.4.

## Syntax

```ini
TerminateJobObject=y|n
```

The default is `n`, which uses individual termination. This manual box option has no dedicated SandMan control.

## Usage

```ini
[DefaultBox]
TerminateJobObject=y
```

An eligible host-side **Terminate All** request first attempts Job termination. The service still enumerates and terminates remaining processes afterward. A request from a sandboxed caller such as SandboxieRpcSs skips the Job attempt.

This requires a usable root Job. The service skips the option with [NoAddProcessToJob](NoAddProcessToJob.md) or [NoSecurityIsolation](NoSecurityIsolation.md) enabled. [TerminateUsingService](TerminateUsingService.md) controls a separate per-process route.

See also: [Job Objects](JobObjects.md).
