# Program Stop Settings

Sandboxie provides several independent settings for deciding when remaining sandboxed processes should be stopped, restarting processes for compatibility during initialization, and choosing how termination requests are handled. The leader and linger classifications are evaluated inside the sandbox by SandboxieRpcSs; SandMan and Sandboxie Control provide configuration interfaces but do not perform that runtime classification themselves.

## Leader cleanup

[LeaderProcess](LeaderProcess.md) identifies one or more primary executable images. Configured leaders must first have been observed running. After that, Sandboxie requests termination of the remaining processes when none of the configured leader images remains.

Multiple entries behave collectively. If `browser.exe` and `viewer.exe` have both been configured and observed, `browser.exe` exiting does not trigger cleanup while `viewer.exe` is still running. Leader-triggered cleanup bypasses the linger-specific leniency, recent-process grace, and visible-window checks.

```ini
[DefaultBox]
LeaderProcess=browser.exe
LeaderProcess=viewer.exe
```

Names are matched exactly and case-insensitively. The current consumer does not interpret wildcards.

## Linger cleanup

[LingerProcess](LingerProcess.md) identifies helper or background executables that can be cleanup candidates once no ordinary non-lingering process remains. A matching process is not terminated merely because it started or because its name appears in the list. Cleanup is considered only when all remaining relevant processes are classified as lingerers and no applicable exemption prevents it. Sandboxie also treats some of its own helper processes as lingerers internally.

```ini
[DefaultBox]
LingerProcess=helper.exe
LingerProcess=updater.exe
```

Names are matched exactly and case-insensitively; wildcards are not supported by the current consumer.

### LingerLeniency

[LingerLeniency](LingerLeniency.md) delays or exempts some processes from automatic linger cleanup.

### Visible-window exemption

[LingerExemptWnds](LingerExemptWnds.md) defaults to `y`. While automatic linger cleanup is otherwise eligible, it preserves the remaining cleanup candidates if a remaining sandbox process has a visible top-level window. Setting it to `n` removes that exemption. It does not classify a process as a lingerer or initiate termination by itself.

## Process-initialization restart settings

These settings concern compatibility restarts during process initialization. For non-AppContainer processes in a PCA job, the PCA branch wins even when its restart is suppressed. These settings are not a crash-recovery service and do not relaunch an application after it later exits normally.

### ForceRestart

[ForceRestart](ForceRestart.md) requests a compatibility restart for selected forced programs before normal execution.

### ForceRestartAll

[ForceRestartAll](ForceRestartAll.md) extends the initialization restart to all eligible forced processes.

### NoRestartOnPCA

[NoRestartOnPCA](NoRestartOnPCA.md) suppresses the compatibility restart used to leave a Windows Program Compatibility Assistant (PCA) job.

## Global Terminate All exclusion

[ExcludeFromTerminateAll](ExcludeFromTerminateAll.md) excludes a box from SandMan's ordinary global **Terminate All Processes** command.

## Termination route

[TerminateUsingService](TerminateUsingService.md) selects the global route for individual process termination requests.

## When cleanup makes the sandbox empty

Leader or linger cleanup can indirectly lead to an `OnBoxTerminate` event by making the sandbox empty; neither setting directly executes the trigger. Once SandMan observes the normal transition to an empty box, the documented lifecycle can include `OnBoxTerminate`, recovery or [Auto Delete](AutoDelete.md) handling, and `OnBoxDelete` before cleanup where applicable. See [SandMan Triggers](SandManTriggers.md) for the detailed ordering.

## Sandboxie Plus interface

Open **Sandbox Options > Program Control > Stop Behaviour**. If the program pages are separate, open **Sandbox Options > Stop Behaviour** directly.

In Sandboxie Plus 1.19.2 and later:

* The combined list shows both `LeaderProcess` and `LingerProcess` entries. Select **Add Program**, then **Leader Program** or **Lingering Program** to add an entry. To change a local entry's role, edit its **Type**.
* Under **Lingering cleanup options** below the list, use **Use linger leniency** and **Delay cleanup while a sandboxed program has a visible window**. Neither option prevents Sandboxie from terminating the remaining programs when the last running leader exits.

In older versions with the split layout, use **Leader Programs** and **Lingering Programs** for the separate lists and **Stop Options** for the cleanup checkboxes.

The restart and global-termination exclusion controls described above are under **Sandbox Options > Various Options > Compatibility**.

## Sandboxie Control Classic

Sandboxie Control retains its historical **Program Stop** pages:

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > Program Stop

![](../Media/ProgramStopSettings.png)

### Lingering Programs

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > Program Stop > Lingering Programs

![](../Media/LingeringProgramsSettings.png)

This page configures [LingerProcess](LingerProcess.md). The [Program Settings](ProgramSettings.md#linger) window also provides the historical per-program shortcut.

### Leader Programs

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > Program Stop > Leader Programs

![](../Media/LeaderProgramsSettings.png)

This page configures [LeaderProcess](LeaderProcess.md). The [Program Settings](ProgramSettings.md#leader) window also provides the historical per-program shortcut.

The shared runtime can consume compatible manual INI settings, but Sandboxie Control Classic should not be assumed to provide dedicated controls for every newer lifecycle option exposed by SandMan.

## Applying changes

The `LeaderProcess` and `LingerProcess` lists are loaded when SandboxieRpcSs initializes. `LingerLeniency` is read both at initialization and during later cleanup checks, while `LingerExemptWnds` is read during cleanup evaluation. Restart or recreate the affected sandbox process tree after changing leader, linger, leniency, or restart policy for predictable behavior.

`ForceRestart`, `ForceRestartAll`, and `NoRestartOnPCA` are read during process initialization. `ExcludeFromTerminateAll` is read when SandMan performs global termination, and `TerminateUsingService` is read for each relevant driver termination request. A service or driver restart is not normally required merely because these settings changed.

For the separate Explorer window monitor, see [No Auto Exit Explorer](NoAutoExitExplorer.md).
