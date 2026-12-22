# Immediate Recovery

Immediate Recovery offers to move eligible files out of the sandbox while you work. A prompt means a file is available for recovery, not that it has already been moved.

## Sandboxie Plus

In SandMan, open **Sandbox Options > File Options > File Recovery**. Add the folders you save files in under **Quick Recovery**, then enable the [Immediate Recovery prompt](AutoRecover.md). Restart affected sandboxed programs after changing these settings.

When the recovery window opens, select the files you want to keep, choose **Original location** or **Browse for location** under **Recover target**, and click **Recover**. If you prefer notifications, enable **Show recoverable files as notifications** under **Global Settings > General Config > Notifications**.

If you dismissed a prompt, right-click the sandbox and choose **Recover Files** to look for the file with [Quick Recovery](QuickRecovery.md). If no prompt appeared, check the [recovery folders](RecoverFolder.md) and [exclusions](AutoRecoverIgnore.md). Empty files do not trigger a prompt, and a file may be reported after a program finishes writing rather than at creation. See [File Recovery Architecture](RecoveryArchitecture.md) for details.

## Sandboxie Classic

![](../Media/ImmediateRecoverFavIcon.png)

In the Classic workflow shown above, eligible files appear in the _Immediate Recovery_ window, and further candidates can be collected while it remains open. The upper area shows eligible files, while the lower area lists destination folders.

To recover files, select one or more files in the upper area, then select a folder from the lower area, and click _Recover_. (Use the _CTRL_ and _SHIFT_ keys to select multiple files in the upper area).

The lower area initially offers just the special destinations _Recover to Same Folder_ and _Recover to Any Folder_. These work the same as described in [Quick Recovery](QuickRecovery.md). As you use the _Recover to Any Folder_ command, more destinations will be recorded in the lower area for later use.

*   You can disable this feature by clearing the checkbox _Store selected folders for later use_ in the _Browse For Folder_ dialog box that appears when you invoke the _Recover to Any Folder_ command.

In the Classic window, _Immediate Recovery_ prompting can be temporarily disabled until all sandboxed activity stops by marking _Don't prompt again until all sandboxed programs stop_.

* * *

Go to [Quick Recovery](QuickRecovery.md), [Sandboxie Control](SandboxieControl.md), [Help Topics](HelpTopics.md).
