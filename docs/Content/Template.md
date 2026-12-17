# Template

`Template` selects a named set of configuration entries for a sandbox or for `[GlobalSettings]`.

## Syntax

```ini
Template=<name>
```

Use the part of the section name after `Template_`, not the display title. Repeat the setting for additional templates. An absent selection does not disable templates supplied through `[DefaultTemplates]` or inherited global settings.

## Usage

```ini
[Template_Local_ExampleSoft]
Tmpl.Title=ExampleSoft
Tmpl.Class=Local
OpenWinClass=ExampleSoft_WindowClass
OpenIpcPath=*\BaseNamedObjects*\ExampleSoft_*

[DefaultBox]
Template=Local_ExampleSoft
```

This adds the window and IPC rules from `[Template_Local_ExampleSoft]` to DefaultBox's effective configuration. For global selection use:

```ini
[GlobalSettings]
Template=Local_ExampleSoft
```

This contributes rules to global configuration instead of writing them into each box. Template metadata beginning with `Tmpl.` is not merged. Direct and inherited entries can coexist; the consuming setting decides which wins. [`TemplateReject`](TemplateReject.md) is not a way to undo this selection.

SandMan lists templates under **Sandbox Options > App Templates**. Restart affected sandboxed processes to pick up settings cached at initialization.

See [Template Architecture](TemplateArchitecture.md).
