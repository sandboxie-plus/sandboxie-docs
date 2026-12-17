# Fake Service Parent

`FakeServiceParent` is a per-box or process-specific Sandboxie setting, available since Sandboxie Plus 1.19.2 / Classic 5.74.2, that reports the host `services.exe` process as the parent of a sandboxed service process.

## Syntax

```ini
FakeServiceParent=[<process>,]y|n
```

Omitting `<process>` applies the setting to the matching sandboxed service processes in the box:

```ini
[DefaultBox]
FakeServiceParent=y
```

The process name is optional and selects the executable to which the rule applies. Set the value to `n` to report the actual launcher parent instead:

```ini
[DefaultBox]
FakeServiceParent=service.exe,n
```

The default is `y` for processes started through a boxed Windows service path.

## Usage

```ini
[DefaultBox]
FakeServiceParent=y
FakeServiceParent=myservice.exe,n
```

The first entry enables the compatibility behavior by default for boxed services. The second entry disables it only for `myservice.exe`, so that process reports its actual launcher parent instead.

Restart the affected sandboxed service after changing the setting. SandMan or the driver does not need to be restarted.

## Effect

Some service runtimes verify that their parent process is `services.exe` to determine whether they were launched by the Service Control Manager. A sandboxed service can otherwise report a launcher process that does not match that runtime check and fail to enter service mode.

When enabled and an executable is identified as a boxed service process, Sandboxie supplies the host `services.exe` PID as the inherited parent PID in supported process and process-list queries.

This behavior is only an identity compatibility report. It does not:

- move a host service into the sandbox;
- start or adopt an existing host service;
- change the sandboxed process token or isolation state;
- make every service runtime that performs this check succeed;
- report a host process as `services.exe` outside the relevant boxed-service path.

Set `FakeServiceParent=n` when an application or diagnostic should see the real launcher parent. Process-specific entries are useful if only particular service executables need the compatibility report.

## Related configuration

- [Sandboxed Services](SandboxedServices.md)
- [Sandboxie Ini](SandboxieIni.md)
- [Run Service As System](SandboxedServices.md#runserviceassystem)
