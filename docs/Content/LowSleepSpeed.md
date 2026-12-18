# Low Sleep Speed

<div id="lowsleepspeed"></div>

`LowSleepSpeed` reduces the logical speed of sandboxed programs by adjusting `SleepEx` delays. It requires [UseChangeSpeed](UseChangeSpeed.md) and was introduced in 1.14.0 / 5.69.0.

## Syntax

```ini
LowSleepSpeed=<integer>
```

Use a small positive decimal integer. Both this factor and [AddSleepSpeed](AddSleepSpeed.md) default to `1`; a literal `0` also falls back to `1`.

Sandboxie does not hook `Sleep` separately. It is affected only if Windows routes it through the intercepted `SleepEx`. Synchronization waits such as `WaitForSingleObject` are not affected.

The requested interval is `milliseconds * LowSleepSpeed / AddSleepSpeed`. Multiplication can overflow in 32 bits, division can truncate to zero, and scaling may change special values such as `INFINITE`.

## Usage

```ini
[DefaultBox]
UseChangeSpeed=y
LowSleepSpeed=2
```

With `AddSleepSpeed` at `1`, a 1000 ms request becomes 2000 ms. Actual elapsed time also depends on scheduling, timer resolution and alertable sleep behavior.

See also: [Process Speed Settings](ProcessSpeedSettings.md).
