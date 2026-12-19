# Shared Templates

Use a shared template in the New Box Wizard to give several sandboxes the same starting settings. Choose **Use as a template** if later edits should affect all linked sandboxes. Choose **Append to the configuration** if each sandbox should keep its own copy.

## Choose a template

Select **Configure advanced options** in the New Box Wizard. On the advanced options page, choose a **Shared template mode**, then use **Shared template selection** to pick one of ten slots.

| Mode | What happens when you create the sandbox |
| --- | --- |
| Disabled | The wizard ignores the shared template, including its removal instructions. |
| Use as a template | After removing any requested defaults, the wizard adds a [Template](../Content/Template.md) entry that links the sandbox to the shared template. |
| Append to the configuration | After removing any requested defaults, the wizard copies eligible settings into the sandbox. Later edits to the shared template do not update the copy. |
| Remove defaults if set | The wizard processes the removal instructions without linking or copying the template. |

The first slot uses `[Template_Local_SharedTemplate]`. The other slots use `[Template_Local_SharedTemplate_1]` through `[Template_Local_SharedTemplate_9]`. The list shows the template's `Tmpl.Title` when available. Hover over a slot to check its section name.

If the selected slot is empty, creating a sandbox with an enabled mode creates a local template with all four wizard instructions turned off. In **Sandbox Options**, open **App Templates** and double-click the shared template to edit it. Uncheck a linked template to detach it. This does not undo settings already copied into the sandbox.

## Control which defaults survive

The wizard processes these instructions before it links or copies the template. Edit the generated lines in place, changing only `n` to `y`. Keep the capitalization, spacing and surrounding lines intact.

| Instruction | Effect when enabled |
| --- | --- |
| `#RemoveDefaultRecovers=y` | Removes the initial `RecoverFolder` entries. |
| `#RemoveDefaultTemplates=y` | Removes the initial `Template` entries. |
| `#RemoveDefaultAll=y` | Removes both sets of entries and other initial sandbox values except `Enabled` and `ConfigLevel`. This can also remove an alias entered earlier in the wizard. |
| `#DisableWizardSettings=y` | Skips the wizard settings normally applied after the template, even in **Remove defaults if set** mode. |

> [!WARNING]
> With `#DisableWizardSettings=y`, the wizard can skip your selected sandbox preset, storage location, network restrictions, automatic deletion and protection options. Check the resulting configuration before running applications. The summary shows your choices, not necessarily the effective settings.

Normally, the wizard applies its remaining choices last. These can restore removed values or replace copied settings. Changing a wizard instruction later does not repeat the creation steps for existing sandboxes.

## Example: replace the default recovery folders

In the first slot, edit the existing removal instruction and add a recovery folder. The relevant part of the template could look like this:

```ini
#RemoveDefaultRecovers=y
RecoverFolder=C:\Work\Exports
```

Create a sandbox with **Use as a template**. Its configuration should contain this link rather than a local copy of the folder:

```ini
Template=Local_SharedTemplate
```

With **Append to the configuration**, look for the `RecoverFolder` entry in the sandbox itself instead. Append mode skips `Enabled`, keys starting with `Tmpl.` or `#`, and keys ending in `Disabled`. It replaces values for yes/no settings and for `BorderColor`, `BoxIcon`, `ConfigLevel` and `CopyLimitKb`, and appends other entries.

Some inherited values may not appear in the sandbox's own options. See [Template Architecture](../Content/TemplateArchitecture.md) for how Sandboxie combines settings.
