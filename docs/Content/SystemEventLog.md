# System Event Log

Open **Event Viewer > Windows Logs > System** in Windows. Look for entries at the time of the problem, including events from **SbieDrv**. Record the event source, time and full message. If Sandboxie could not start, check for [SBIE9234](SBIE9234.md) as well as the error shown by the launcher.

In Sandboxie Plus, select **View > Advanced View**, then use the **Sbie Messages** tab to compare [manager messages](PopupMessageLog.md) with the Windows events.

In [Sandboxie Control](SandboxieControl.md), a flashing exclamation mark can indicate an initialization error. Right-click that icon and choose **Show Errors**. This is a Classic command.

[Log Message Events](LogMessageEvents.md) can forward eligible popup messages to this log. The service skips [SBIE1399](SBIE1399.md), [SBIE2198](SBIE2198.md) and [SBIE2199](SBIE2199.md) before both event logging and [file logging](MessagesFromSandboxie.md#log-messages-to-a-file).

See also: [SBIE Messages](SBIEMessages.md).
