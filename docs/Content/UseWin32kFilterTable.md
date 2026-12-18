# Use Win32k Filter Table

<div id="usewin32kfiltertable"></div>

`UseWin32kFilterTable` controls experimental handling of processes that Windows already reports as Win32k-filtered. It was introduced in 1.16.5 / 5.71.5.

## Syntax

```ini
UseWin32kFilterTable=(y|n)
```

Both lookups default to `n`. Neither supports an executable selector.

## Usage

```ini
[GlobalSettings]
UseWin32kFilterTable=n
```

The default `n` leaves this experimental path off. On 64-bit builds a global `y` requests the Windows filter service table during driver initialization. The process check also reads the effective box value, but only if Windows reports the filter active. A box value alone cannot supply the global table.

The table must be available and readable. This setting does not turn on Windows filtering for an arbitrary process and is not a general GPU compatibility switch.

See [Win32k Hooks](Win32kHooks.md).
