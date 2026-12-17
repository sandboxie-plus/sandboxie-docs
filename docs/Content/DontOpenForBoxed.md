# Dont Open For Boxed

Since 1.0.0 / 5.55.0, `DontOpenForBoxed` controls whether ordinary `OpenFilePath` and `OpenKeyPath` rules apply to executables loaded from inside the sandbox. The default is `y` outside Application Compartment mode.[^1]

## Syntax

```ini
DontOpenForBoxed=(y|n)
```

## Usage

```ini
[DefaultBox]
DontOpenForBoxed=y
OpenFilePath=viewer.exe,C:\Shared
```

A host-installed viewer running sandboxed can use this rule. A viewer loaded from inside the sandbox cannot use it, even if its name matches. This does not itself close the path: the remaining [resource access rules](ResourceAccess.md) still apply.

> [!WARNING]
> `n` lets matching executables from inside the sandbox use these direct-access rules too. Changes made through an open path can affect host data.

[Application Compartment](NoSecurityIsolation.md) mode turns off this exclusion. `OpenPipePath` and `OpenConfPath` are not subject to it. For negated closed rules, see [Always Close For Boxed](AlwaysCloseForBoxed.md).

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process.c#L798-L811)
