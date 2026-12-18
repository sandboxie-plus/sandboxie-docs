# Drop App Container Token

<div id="dropappcontainertoken"></div>

`DropAppContainerToken` discards an AppContainer token supplied by the caller when creating a child.

## Syntax

```ini
DropAppContainerToken=(y|n)
DropAppContainerToken=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
DropAppContainerToken=browser.exe,n
```

When this setting is effective and the `hToken` supplied to `CreateProcessInternalW` is an AppContainer token, Sandboxie clears that token argument (`hToken = NULL`) and emits **Dropped AppContainer Token** to its trace path. The child is then created without that caller-supplied token argument; no existing token object is rewritten.

The runtime default is `y` in a standard sandbox and `n` in Application Compartment. The setting is image-aware: `browser.exe` in the example selects the sandboxed **caller** making the child-creation request, not the child executable. With `n`, this particular setting does not drop an AppContainer token supplied by `browser.exe`.

In a standard sandbox, the driver normally still applies `Token_ReplacePrimary()` to the child after creation. Dropping a caller-supplied AppContainer token and applying Sandboxie's normal restricted primary token are separate stages.

In Application Compartment, native AppContainer handling is otherwise allowed more directly and the normal restricted-primary-token replacement is bypassed. Explicitly setting `DropAppContainerToken=program.exe,y` can therefore remove a Windows token restriction that would otherwise apply to the child. This reduces token isolation; it does not automatically grant elevation.

## Version history

- **Added in 1.7.2 / 5.62.2:** The original name was `DropAppContainerTokens`.
- **Renamed in 1.8.2 / 5.63.2:** The singular spelling replaced the plural. This release also allowed explicit use in Application Compartment.

See [AppContainer Token Compatibility](AppContainerTokens.md).
