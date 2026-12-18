# Add Sleep Speed

<div id="addsleepspeed"></div>

`AddSleepSpeed` increases the logical speed of sandboxed programs by adjusting `SleepEx` delays. It requires [UseChangeSpeed](UseChangeSpeed.md) and was introduced in 1.14.0 / 5.69.0.

## Syntax

```ini
AddSleepSpeed=<integer>
```

Use a small positive decimal integer. Both this factor and [LowSleepSpeed](LowSleepSpeed.md) default to `1`; a literal `0` also falls back to `1`. Despite the original release note, `AddSleepSpeed=0` does not skip sleep calls in the current implementation.

Sandboxie does not hook `Sleep` separately. It is affected only if Windows routes it through the intercepted `SleepEx`. Synchronization waits such as `WaitForSingleObject` are not affected.

The requested interval is `milliseconds * LowSleepSpeed / AddSleepSpeed`. Multiplication can overflow in 32 bits, division can truncate to zero, and scaling may change special values such as `INFINITE`.

## Usage

```ini
[DefaultBox]
UseChangeSpeed=y
AddSleepSpeed=2
```

With `LowSleepSpeed` at `1`, a 1000 ms request becomes 500 ms. Actual elapsed time also depends on scheduling, timer resolution and alertable sleep behavior.

See also: [Process Speed Settings](ProcessSpeedSettings.md).
