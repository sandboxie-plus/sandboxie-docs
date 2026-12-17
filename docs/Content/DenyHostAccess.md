# Deny Host Access

Restrict access from a named host program to processes and threads in this sandbox. Introduced in 1.3.3 / 5.58.3, this setting matches the **host caller**, not the sandboxed target.[^1]

## Syntax

```ini
DenyHostAccess=[<host program or group>,](y|n)
```

## Usage

```ini
[DefaultBox]
DenyHostAccess=monitor.exe,y
DenyHostAccess=audiodg.exe,n
```

The driver restricts the rights requested by `monitor.exe`. In the object-filter path, it can strip rights during handle creation or duplication rather than reject the operation. A successful call may therefore return a handle with no usable access rights. In an ordinary box it checks requests for restricted process or thread rights, not every read-only query. In a [confidential box](ConfidentialBox.md) the check also covers other access requests and defaults to denial. Otherwise the default is `n`. A matching `n` disables this particular denial, not other access checks.

The second line exempts the audio host from this check, as in the **Less Confidential Box** template. A value without a selector supplies the box-wide default. [Program selectors](ProgramNamePrefix.md) support wildcards and groups. A positive match takes precedence over a negated one, then `*`, then the unqualified default. The last matching entry at the same level wins.[^2]

System and Sandboxie components, protected processes and certain system images have exceptions. The program starting the target also has an exception during initialization. [Protect Admin Only](ProtectAdminOnly.md) affects the session leader exception. This is not a rule for hiding windows, files or process names.

[Notify Box Protected](NotifyBoxProtected.md) can report a denial as [SBIE1318](SBIE1318.md).

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/thread.c#L1241-L1297)
[^2]: [Selector precedence](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_util.c#L317-L401)
