# CLSID Trace

<div id="clsidtrace"></div>

`ClsidTrace` adds detailed COM operation records for sandboxed processes. It was introduced in 0.5.3a / 5.45.2.

## Syntax

```ini
ClsidTrace=<nonempty value>
```

The option is off when absent. The DLL tests the first value for nonempty text in a four-character buffer, not for a Boolean or an access filter. Even `n` enables it. Remove the entry to turn it off and check for inherited values.

## Usage

```ini
[DefaultBox]
ClsidTrace=*
```

SandMan writes this value for COM Class tracing. It does not change which COM classes are allowed. Restart affected processes and open Trace Logging before reproducing the operation.

See also: [Sandboxie Trace](SandboxieTrace.md).
