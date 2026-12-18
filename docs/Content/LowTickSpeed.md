# Low Tick Speed

<div id="lowtickspeed"></div>

`LowTickSpeed` reduces the logical speed of sandboxed programs by adjusting clock readings. It requires [UseChangeSpeed](UseChangeSpeed.md) and was introduced in 1.14.0 / 5.69.0.

## Syntax

```ini
LowTickSpeed=<integer>
```

Use a small positive decimal integer. Both this factor and [AddTickSpeed](AddTickSpeed.md) default to `1`; a literal `0` also falls back to `1`.

`GetTickCount` scales elapsed time from a reference captured at hook installation. `GetTickCount64` and `QueryPerformanceCounter` scale absolute values. `QueryPerformanceFrequency` is not adjusted.

The usual multiplier is `AddTickSpeed / LowTickSpeed`. `QueryUnbiasedInterruptTime` divides the factors first, truncating `3/2` to `1` and any ratio below one to zero.

## Usage

```ini
[DefaultBox]
UseChangeSpeed=y
LowTickSpeed=2
```

With `AddTickSpeed` at `1`, most affected clocks advance about half as fast, but `QueryUnbiasedInterruptTime` returns zero. Changing factors while running can cause clock discontinuities.

See also: [Process Speed Settings](ProcessSpeedSettings.md).
