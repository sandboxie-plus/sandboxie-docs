# On File Recovery

<div id="onfilerecovery"></div>

`OnFileRecovery` runs configured host-side checker commands before SandMan recovers each file from sandbox storage. It is a setting in [Sandboxie.ini](SandboxieIni.md), introduced in 1.7.0 / 5.62.0. This is a SandMan feature, not a Sandboxie Control Classic trigger.[^1]

## Syntax

`OnFileRecovery=<command line>`

Each entry specifies a checker command, not a boolean switch. Repeat the setting for multiple checkers. Entries may come from the sandbox section, enabled templates, or `[GlobalSettings]`. SandMan expands each command and appends the quoted physical path of the file inside sandbox storage as its final argument.[^2]

## Usage

```ini
[DefaultBox]
OnFileRecovery="C:\Tools\scan.exe" --check --box "%BoxName%"
```

The example requires a user-provided checker that accepts these arguments; `scan.exe` is not a bundled Sandboxie tool. For each file, SandMan invokes it conceptually as:

```text
"C:\Tools\scan.exe" --check --box "DefaultBox" "<physical sandbox file path>"
```

Do not append a file placeholder yourself. SandMan supplies the source file path automatically, not the recovery destination or recovery method. `%BoxName%` supplies the sandbox name when the checker needs it.[^2]

Other useful expansions are `%BoxPath%` (sandbox file root) and `%SbieHome%` (Sandboxie installation directory). See [Expandable Variables](ExpandableVariables.md).[^3]

Quote executable paths and arguments containing spaces. Commands launch directly, without an implicit shell, and inherit SandMan's environment and working directory. Use an explicit interpreter for scripts that require one.[^4]

## Recovery behavior

The checker runs before the file is moved to its host recovery destination, not after recovery completes. This applies to operations using SandMan's recovery engine, including [Quick Recovery](QuickRecovery.md), recovery prompts, and recovery from its file view. It does not guarantee coverage of external drag-and-drop or other paths that bypass that engine.[^2]

Checkers run sequentially for each file. Their results are handled as follows:[^2][^4]

| Result | Effect |
| --- | --- |
| Exit code `0` | Continue to the next checker, then attempt recovery. |
| Nonzero exit code or failure to start | Ask whether to recover the file anyway. |
| **Yes** to that question | Continue to any remaining checkers and, if allowed, recovery. |
| **No** to that question | Skip the remaining checkers and recovery of this file. |

The question offers **Do this for all files!**, which reuses the decision for subsequent checker failures in the current operation. Files already recovered are not rolled back. Passing a checker does not guarantee that the later file move will succeed.[^2]

In the checked 1.19.1 implementation, the checker launcher does not enforce its nominal timeout. A checker that does not finish can therefore stall the recovery operation.[^4]

With no effective `OnFileRecovery` entries, no custom checker from this setting runs. However, an installed **FileChecker** add-on supplies its own checker before the configured commands; removing these entries does not disable that add-on's check.[^2]

## Host-side execution and configuration trust

> [!WARNING]
> Checkers run on the host, outside the originating sandbox, and inspect files from sandbox storage. Use trusted checker programs and review commands in imported configurations, templates, and global settings.

The command inherits SandMan's user and security context, including elevation if SandMan is already elevated; it does not automatically request elevation. The sandbox's restrictions do not contain the checker.[^4]

This is a user-assisted check, not mandatory enforcement or a guarantee that a file is safe. The user can choose to recover a file despite a failed check.

## SandMan interface

Open **Sandbox Options > Advanced Options > Triggers** and select **On File Recovery > Run File Checker**. The list shows **Run Command** for the checker. SandMan accepts a command line and supports multiple entries.[^5]

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

## Related pages

- [SandMan Triggers](SandManTriggers.md): shared configuration and comparisons with other triggers.
- [Quick Recovery](QuickRecovery.md): recovering files from a sandbox.
- [AutoRecover](AutoRecover.md): automatic recovery prompts.
- [OnBoxDelete](OnBoxDelete.md): the separate pre-cleanup trigger.

[^1]: [1.7.0 / 5.62.0 release and OnFileRecovery introduction](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/CHANGELOG.md#L2163-L2166). This release record takes precedence over the older `AddedVersion=1.4.0` catalog value; the paired version does not imply Classic support.
[^2]: [Checker collection and expansion](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandManRecovery.cpp#L109-L122) and [per-file checking and recovery decisions](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandManRecovery.cpp#L167-L259). The same checker collection is also used by the separate file-check operation.
[^3]: [Sandbox command expansion](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp#L327-L349).
[^4]: [Checker process creation, output capture, exit status, and unused timeout parameter](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/QSbieAPI/SbieUtils.cpp#L323-L379).
[^5]: [Trigger loading](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L315-L338), [saving](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L633-L645), and [checker command entry](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Windows/OptionsAdvanced.cpp#L1242-L1249).
