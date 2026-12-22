# Recover Folder

`RecoverFolder` is a repeatable sandbox setting in [Sandboxie Ini](SandboxieIni.md). It identifies recoverable locations for both [Quick Recovery](QuickRecovery.md) and automatic [Immediate Recovery](ImmediateRecovery.md) detection when `AutoRecover=y`. Effective entries can include enabled templates. [Shell Folders](ShellFolders.md) may be specified.

## Syntax

```ini
RecoverFolder=<folder-or-pattern>
```

## Configuration

**Sandboxie Plus:** Open **Sandbox Options > File Options > [File Recovery](../PlusContent/FileRecovery.md)**. Under **Quick Recovery**, click **Add Folder** and select the folder where the sandboxed program saves files. Adding a folder also makes its files eligible for [Immediate Recovery](ImmediateRecovery.md) when enabled. Reopen an existing recovery window to pick up changes made in Sandbox Options. Restart affected sandboxed programs for automatic detection to use the new list.

**Sandboxie Classic:** In [Sandboxie Control](SandboxieControl.md), open [Sandbox Settings > Recovery > Quick Recovery](RecoverySettings.md#quick-recovery).

## Examples

```ini
[DefaultBox]
RecoverFolder=%Personal%
RecoverFolder=C:\Downloads
[InstallBox]
RecoverFolder=D:\Program Files
```

For `DefaultBox`, Quick Recovery scans the user's Documents folder and `C:\Downloads`. For `InstallBox`, it scans `D:\Program Files`.

For a literal directory entry, [Quick Recovery](QuickRecovery.md) scans that folder and its subfolders recursively. Automatic detection instead checks eligible file activity against the configured entries.

Since Sandboxie Plus 1.18.0, entries may contain wildcard patterns using `*`, `?`, and `**`. A wildcard entry filters candidate paths; it does not itself establish an arbitrary recursive Quick Recovery scan root. Matching can consider translated NT, DOS, and network-alias paths. The precise pattern handling differs between the process-side detector and SandMan's Quick Recovery list, so do not treat these symbols as a universal filesystem glob grammar.

See [File Recovery Architecture](RecoveryArchitecture.md) for the two consumers and their different lifecycles.
