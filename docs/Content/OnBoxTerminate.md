# On Box Terminate

<div id="onboxterminate"></div>

`OnBoxTerminate` runs configured host-side commands when SandMan observes that a previously active sandbox has no remaining active processes. It is a setting in [Sandboxie.ini](SandboxieIni.md), available since 1.13.1 / 5.68.1. This is a SandMan feature, not a Sandboxie Control Classic trigger.[^1][^2]

## Syntax

`OnBoxTerminate=<command line>`

Each entry specifies one command line. Repeat the setting for multiple commands. Entries may come from the sandbox section, enabled templates, or `[GlobalSettings]`. With no effective entries, no termination-trigger command runs.[^3]

## Usage

```ini
[DefaultBox]
OnBoxTerminate="C:\Tools\box-audit.exe" --closed "%BoxName%"
```

This example runs a user-provided audit tool after `DefaultBox` becomes inactive. The executable must already exist; it is not a bundled Sandboxie tool.

Supported expansions include `%BoxName%` (sandbox name), `%BoxPath%` (sandbox file root), and `%SbieHome%` (Sandboxie installation directory). Other supported variables use Sandboxie's configuration expansion; see [Expandable Variables](ExpandableVariables.md).[^4]

Quote executable paths and arguments containing spaces. Commands launch directly, without an implicit shell. To run a batch script, explicitly invoke an interpreter, for example `OnBoxTerminate=cmd.exe /c C:\Scripts\box-closed.cmd`. The command inherits SandMan's environment and working directory; use explicit paths rather than assuming a particular working directory.[^5]

## When it runs

The normal trigger condition is a transition from one or more active processes to zero. It is not a callback for every process exit and does not itself terminate anything.[^2]

The transition may follow the last process exiting naturally or **Terminate All** once all processes are actually gone. If processes later start in the sandbox and it becomes inactive again, the trigger can run again. [LingerProcess](LingerProcess.md) and [LeaderProcess](LeaderProcess.md) can affect when processes exit, but are not separate trigger conditions.

SandMan runs these commands before checking [NeverDelete](NeverDelete.md) and [AutoDelete](AutoDelete.md). The trigger therefore does not require AutoDelete to be enabled, and NeverDelete does not suppress it. If AutoDelete is eligible, recovery handling follows; if cleanup proceeds, [`OnBoxDelete`](OnBoxDelete.md) then runs before content cleanup.[^3]

As an exception to the normal transition rule, SandMan's startup cleanup option can call the same box-closed handler for a sandbox that already has zero active processes. This can run the trigger even when no last-process exit was just observed. Zero active processes does not mean the sandbox contains no files.[^6]

## Completion and failure behavior

SandMan expands and runs commands sequentially, waiting for each tracked process before advancing. Waiting tracks the original process, not every descendant it may launch. A long-running command can delay subsequent box-close handling.[^3][^5]

A nonzero exit code does not veto AutoDelete: the launcher reports process completion without inspecting that code. If a command cannot be started, the box-closed handler continues. Do not use this trigger as an enforcement condition for cleanup. Commands already executed are not rolled back if a later operation fails.[^3][^5]

## Host-side execution and configuration trust

> [!WARNING]
> Commands run on the host, outside the sandbox that caused the event. Review trigger entries in imported configurations, templates, and global settings before enabling or using them.

Commands inherit SandMan's user and security context. They are not automatically elevated, but inherit elevation if SandMan is already elevated. The originating sandbox's restrictions do not contain the host-side command.[^5]

## SandMan interface

Open **Sandbox Options > Advanced Options > Triggers** and add a **Run Command** entry for **On Box Terminate**. The list shows **On Terminate**. Multiple entries are supported.[^7]

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

## Related pages

- [SandMan Triggers](SandManTriggers.md): shared trigger configuration and other events.
- [OnBoxDelete](OnBoxDelete.md): automation before content cleanup.
- [AutoDelete](AutoDelete.md): automatic cleanup after a sandbox closes.
- [Sandbox Removal](SandboxRemoval.md): content cleanup versus removing a sandbox definition.

[^1]: [1.13.1 / 5.68.1 release and trigger introduction](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L1378-L1382). The paired version does not imply Classic supports this SandMan trigger.
[^2]: [Active-process transition and BoxClosed notification](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieAPI.cpp#L1611-L1627).
[^3]: [Box-closed trigger execution and AutoDelete ordering](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L2852-L2896) and [configuration list reader](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L134-L152).
[^4]: [Sandbox command expansion](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349).
[^5]: [Host command launcher and process tracking](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L246-L293) and [waiting progress handling](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L5138-L5159).
[^6]: [Startup cleanup handling](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L3052-L3063).
[^7]: [Trigger loading](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L633-L645), and [command entry](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1232-L1239).
