# Software Compatibility

In SandMan, open **Options > Global Settings > App Templates**. Use **App Compatibility** to review suggested settings for installed software. Use **Local Templates** to create and edit your own reusable sets of sandbox options.

## Review compatibility suggestions

1. Open **App Compatibility** and select **Check software compatibility again.** Wait for the check to finish.
2. Review the list. It includes saved choices as well as newly detected software, so an entry does not necessarily mean that the application is still installed. Double-click an entry to inspect its options.
3. Review every partially checked entry before clicking **OK**. These suggestions will be enabled unless you clear them.[^1]

| Checkbox | What happens when you save the list |
| --- | --- |
| Checked | Sandboxie enables the template globally for existing and new sandboxes. |
| Partially checked | SandMan treats the suggestion as accepted and enables it globally. |
| Cleared | SandMan records the template as rejected instead of enabling it globally. |

To reverse a rejection, select the entry again and click **OK**. A [rejection](../Content/TemplateReject.md) records your choice about a template, not a rule that blocks the application from running.

To stop automatic checks, select **In the future, don't check software compatibility** and save. This does not disable templates you already accepted. You can still run a manual check. The **update compatibility templates now** link requests updated template definitions rather than checking which software is installed.

## Create a local template

1. Open **Local Templates** and click **Add Template**. Enter an identifier such as `Office tools`. SandMan replaces spaces with underscores in the section name, so this example creates `Template_Local_Office_tools`.
2. Configure the options you want to reuse in the editor and save them.
3. To review or change the definition later, select it in **Local Templates** and click **Open Template**.

Creating a local template does not enable it globally. Choose it for the sandboxes that need those settings. See [Template Architecture](../Content/TemplateArchitecture.md) for how Sandboxie applies template rules.

[^1]: [How SandMan displays suggestions and saved choices](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2697-L2766) and [how it saves enabled and rejected templates](https://github.com/sandboxie-plus/Sandboxie/blob/8870cfd10028e56d999d3c374aa9907f1bb4fd0d/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2393-L2415).
