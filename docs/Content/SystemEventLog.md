# System Event Log

The System Event Log is a Windows component that collects informational and error messages issued by Windows itself and other third-party software. Sandboxie issues some messages to the System Event Log. The messages are listed with a Source value of SbieDrv. To access the log and view messages, use the Event Viewer tool:

Windows Start Menu > Control Panel > Administrative Tools > Event Viewer

For more information about the System Event Log, see [Event Viewer in Wikipedia](https://en.wikipedia.org/wiki/Event_Viewer).

If any Sandboxie messages are issued due to an error which prevents successful initialization, [Sandboxie Control](SandboxieControl.md) will display a flashing exclamation mark icon. Right-click the flashing icon and select _Show Errors_ to view any related messages.

[Log Message Events](LogMessageEvents.md) can forward eligible popup messages to this log. The service skips [SBIE1399](SBIE1399.md), [SBIE2198](SBIE2198.md) and [SBIE2199](SBIE2199.md) before both event logging and [file logging](MessagesFromSandboxie.md#log-messages-to-a-file).

For a service startup failure reported directly to Windows, see [SBIE9234](SBIE9234.md).

See also: [SBIE Messages](SBIEMessages.md).
