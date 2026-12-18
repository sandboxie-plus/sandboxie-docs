# Add Timer Speed

<div id="addtimerspeed"></div>

`AddTimerSpeed` increases the logical speed of sandboxed programs by adjusting GUI and multimedia timing. It requires [UseChangeSpeed](UseChangeSpeed.md) and was introduced in 1.14.0 / 5.69.0.

## Syntax

```ini
AddTimerSpeed=<integer>
```

Use a small positive decimal integer. Both this factor and [LowTimerSpeed](LowTimerSpeed.md) default to `1`; a literal `0` also falls back to `1`.

`SetTimer` and `timeSetEvent` scale requested intervals. `timeGetTime` scales a clock relative to its own initial reference, not the `GetTickCount` reference. Timer hooks require GUI initialization and are skipped in Application Compartment or with `NoSandboxieDesktop=y`.

Intervals use `LowTimerSpeed / AddTimerSpeed`, while the clock uses the reciprocal. Intervals are calculated with 64-bit intermediates but can still wrap when narrowed.

## Usage

```ini
[DefaultBox]
UseChangeSpeed=y
AddTimerSpeed=2
```

With `LowTimerSpeed` at `1`, requested intervals are roughly halved and `timeGetTime` advances twice as fast. Windows timer limits, resolution, message processing and scheduling still affect delivery. Changing factors does not reprogram existing timers.

See also: [Process Speed Settings](ProcessSpeedSettings.md).
