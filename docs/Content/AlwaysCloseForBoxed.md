# Always Close For Boxed

Since 0.8.0 / 5.50.0, `AlwaysCloseForBoxed` controls whether an executable loaded from inside the sandbox can benefit from a negated selector on a closed path. The default is `y` outside Application Compartment mode.[^1]

## Syntax

```ini
AlwaysCloseForBoxed=(y|n)
```

## Usage

```ini
[DefaultBox]
AlwaysCloseForBoxed=y
ClosedFilePath=!viewer.exe,C:\Private
```

A host-installed `viewer.exe` is exempt from this particular rule. A copy loaded from inside the sandbox is not. The distinction is where the executable resides, not simply whether it runs sandboxed.

Setting `n` restores normal selector matching. The same treatment applies to negated `ClosedKeyPath` and `ClosedIpcPath` rules. Sandboxie components have a separate exception for negated closed IPC entries. Positive selectors are not turned into blanket restrictions.

[Application Compartment](NoSecurityIsolation.md) mode disables this treatment. See [Resource Access](ResourceAccess.md) and [Dont Open For Boxed](DontOpenForBoxed.md) for the separate rules governing open paths.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_util.c#L463-L501)
