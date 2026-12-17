# Box Alias

_BoxAlias_ is a per-sandbox setting in [Sandboxie Ini](SandboxieIni.md) that assigns an alternate display name to a sandbox.

## Syntax

```ini
[MyTestBox]
BoxAlias=Development & Testing
```

Aliases can contain display text and special characters that are not valid in a real sandbox name.

## Display name and sandbox identity

An alias is presentation-only. The real sandbox name remains the INI section name and the sandbox's operational identity. Setting an alias does not rename or change:

* the `Sandboxie.ini` section;
* the sandbox file or registry root identity;
* IPC or other internal sandbox identity;
* the name used by APIs or command-line tools;
* the sandbox name referenced by forcing rules.

Different display surfaces may format names differently. SandMan commonly replaces underscores with spaces when presenting a real sandbox name, while Start.exe and lower-level consumers may show the raw name.

## BoxAliasDisplayMode

[Box Alias Display Mode](BoxAliasDisplayMode.md) chooses the alias, real name or both. The fallback differs between SandMan and Start.exe.

## Global interface setting

Use **Sandbox name display** in Global Settings to choose a display mode. This changes presentation, not the per-box alias.

## Hiding and restoring an alias

In **Rename Sandbox**, select **Hide alias** to save the text in [Box Alias Disabled](BoxAliasDisabled.md) instead of displaying it. Clear the checkbox to restore it, or clear the text to discard it.

## Version history

* _BoxAlias_ metadata lists version 1.14.6.
