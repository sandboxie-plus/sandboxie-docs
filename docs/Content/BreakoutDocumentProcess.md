# Breakout Document Process

<div id="breakoutdocumentprocess"></div>

`BreakoutDocumentProcess` also checks document breakout rules when a matching sandboxed program starts a process. The settings catalog lists it from 1.15.1. The Windows Explorer template uses this compatibility option because Explorer does not always open documents through `ShellExecuteExW`.

## Syntax

```ini
BreakoutDocumentProcess=y|n
BreakoutDocumentProcess=<program>,(y|n)
```

The default is `n`. The image selector identifies the calling program, not the document viewer. This switch does not define allowed document paths.

## Usage

```ini
[DefaultBox]
BreakoutDocumentProcess=explorer.exe,y
```

This is the entry supplied by the Windows Explorer template. During a subsequent process creation attempt, Sandboxie skips the executable and leading spaces and checks the remaining command line against [BreakoutDocument](BreakoutDocument.md) rules. Extra arguments can affect matching. The setting is not another [BreakoutProcess](BreakoutProcess.md) list.

> [!WARNING]
> A matching document can open through the host Shell outside the original sandbox. Limit document rules to the intended paths and file types. Normally the template entry is sufficient.

See also: [Breakout Execution](BreakoutExecution.md).
