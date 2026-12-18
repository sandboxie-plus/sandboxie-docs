# Sbie Trace

<div id="sbietrace"></div>

`SbieTrace` logs selected interactions between SbieDll and other Sandboxie components. It was introduced in 0.9.7 / 5.52.1.

## Syntax

```ini
SbieTrace=y|n
```

The default is `n`. This includes selected driver and service requests, not every internal operation.

## Usage

```ini
[DefaultBox]
SbieTrace=y
```

Look for Debug records in the monitor. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
