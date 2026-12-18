# Allow Force Immersive

<div id="allowforceimmersive"></div>

`AllowForceImmersive` allows a normal force-rule selection to stand when Sandboxie identifies an immersive application. This is a global setting. The settings catalog lists it from 1.16.0 / 5.71.0.

## Syntax

```ini
AllowForceImmersive=y|n
```

The default is `n`. On Windows 8 and later, the driver checks for AppContainer status and also recognizes certain system-parented launches with a `-ServerName:` parameter. By default, it discards a normal force selection for such a launch. For an ordinary launch from an unsandboxed parent, this check does not terminate the process. It can continue outside the selected sandbox unless another policy intervenes.[^1]

## Usage

```ini
[GlobalSettings]
AllowForceImmersive=y
```

There is no dedicated SandMan control for this setting. A matching [Force Folder](ForceFolder.md) or [Force Process](ForceProcess.md) rule can now select a sandbox for an immersive application. Other launch policies still apply. This does not guarantee compatibility with every UWP or AppContainer application.

See also: [Program Forcing Controls](ProgramForcingControls.md).

[^1]: [Driver force selection](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_force.c#L295-L305)
