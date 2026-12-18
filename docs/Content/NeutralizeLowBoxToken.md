# Neutralize LowBox Token

<div id="neutralizelowboxtoken"></div>

`NeutralizeLowBoxToken` substitutes a duplicate token for a native LowBox token in standard sandboxes. It was introduced in 1.18.8 / 5.73.8.

## Syntax

```ini
NeutralizeLowBoxToken=(y|n)
NeutralizeLowBoxToken=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
NeutralizeLowBoxToken=program.exe,n
```

Sandboxie hooks direct `NtCreateLowBoxToken` calls in standard sandboxes on Windows 8.1 and later. This image-aware setting defaults to `y`: the hook returns a primary-token duplicate of `ExistingTokenHandle` instead of creating the requested native LowBox token with its package SID and capabilities. The supplied token may already be restricted.

With `n`, the hook forwards the original call and its arguments to Windows. Windows access checks and failures still apply. Application Compartment does not install this hook. This setting is separate from `UnRestrictAppContainerToken`, `KeepBroadGroupsInAppContainerToken`, and process-attribute suppression; changing one does not configure the others.

See [AppContainer Token Compatibility](AppContainerTokens.md).
