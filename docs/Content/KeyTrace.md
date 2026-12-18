# Key Trace

<div id="keytrace"></div>

`KeyTrace` adds driver tracing for registry keys in a sandbox.

## Syntax

```ini
KeyTrace=A|D|AD|*
```

The driver scans the first effective value for `A` (allowed or successful) and `D` (denied or failed), ignoring case. Combine letters as `AD` or use `*` for both. `I` has no separate effect here. Without a filter, ordinary monitoring can still show some activity.

## Usage

```ini
[DefaultBox]
KeyTrace=AD
```

This requests records for both successful and failed operations. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
