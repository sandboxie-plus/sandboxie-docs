# Always Show Reminder

<div id="alwaysshowreminder"></div>

`AlwaysShowReminder` changes how often Sandboxie displays the support reminder.

## Syntax

```ini
AlwaysShowReminder=y|n
```

The default is `n`. This global option bypasses the ordinary reminder interval check, not all eligibility checks. SandMan still checks the installation age before reaching this option and handles business use and ARM64 separately. In `Start.exe`, the option also skips the initial 40-day delay in its ordinary reminder schedule.

## Usage

```ini
[GlobalSettings]
AlwaysShowReminder=y
```

Eligible reminder dialogs can appear more often. This does not generate an SBIE message or change launch policy.

See also: [Notification Settings](NotificationSettings.md).
