# Triggers

In Sandboxie Plus, open **Sandbox Options > Advanced Options > Triggers** to run an action automatically when a sandbox event occurs. Choose the event based on when the action should run and whether it belongs inside or outside the sandbox.

## Start programs inside the sandbox

- **On Box Init:** Use [Auto Exec](../Content/AutoExec.md) for one-time setup, such as importing initial registry settings. Closing and reopening the sandbox does not repeat the setup.
- **On Box Start:** Start a [program](../Content/StartProgram.md) or [service](../Content/StartService.md) each time the sandbox starts. Use this for a helper you need every session.

## Run commands on the host

> [!WARNING]
> The following actions run outside the sandbox with SandMan's privileges. Choose a trusted program on the host, not a program stored in the sandbox.

- **[On Box Terminate](../Content/OnBoxTerminate.md):** Run a command when SandMan detects that the last sandboxed process has ended. Closing one program does not trigger it while another is still running.
- **[On Delete Content](../Content/OnBoxDelete.md):** Run a command before SandMan clears the sandbox contents. Choose this instead of termination if the action is only needed for cleanup.
- **[On File Recovery](../Content/OnFileRecovery.md):** Run a checker for each file before SandMan moves it to the host. SandMan passes the sandboxed file path to the checker.

See [SandMan Triggers](../Content/SandManTriggers.md) for command arguments, execution order and how SandMan handles failures.
