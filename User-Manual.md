# User Manual

## Quick start

1. Put the phone's microphone (bottom edge) against the case back or movement, or next to a clock, in a quiet room.
2. Open **Live**, grant the microphone permission and tap **Start**.
3. Wait 10-30 s. Rate, beat error and amplitude appear once enough ticks are heard.
4. Tap **Stop** when done. The measurement also runs with the screen off (notification with a Stop action).

## Live

<table>
<tr>
<td width="560">

<img src="images/live.png" alt="Live" width="540">

</td>
<td valign="top">

- **Start / Stop** and the input level bar.
- **Tiles:** Rate (s/day, + gains, - loses), Beat error (ms), Amplitude (deg), Beat rate (nominal and measured bph),
  Tick/tock ratio, Jitter (ms), SNR (dB), analysis window.
- **Volume:** filtered level of the last 10 s in dB. Peaks above the dashed threshold count as ticks.
  No peaks over the line: raise the sensitivity or move the microphone closer.
- **Timegrapher:** one row per balance oscillation, newest at the bottom. Tick is cyan, tock amber.
  Vertical lines = on rate, slope = rate error, offset between the two lines = beat error.

Colours: rate green below 15 s/day; beat error green below 0.4 ms, amber below 1.0 ms, red above.

</td>
</tr>
</table>

## Trends

<table>
<tr>
<td width="560">

<img src="images/trends.png" alt="Trends" width="540">

</td>
<td valign="top">

Rate, beat error and amplitude over time, one point per second. Choose 1 min, 5 min, 30 min or Session.
Each chart shows min, average and max. **Reset session** clears the history.

</td>
</tr>
</table>

## Settings

<table>
<tr>
<td width="560">

<img src="images/settings.png" alt="Settings" width="540">

</td>
<td valign="top">

| Setting | Use |
| --- | --- |
| Beat rate | Auto, or fix it (14400-36000 bph) if auto picks the wrong value |
| Lift angle | From the movement's spec sheet (default 52 deg); drives the amplitude |
| Analysis window | Seconds of ticks used per KPI update (5-30) |
| Sensitivity | Threshold as a multiple of the noise floor (lower = more sensitive) |
| Filter low / high cut | Band that is analysed (default 2-8 kHz); applies on next start |
| Calibration offset | s/day added to the rate to correct the phone's audio clock |
| Keep screen on | Prevents the display from sleeping |

The sun / moon icon in the top bar switches the theme.

</td>
</tr>
</table>

## Calibration

The rate depends on the phone's audio clock, which can be a few s/day off. Measure a watch of known accuracy,
then enter the difference between the reading and the true rate as the calibration offset.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| All tiles show `--` | Too few ticks: move closer, lower the sensitivity, wait longer |
| Beat rate wrong or jumping | Fix the beat rate in Settings |
| Amplitude shows `--` | The two sounds of a beat are not resolvable; try another microphone position |
| Noisy trace | Quieter room, narrower filter band, higher sensitivity |
