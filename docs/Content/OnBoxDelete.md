# On Box Delete

<div id="onboxdelete"></div>

`OnBoxDelete` runs configured host-side commands before SandMan cleans a sandbox's contents. It is a setting in [Sandboxie.ini](SandboxieIni.md), available since 1.0.10 / 5.55.10, and is consumed by Sandboxie Plus's SandMan rather than Sandboxie Control Classic.[^1]

## Syntax

`OnBoxDelete=<command line>`

Each entry specifies one command line. Repeat the setting to run multiple commands. Entries can be configured for an individual sandbox, inherited from enabled templates, or supplied through `[GlobalSettings]`. With no effective entries, there is no delete-trigger command to run.[^2]

## Usage

```ini
[DefaultBox]
OnBoxDelete="C:\Tools\box-audit.exe" --box "%BoxName%" --path "%BoxPath%"
```

This example runs a user-provided audit tool before SandMan cleans `DefaultBox`. The executable must already exist; `box-audit.exe` is an example, not a bundled Sandboxie tool.

Useful configuration expansions include:[^3]

- `%SbieHome%`: the Sandboxie installation directory.
- `%BoxPath%`: the sandbox file root.
- `%BoxName%`: the sandbox name.

Other supported variables use Sandboxie's configuration expansion. See [Expandable Variables](ExpandableVariables.md).

Quote executable paths and path arguments that contain spaces. SandMan launches the command directly, without an implicit shell. To run a batch script, specify the command interpreter explicitly:[^4]

```ini
[DefaultBox]
OnBoxDelete=cmd.exe /c C:\Scripts\before-delete.cmd
```

The command inherits SandMan's environment and current working directory. Use explicit paths instead of assuming that it starts in the Sandboxie installation directory.[^4]

## When it runs

The trigger applies to SandMan's content-cleanup path, including manual **Delete Contents**, [AutoDelete](AutoDelete.md), and silent or queued cleanup. Removing the sandbox definition itself follows a separate path and does not normally invoke it. An image-backed sandbox that is not mounted can also return before trigger execution.[^5]

When AutoDelete follows the last active process exiting, the order is:[^6]

1. SandMan runs `OnBoxTerminate`.
2. Recovery handling may be offered.
3. If cleanup proceeds, SandMan runs `OnBoxDelete`.
4. SandMan performs its snapshot-aware content cleanup.

If recovery is cancelled before cleanup begins, `OnBoxDelete` does not run, even though `OnBoxTerminate` may already have run.

The trigger runs before the resulting snapshot-aware cleanup action. Cleanup may restore a snapshot state rather than remove all stored content; the command is not automatically passed snapshot information. See [Box Snapshots](../PlusContent/BoxSnapshots.md).[^5]

## Completion and failure behavior

In both normal and queued cleanup, SandMan waits for the tracked command process before advancing. Multiple commands are processed sequentially in the effective configuration order. Do not rely on a particular ordering between entries inherited from different templates and global settings.[^2][^5]

Waiting tracks the original process, not every descendant it may start. A script that launches a detached child and exits can therefore finish before that child does. A command that does not exit can delay cleanup.[^4]

A nonzero command exit code is not a cleanup veto: the launcher reports process completion without inspecting that code. Failure to start a command is handled differently in normal and queued cleanup, so it must not be used as a reliable way to prevent deletion. Commands that have already run are not rolled back if cleanup later fails.[^4][^5]

## Host-side execution and configuration trust

> [!WARNING]
> Trigger commands run on the host, outside the sandbox whose contents are being cleaned. Review commands in imported configurations, enabled templates, and global settings before using them.

SandMan launches these commands in its own user and security context, without automatically requesting elevation. If SandMan is already elevated, the command inherits that elevated context. The originating sandbox's restrictions do not contain the host-side command.[^4]

`OnBoxDelete` is management automation, not a security boundary, a secure-erasure guarantee, or a replacement for SandMan's deletion engine. The legacy [DeleteCommand](DeleteCommand.md) setting instead selects the deletion command used by Sandboxie Control Classic and `Start.exe`.

## SandMan interface

Open **Sandbox Options > Advanced Options > Triggers** and use **On Delete Content > Run Command**. SandMan supports multiple command entries and saves them as `OnBoxDelete` settings.[^7]

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

## Related pages

- [SandMan Triggers](SandManTriggers.md): shared trigger configuration and other supported events.
- [Sandbox Removal](SandboxRemoval.md): content cleanup versus removing a sandbox definition.
- [AutoDelete](AutoDelete.md): automatic cleanup after a sandbox closes.
- [DeleteCommand](DeleteCommand.md): the separate legacy deletion mechanism.

[^1]: [Setting metadata](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/Sandboxie/install/SbieSettings.ini#L3819-L3829) and [1.0.10 / 5.55.10 release heading](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L3038). The paired version does not imply Classic supports this SandMan trigger.
[^2]: [Configuration list reader](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L134-L152) and [trigger consumption](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2595-L2656).
[^3]: [Sandbox command expansion](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349).
[^4]: [Host command launcher and process-completion tracking](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L246-L293).
[^5]: [Normal cleanup path](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2566-L2656) and [queued trigger and cleanup jobs](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SbiePlusAPI.cpp#L913-L1003).
[^6]: [Box-closed and AutoDelete handling](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2852-L2896).
[^7]: [Trigger loading](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L620-L645), and [action labels](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1165-L1182).
