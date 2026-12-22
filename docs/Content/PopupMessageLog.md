# Popup Message Log

To investigate a Sandboxie message, record the full SBIE number, program name, sandbox name and any error details. Look up the number in [SBIE Messages](SBIEMessages.md). A message can report an expected restriction rather than an application failure.

## Sandboxie Plus

In SandMan, select **View > Advanced View** and open **Sbie Messages** below the sandbox list. Check the entries immediately before the message for context.

[Notification settings](NotificationSettings.md) affect which messages are generated or displayed. [Hiding a popup](SbieCtrl_HideMessage.md) does not change the rule that caused it.

## Sandboxie Classic

[Sandboxie Control](SandboxieControl.md) uses the [Messages From Sandboxie](MessagesFromSandboxie.md) window. It can add follow-up lines with double-click actions, such as [SBIE2221](SBIE2221.md). These are Classic actions, not universal instructions for SandMan.

## If you cannot find a message

Not every record opens a dialog. Some records carry internal process, migration or recovery notifications. Conversely, a launcher can display an error directly without adding it to this log. For service startup errors, also check the [System Event Log](SystemEventLog.md).
