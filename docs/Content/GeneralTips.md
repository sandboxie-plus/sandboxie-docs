# General Tips

## Check where a program is running

In [SandMan](../PlusContent/SandMan.md), expand the intended sandbox and look for the program beneath it. If a launch switched to a window that was already open, check which process owns that window before working with files.

A [colored border](BorderColor.md) or [sandbox name in the title](BoxNameTitle.md) can help you distinguish windows. Some applications draw their own title bars, so use the process list if the visual indicator is missing.

## Keep files before automatic cleanup

In Sandboxie Plus, check [Auto Delete](AutoDelete.md) before closing the last program in a sandbox. If automatic cleanup is enabled, [recover the documents](../PlusContent/FileRecovery.md) you need and verify them outside the sandbox first.

To clear files manually, right-click the sandbox and choose **Delete Content**. **Remove Sandbox** is a separate command that also removes its definition. See [Sandbox Management](../PlusContent/SandboxManagement.md).

## Understand a temporary pause

[Pause Forcing Programs](ForceDisableSeconds.md) affects whether new launches are automatically directed into a sandbox. It does not move existing programs into or out of a sandbox. Check the target sandbox again after launching an application.

## Sandboxie Classic

**Automatic Delete Sandbox**

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > [Delete](DeleteSettings.md) > [Invocation](DeleteSettings.md#invocation)

![](../Media/DeleteInvocationSettings.png)

*   Setting: Automatically delete contents of sandbox

This setting requests deletion of the sandbox contents when its programs stop. It does not remove the sandbox definition.

* * *

**Highlight Windows of Programs Running Under Sandboxie**

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > [Appearance Settings](AppearanceSettings.md)

![](../Media/AppearanceSettings.png)

*   Setting: Display a border around the window

This setting tells Sandboxie to draw a color border around windows that belong to programs running in this sandbox. The default color is yellow, but you can select a different color for every sandbox.

Alternatively, if you wish to blur the distinction between programs running under the supervision of Sandboxie and those that are not, select the setting "Don't show Sandboxie indicator in the window title."
