# Force Restart

<div id="forcerestart"></div>

`ForceRestart` requests a compatibility restart for selected forced programs before normal execution. The PicoTorrent template has used this option since 0.8.0 / 5.50.0.

## Syntax

```ini
ForceRestart=<image name>
```

Repeat the setting for additional image names. Matching is exact and case-insensitive; wildcards are not supported. No names are selected by default, but templates can supply entries such as `PicoTorrent.exe`. There is no dedicated SandMan list editor.

## Usage

```ini
[DefaultBox]
ForceRestart=program.exe
```

When forced into this sandbox, `program.exe` requests a clean restart during initialization. This is not crash recovery. [ForceRestartAll](ForceRestartAll.md) broadens the selection. The [NoRestartOnPCA](NoRestartOnPCA.md) branch takes precedence.

See also: [Program Stop Settings](ProgramStopSettings.md).
