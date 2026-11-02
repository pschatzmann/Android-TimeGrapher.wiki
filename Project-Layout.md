# Project Layout

`android/app/src/main/java/com/pschatzmann/timegrapher/`

| Path | Content |
| --- | --- |
| `TimeGrapherEngine.kt` | Capture loop, StateFlows (kpis, ticks, history, volume, config) |
| `TimeGrapherService.kt` | Microphone foreground service |
| `audio/AudioCapture.kt` | AudioRecord wrapper |
| `dsp/TickDetector.kt` | Filter, envelope, adaptive threshold, beat sub-peaks |
| `dsp/KpiCalculator.kt` | Rate, beat error, amplitude, ratio, jitter |
| `ConfigStore.kt` | Settings as JSON in SharedPreferences |
| `ui/` | Live, Trends, Settings, TimegrapherChart, VolumeChart, Theme |

Tests: `android/app/src/test/.../DspTest.kt` (synthetic tick signals).
