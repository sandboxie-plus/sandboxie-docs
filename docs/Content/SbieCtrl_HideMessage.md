# SbieCtrl_HideMessage

`SbieCtrl_HideMessage` hides selected [SBIE message](SBIEMessages.md) popups. It does not prevent the underlying event or disable message generation. Despite its name, SandMan also reads this setting.

## Syntax

```ini
SbieCtrl_HideMessage=<number>[,<detail-pattern>]
SbieCtrl_HideMessage=*
```

SandMan reads entries from both the global and current user's sections of [Sandboxie.ini](SandboxieIni.md). A number alone hides popups for that message regardless of detail. A single `*` in place of the number hides all message popups handled by this filter.

## Configuration

**Sandboxie Plus:** Open **Global Settings > General Config > Notifications > SBIE Messages** and choose **Add Entry**. The list edits the current user's entries. Removing a user entry does not remove a matching global rule.

**Sandboxie Classic:** See the [Messages From Sandboxie](MessagesFromSandboxie.md) window in [Sandboxie Control](SandboxieControl.md).

## Usage

```ini
[UserSettings_054A02CE]
SbieCtrl_HideMessage=1101
SbieCtrl_HideMessage=1102,Example Message
```

The section name is an example. The first entry hides all popups for message 1101. The second hides message 1102 only when its detail begins with `Example Message`.

SandMan matches the pattern against the beginning of the message detail, not the complete formatted message. Matching is case-sensitive. Use `*` for zero or more characters and `?` for one character. For example, `*Example` also matches a detail containing `Example` after other text.
