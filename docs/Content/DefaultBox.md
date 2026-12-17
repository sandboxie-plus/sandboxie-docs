# Default Box

Select the sandbox that Start.exe initially uses when no other box is specified. SandMan also reads this global setting when it needs a default selection.[^1]

## Syntax

```ini
DefaultBox=<sandbox name>
```

## Usage

```ini
[GlobalSettings]
DefaultBox=BrowserBox
```

Use the real name of an existing sandbox, not its [alias](BoxAlias.md). Start.exe falls back to the name `DefaultBox` when the entry is missing or empty. An explicit box selection can override this starting choice. This entry does not create a sandbox or force applications into it.

The section `[DefaultBox]` in configuration examples names one particular sandbox. Changing this global entry does not rename that section or move its settings.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/apps/start/start.cpp#L2784-L2788)
