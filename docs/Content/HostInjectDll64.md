# Host Inject Dll64

<div id="hostinjectdll64"></div>

`HostInjectDll64` lists DLLs for x64 host-injected processes, not ordinary sandboxed applications.

## Syntax

```ini
HostInjectDll64=\<name>.dll
```

Start the path with a backslash to resolve it relative to the Sandboxie installation. The host loader rejects arbitrary absolute paths, names containing `..` and non-DLL extensions. Repeat the key for additional libraries; duplicates are not automatically removed. There is no implicit library when the list is empty.

## Usage

```ini
[DefaultBox]
HostInjectDll64=\SboxHostDll.dll
```

This entry from the Office compatibility template requests Sandboxie's host helper for a matching x64 target. [HostInjectProcess](HostInjectProcess.md) selects the executable. The process stays outside the sandbox, so use only trusted DLLs. Restart the target to apply changes.

The process architecture, not the operating system alone, selects the list. Sandboxie loads entries in order and can call the optional `InjectDllMain` export. See [SBIE DLL API](SBIEDLLAPI.md).

See [Host Injection](HostInjection.md).
