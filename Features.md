# Features

- Live KPIs: rate, beat error, amplitude, beat rate, tick/tock ratio, jitter, SNR.
- Rolling volume chart with detection threshold.
- Standard timegrapher chart (tick and tock traces).
- KPI trends over 1 min to the whole session.
- Beat rates 14400, 18000, 19800, 21600, 25200, 28800, 36000 bph, auto-detected or fixed.
- Runs in the background as a microphone foreground service.
- Dark and light theme, settings are saved.

## How the KPIs are calculated

| KPI | Method |
| --- | --- |
| Rate | Linear fit of tick times against beat index: `(nominal / measured interval - 1) * 86400` |
| Beat error | Offset between the even and odd beats |
| Amplitude | `lift / (2 sin(pi * t / T))`, `t` = unlock-to-drop time, `T = 7200 / bph` |
| Jitter | Standard deviation around the fit |

Timestamps come from the audio sample counter, not the wall clock.
