# Auto Exec

`AutoExec` runs a command inside the sandbox during initial setup. Use it to prepare a new sandbox, not to run a command every time you start a program. Closing all programs and reopening the sandbox does not repeat initialization.

## Syntax

```ini
AutoExec=<command>
```

Add one entry per command in [Sandboxie.ini](SandboxieIni.md). Sandboxie processes the entries in sequence.

## Configuration

In Sandboxie Plus, open **Sandbox Options > Advanced Options > Triggers** and select **On Box Init > Run Command**. The list shows **On Init**. This is different from **On Start**. See [Triggers](../PlusContent/Triggers.md) to compare events.

If **Advanced Options** is hidden, switch to **Advanced View** or hold **Ctrl** while opening **Sandbox Options**.

[Sandboxie Control](SandboxieControl.md) has no corresponding configuration control.

## Usage

```ini
[DefaultBox]
AutoExec=regedit /s C:\DefaultBox.reg
```

This example imports an existing registry file during initialization of `DefaultBox`.

## Why a command does not repeat

Sandboxie records each command under `HKEY_CURRENT_USER\Software\SandboxAutoExec` in the sandboxed registry **before** launching it. A failed command is not automatically retried. Adding a command to an already initialized sandbox does not itself restart initialization.

Clearing the sandbox contents, including its registry, removes this state. The next start initializes the sandbox again. Recover any files you need before clearing the contents.
