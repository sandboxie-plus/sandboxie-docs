# Exclude From Terminate All

<div id="excludefromterminateall"></div>

`ExcludeFromTerminateAll` excludes a box from SandMan's ordinary global **Terminate All Processes** command.

## Syntax

```ini
ExcludeFromTerminateAll=y|n
```

The default is `n`. SandMan reads this directly from the box at termination time, without template or global fallback.

## Usage

```ini
[DefaultBox]
ExcludeFromTerminateAll=y
```

This does not prevent ordinary per-box termination, leader or linger cleanup, or every other termination route. SandMan exposes the setting under **Sandbox Options > Various Options > Compatibility** as **Exclude this sandbox from being terminated when "Terminate All Processes" is invoked.** The settings catalog lists this option from 1.12.0.

The configured global terminate/panic hotkey has a separate repeated-activation override within its one-second counter window: the first activation performs the normal operation, the second rapid activation intentionally performs no termination, and the third and later rapid activations invoke global termination with exclusions bypassed. This behavior belongs specifically to the hotkey; repeatedly clicking the ordinary menu command is not the same mechanism.

See also: [Program Stop Settings](ProgramStopSettings.md).
