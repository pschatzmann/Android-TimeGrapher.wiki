# User Manual

## Quick start

1. Put the phone's microphone (bottom edge) against the case back or movement, or next to a clock, in a quiet room.
2. Open **Live**, grant the microphone permission and tap **Start** in the top bar.
3. Wait 10-30 s. Rate, beat error and amplitude appear once enough ticks are heard.
4. Tap **Stop** (the same button) when done. The measurement also runs with the screen off (notification with a Stop action).

## Live

<table>
<tr>
<td width="560">

<img src="images/live.png?v=2" alt="Live" width="540">

</td>
<td valign="top">

- **Start / Stop** in the top bar (green while measuring, visible on every tab) and the input level bar below the title.
- **Tiles:** Rate (s/day, + gains, - loses), Beat error (ms), Amplitude (deg), Beat rate (nominal and measured bph),
  Tick/tock ratio, Jitter (ms), SNR (dB), analysis window.
- **Volume:** filtered level of the last 10 s in dB. Peaks above the dashed threshold count as ticks.
  No peaks over the line: lower the sensitivity value or move the microphone closer. The chart and the level bar
  stop when you press Stop.
- **Timegrapher:** one row per balance oscillation, newest at the bottom. Tick is cyan, tock amber.
  Vertical lines = on rate, slope = rate error, offset between the two lines = beat error.

Colours: rate green below 15 s/day; beat error green below 0.4 ms, amber below 1.0 ms, red above.

</td>
</tr>
</table>

Scroll down for the Volume and Timegrapher charts. A steady watch gives two clean vertical lines, tick on the left and
tock on the right:

<img src="images/live-chart.png?v=2" alt="Volume and Timegrapher charts" width="540">

## Trends

<table>
<tr>
<td width="560">

<img src="images/trends.png?v=2" alt="Trends" width="540">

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

<img src="images/settings.png?v=2" alt="Settings" width="540">

</td>
<td valign="top">

| Setting | Use |
| --- | --- |
| Beat rate | Auto, or fix it (14400-36000 bph) if auto picks the wrong value |
| Lift angle | From the movement's spec sheet (default 52 deg); drives the amplitude |
| Analysis window | Seconds of ticks used per KPI update (5-30) |
| Automatic gain control | On: the input level is adjusted automatically (noise-gated, up to +60 dB). Off: set the amplification by hand |
| Live volume chart | Input level and detection threshold, updated while the Settings tab is open, even when stopped |
| Play sound | Plays the filtered, amplified signal through the speaker so you can hear what the detector hears. Use headphones; the speaker feeds back into the microphone otherwise |
| Sound delay | Delay of the played sound (0-2000 ms). Turns feedback into a fading echo, it does not remove it |
| Amplification | Only with AGC off: 0 to +40 dB gain on the filtered signal |
| Sensitivity | Threshold as a multiple of the noise floor (lower = more sensitive). The dashed line in the chart follows it |
| Filter low / high cut | Band that is analysed (default 2-8 kHz); applies on next start |
| Calibration offset | s/day added to the rate to correct the phone's audio clock |
| Keep screen on | Prevents the display from sleeping |

The sun / moon icon in the top bar switches the theme.

Scroll down for the gain controls with the live volume chart:

<img src="images/settings-gain.png?v=2" alt="Gain controls" width="540">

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
