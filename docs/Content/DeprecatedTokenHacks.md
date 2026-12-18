# Deprecated Token Hacks

<div id="deprecatedtokenhacks"></div>

`DeprecatedTokenHacks` enables a legacy child-token workaround for Chromium-based callers. It was introduced in 1.8.2 / 5.63.2.

## Syntax

```ini
DeprecatedTokenHacks=(y|n)
DeprecatedTokenHacks=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
DeprecatedTokenHacks=msedge.exe,y
```

The default is `n`. The example opts Edge into the check, not every child into a token change.

`DeprecatedTokenHacks` is still queried for a legacy Chromium/Edge compatibility branch, but only outside Application Compartment mode and when `OriginalToken` is disabled. When enabled, this branch can clear the caller-supplied token for a child process if the calling process is classified as Chrome and the child command line contains `--service-sandbox-type`. It does not control `FakeAppContainerToken` or act as a blanket switch for every historical token workaround.

See [AppContainer Token Compatibility](AppContainerTokens.md).
