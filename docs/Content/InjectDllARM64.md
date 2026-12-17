# Inject DLL ARM64

Load an additional DLL during startup of an eligible sandboxed native ARM64 process. The SbieDll build selects this list, not the operating system alone.[^1]

## Syntax

```ini
InjectDllARM64=<DLL path>
```

## Usage

```ini
[DefaultBox]
InjectDllARM64=C:\Tools\SampleArm64.dll
```

Use a trusted native ARM64 DLL compatible with the process. Repeat the entry for additional libraries. Without an applicable entry, this list adds no DLL. A sandbox, enabled template or global setting can supply entries.

The loader reads paths without variable expansion. It skips values containing `..` or lacking a `.dll` extension. A leading backslash requests a path relative to the Sandboxie installation directory. Use a full path for a library elsewhere.[^2]

See [Inject DLL](InjectDll.md) for load timing, callbacks and path limitations. Emulated x86 uses that setting, while the ARM64EC-specific build for x64 applications uses [Inject DLL 64](InjectDll64.md). The lists are not fallbacks for one another. [Host injection](HostInjection.md) is a different mechanism.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr_init.c#L34-L60)
[^2]: [DLL path handling](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr_init.c#L208-L245)
