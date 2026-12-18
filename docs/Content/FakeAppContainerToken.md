# Fake App Container Token

<div id="fakeappcontainertoken"></div>

`FakeAppContainerToken` controls whether a standard sandbox suppresses AppContainer process attributes. It was introduced in 1.8.2 / 5.63.2.

## Syntax

```ini
FakeAppContainerToken=(y|n)
FakeAppContainerToken=<program>,(y|n)
```

Use `y` or `n` for the box, or add a [program name prefix](ProgramNamePrefix.md) to select the sandboxed caller, not the child executable.

## Usage

```ini
[DefaultBox]
FakeAppContainerToken=program.exe,n
```

Since 1.18.8 / 5.73.8, this image-aware setting is evaluated again in the standard-box process-attribute path. Its runtime default is `y`, which suppresses `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` and `PROC_THREAD_ATTRIBUTE_ALL_APPLICATION_PACKAGES_POLICY`. With `n`, Sandboxie forwards them to Windows, allowing native AppContainer process attributes to participate in child creation. Application Compartment always forwards them through this branch and does not consult the setting.

This controls process-creation attributes, not the separate profile-SID hook, `CreateAppContainerToken` substitute, or direct LowBox-token hook. Setting it to `n` does not disable all AppContainer compatibility handling or guarantee that every child runs with a native AppContainer token.

Earlier builds could suppress these attributes without consulting the setting. The 1.18.8 / 5.73.8 release restored the check.

See [AppContainer Token Compatibility](AppContainerTokens.md).
