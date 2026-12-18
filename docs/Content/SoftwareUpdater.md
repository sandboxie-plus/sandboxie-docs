# Software Updater

<div id="softwareupdater"></div>

`SoftwareUpdater` matches updater launches from sandboxed programs. The shipped updater template was introduced in 1.0.10 / 5.55.10.

## Syntax

```ini
SoftwareUpdater=[<starting-image>,]<updater-path-pattern>
```

The optional selector identifies the program creating the child, not the updater. Omit it to apply the pattern to all launching programs. Matching is case-insensitive. Repeat the entry for additional patterns. The shipped `BlockSoftwareUpdaters` template supplies default entries.

## Usage

```ini
[DefaultBox]
SoftwareUpdater=firefox.exe,*\mozilla firefox\updater.exe
SoftwareUpdater=msedge.exe,*\Microsoft\EdgeUpdate\MicrosoftEdgeUpdate.exe
```

These examples from the shipped template match Firefox and Edge launching their respective updaters. You do not need to duplicate them. Sandboxie tests the supplied application name or, if absent, the command line. A match can block creation only when [`BlockSoftwareUpdaters`](BlockSoftwareUpdaters.md) is enabled and the launching image is eligible.

See [Template Architecture](TemplateArchitecture.md).
