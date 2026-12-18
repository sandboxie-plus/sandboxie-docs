# Host Inject DLL ARM64

<div id="hostinjectdllarm64"></div>

`HostInjectDllARM64` lists DLLs for native ARM64 host-injected processes, not ordinary sandboxed applications. It was introduced in 1.5.0 / 5.60.0.

## Syntax

```ini
HostInjectDllARM64=\<name>.dll
```

Start the path with a backslash to resolve it relative to the Sandboxie installation. The host loader rejects arbitrary absolute paths, names containing `..` and non-DLL extensions. Repeat the key for additional libraries; duplicates are not automatically removed. There is no implicit library when the list is empty.

## Usage

```ini
[DefaultBox]
HostInjectDllARM64=\SboxHostDll.dll
```

This entry from the Office compatibility template requests Sandboxie's host helper for a matching native ARM64 target. [HostInjectProcess](HostInjectProcess.md) selects the executable. The process stays outside the sandbox, so use only trusted DLLs. Restart the target to apply changes.

The process architecture, not the operating system alone, selects the list. This does not imply support for every ARM64EC or CHPE target. Sandboxie loads entries in order and can call the optional `InjectDllMain` export. See [SBIE DLL API](SBIEDLLAPI.md).

See [Host Injection](HostInjection.md).
