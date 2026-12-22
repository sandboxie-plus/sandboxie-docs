# Sandboxie Ini

`Sandboxie.ini` stores sandbox definitions, rules and shared configuration. For most changes in Sandboxie Plus, right-click a sandbox and choose [Sandbox Options](../PlusContent/SandboxOptions.md), or open [Global Settings](../PlusContent/GlobalSettings.md) for settings that apply more broadly.

## Choose the right file

- **Sandboxie.ini** contains sandbox rules, global settings, local templates and per-user sections.
- **Sandboxie-Plus.ini** stores SandMan preferences such as the selected view. In Advanced View, **Options > Edit Sandboxie-Plus.ini** opens this separate file.
- **Templates.ini** supplies predefined templates. For custom rules shared by several sandboxes, see [Template Architecture](TemplateArchitecture.md).

## Edit and reload

1. In SandMan, choose **Options > Edit Sandboxie.ini**. In Vintage View, choose **Configure > Edit Sandboxie.ini**.
2. Keep a backup before editing. Find the section for the sandbox or global setting you intend to change. Preserve the file's encoding and check whether the setting accepts multiple entries.
3. Save the file. After editing it externally, choose **Options > Reload configuration** or, in Vintage View, **Configure > Reload configuration**.
4. Reopen the relevant settings page and check the value. Reloading the configuration does not restart running programs. Some changes apply only to newly started processes.

If a change is rejected, check [Configuration Protection](ConfigurationProtection.md). In [Sandboxie Control](SandboxieControl.md), use [Sandbox Settings](SandboxSettings.md) for one sandbox and [Configure > Reload Configuration](ConfigureMenu.md#reload-configuration) after external edits.

## Location

The driver first tries a custom path configured by its registry `IniPath` value, if present. If that file cannot be opened, it tries `Sandboxie.ini` in the Sandboxie installation directory. If that file is not found, it tries the Windows directory (usually `C:\Windows`). Other installation-directory errors do not necessarily trigger the Windows-directory fallback.

The internal [INI Location](IniLocation.md) query reports the location selected by the driver; it is not itself a configuration setting.

## Structure

A section starts with a name in square brackets and ends at the next section or the end of the file. Lines beginning with `#` are comments. The following example has a global section, two sandboxes and one user section:

```ini
[GlobalSettings]
FileRootPath=C:\Sandbox\%USER%\%SANDBOX%

[DefaultBox]
Enabled=y

[InstallBox]
Enabled=y
FileRootPath=D:\Sandbox\Install

[UserSettings_054A02CE]
SbieCtrl_UserName=tzuk
```

In this example, `DefaultBox` uses the global [FileRootPath](FileRootPath.md). The value in `[InstallBox]` changes the storage path for that sandbox only. The user section name is illustrative, not a name to copy into another installation.

A file can also contain local template sections such as `[Template_Local_ExampleSoft]`. Defining a template and enabling it for a sandbox are separate steps.

## Settings

Use the [All Pages index](AllPages.md) to find a setting's scope, syntax and examples.

### Global Settings:

Place global-only settings in `[GlobalSettings]`. Putting a global-only key in a sandbox section does not make it a per-sandbox option. Some sandbox settings can also be placed in `[GlobalSettings]` to provide a shared default.

### Sandbox Settings:

Each sandbox has its own section, such as `[DefaultBox]`. The [Enabled](Enabled.md) setting determines who can use it. A local value can replace a shared default, as in the example above. For repeatable rules, entries from more than one source may apply together. Check the individual setting before assuming that a local entry replaces the entire list.

- Use a [Program Name Prefix](ProgramNamePrefix.md) only with settings that accept program selectors.
- See [Yes Or No Settings](YesOrNoSettings.md) for switches.
- See [Expandable Variables](ExpandableVariables.md) for placeholders such as `%SANDBOX%`.

### User Settings

Per-user sections can store Sandboxie Control preferences and values that SandMan also uses, such as [hidden popup messages](SbieCtrl_HideMessage.md). They are not a substitute for `Sandboxie-Plus.ini`.

- Normally each account uses a distinct `[UserSettings_XXXXXXXX]` section.
- A new user section can take defaults from `[UserSettings_Default]`.
- If `[UserSettings_Portable]` exists, accounts share that section.

## Automation

Use [SbieIni.exe](SbieIniCommandLine.md) to query or update configuration from a command prompt or script. See also the [command-line sandbox creation example](https://github.com/sandboxie-plus/Sandboxie/issues/278#issuecomment-856207910) and the [archived SbieIni.exe discussion](https://sandboxie-website-archive.github.io/www.sandboxie.com/old-forums/viewtopica6bca6bc.html#p126947).
