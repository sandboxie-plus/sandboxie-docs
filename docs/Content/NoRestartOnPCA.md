# No Restart On PCA

<div id="norestartonpca"></div>

`NoRestartOnPCA` suppresses the compatibility restart used to leave a Windows Program Compatibility Assistant (PCA) job.

## Syntax

```ini
NoRestartOnPCA=y|n
```

The default is `n`. When a non-AppContainer process has Sandboxie's PCA-job flag, this branch runs before the forced-process restart checks.

## Usage

```ini
[DefaultBox]
NoRestartOnPCA=y
```

This skips the PCA restart without falling through to [ForceRestart](ForceRestart.md) or [ForceRestartAll](ForceRestartAll.md).

SandMan presents the inverted positive option **Restart forced processes that were launched within a PCA (Program Compatibility Assistant) job object** under **Sandbox Options > Various Options > Compatibility**. The checkbox is selected when `NoRestartOnPCA` is absent or `n`; clearing it stores the negative `NoRestartOnPCA=y` setting. SandMan disables this checkbox while `ForceRestartAll` is selected.

## Version history

- **Renamed in 1.11.4 / 5.66.4:** The [spelling correction](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/CHANGELOG.md#L1635-L1639) replaced `NoRestartOnPAC` with `NoRestartOnPCA`. Update older configurations: the current DLL does not read the former name as an alias.
- **Changed in 1.16.7 / 5.71.7:** SandMan added the dedicated checkbox.

See also: [Program Stop Settings](ProgramStopSettings.md).
