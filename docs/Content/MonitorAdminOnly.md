# Monitor Admin Only

_MonitorAdminOnly_ is a global setting in [Sandboxie Ini](SandboxieIni.md). If specified, [Sandboxie Control](SandboxieControl.md) running under user accounts which are not members of the Administrators group will not be able to invoke the [Resource Access Monitor](ResourceAccessMonitor.md) facility.

In SandMan, **Sandbox Options > Advanced Options > Users** includes **Restrict Resource Access monitor to administrators only**. The example below applies to the global setting. Do not assume that the location of the checkbox establishes a separate monitoring policy for each sandbox.

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

Usage:

```ini
[GlobalSettings]
MonitorAdminOnly=y
```

This setting is designed for use by network administrators.
