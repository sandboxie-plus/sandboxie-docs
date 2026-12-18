# Terminate Using Service

<div id="terminateusingservice"></div>

`TerminateUsingService` selects the global route for individual process termination requests.

## Syntax

```ini
TerminateUsingService=y|n
```

The default `y` asks the service to cancel the process first. If that attempt fails, the driver schedules termination in the kernel.

## Usage

```ini
[GlobalSettings]
TerminateUsingService=n
```

The driver skips the service attempt for subsequent requests and uses the kernel route directly. This does not guarantee graceful shutdown. [TerminateJobObject](TerminateJobObject.md) is a separate box setting for collective termination. There is no dedicated SandMan control. The settings catalog lists this option from 0.8.5.

See also: [Program Stop Settings](ProgramStopSettings.md).
