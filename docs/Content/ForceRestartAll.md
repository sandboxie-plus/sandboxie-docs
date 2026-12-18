# Force Restart All

<div id="forcerestartall"></div>

`ForceRestartAll` extends the initialization restart to all eligible forced processes.

## Syntax

```ini
ForceRestartAll=y|n
```

The default `n` leaves the individual [ForceRestart](ForceRestart.md) list active. This is not a restart policy for every application manually launched in the box.

## Usage

```ini
[DefaultBox]
ForceRestartAll=y
```

An eligible forced launch requests a clean restart even if its image is not listed. The [NoRestartOnPCA](NoRestartOnPCA.md) branch still takes precedence.

SandMan exposes **Restart force process before they begin to execute** under **Sandbox Options > Various Options > Compatibility**. The settings catalog lists the switch from 0.8.0; the dedicated UI was added in 1.14.5 / 5.69.5.

See also: [Program Stop Settings](ProgramStopSettings.md).
