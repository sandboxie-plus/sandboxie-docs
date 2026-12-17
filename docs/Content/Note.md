# Note

Save plain-text notes for a sandbox in SandMan. The notes are for the person managing the box and have no effect on sandboxed applications.[^1]

## Syntax

```ini
Note=<line>
Note=_
```

## Usage

```ini
[DefaultBox]
Note=Browser compatibility tests
Note=_
Note=Keep this box until Friday.
```

SandMan displays the two lines with a blank line between them. It saves one entry per line, replacing an empty line with `_`. A literal line containing just `_` is therefore read back as an empty line. Leading empty lines may disappear because SandMan inserts line breaks only after it has accumulated text.

Saving the notes replaces the previous list. Clearing the text removes the entries. With no entries, the notes field is empty.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L534-L544)
