# Linger Leniency

<div id="lingerleniency"></div>

`LingerLeniency` delays or exempts some processes from automatic linger cleanup. It was introduced in 1.0.7 / 5.55.7.

## Syntax

```ini
LingerLeniency=y|n
```

The default is `y`. SandboxieRpcSs applies the following exceptions:

1. Configured lingerers already active when SandboxieRpcSs initializes are preserved.
2. Configured lingerers explicitly started through the relevant forced or `Start.exe` paths are exempted.
3. Recently started remaining processes receive the current five-second grace check before automatic linger cleanup.

## Usage

```ini
[DefaultBox]
LingerLeniency=n
```

This removes the leniency checks, not the independent [LingerExemptWnds](LingerExemptWnds.md) exemption. Leader-triggered cleanup ignores both. The grace period is not configurable. Restart the box to refresh the initial classification.

## Version history

- **Changed in 1.13.4 / 5.68.4:** `n` also removes the five-second grace check.

See also: [Program Stop Settings](ProgramStopSettings.md).
