# The Stats Page (soak metrics)

`/stats` shows how the phone has been doing over the last hours: graphs of every metric and a summary on top. It is
meant for checking a long session ("did it stay at 30 fps all afternoon? did the charger keep up? did it get hot?").
It came from W10MDashcam, where it is used for multi-hour soak tests. **It is off by default**: most people only need
the webcam.

![The stats page (example data)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-stats.png)

*The picture shows example data.*

## Switching it on

1. On the phone: **Network > Stats page (/stats)** on. Or on the [[Web Settings Page]]: **Network > Stats page**.
2. Open it:

| From | Address |
|---|---|
| The PC the phone is plugged into | `http://127.0.0.1:8020/stats` |
| Any device on the same Wi-Fi | `http://PHONE-IP:5001/stats` |

The addresses are listed under the switch on the phone and on the settings page. Viewing needs no login. The stats page
needs the **Web page** switch on too (same web server). While it is off, the address answers with a short note saying how
to switch it on.

## How it records

- A sample every **30 s**, only while the switch is on. The page is empty right after you switch it on and fills
  from then.
- The newest **12 hours** are kept (1440 samples); older ones drop off.
- Samples are kept in the app's memory: closing the app (or the phone) starts them over. Switching the page off keeps
  what was recorded but takes no new samples.
- The page refreshes itself every minute. Hover over a graph for the values at that time.
- Sampling is very light (one row every 30 s), but there is no reason to leave it on if you don't look at it.

## What it shows

**Summary tiles:** duration, time streaming (%), frame rate average / minimum, latency average / maximum, stream stops,
app restarts, time with a heat warning, time in heat protection, time the charger fell short, battery minimum / last,
memory last / maximum and the memory trend (MB per hour: a steady climb would mean a leak).

**Graphs:** frame rate, bitrate, latency, viewers, battery, power into or out of the battery, CPU (phone and app), memory,
Wi-Fi bars, and bands for the states (streaming, charging, heat warning, heat protection, safe mode).

## Longer runs: the PC soak monitor

For more than 12 hours, or a record that survives an app restart, run `tools\Soak-Monitor.ps1` on the PC (in the
source code; also from W10MDashcam). It reads `/status` (so it needs the **Web page** switch, not the stats page) every
30 s, writes a CSV file and keeps an HTML report with the same kind of graphs in `tools\soak\`:

```
powershell -ExecutionPolicy Bypass -File tools\Soak-Monitor.ps1                         (over the USB cable)
powershell -ExecutionPolicy Bypass -File tools\Soak-Monitor.ps1 -Phone 192.168.0.50     (over Wi-Fi)
```

Stop it with Ctrl+C; `-Csv <file>` continues an earlier run. See [[Building from Source]] for the other tools.

## The log page

Its neighbour, **Network > Log page (/log)** (off by default), shows the app's log as plain text at
`http://127.0.0.1:8020/log` or `http://PHONE-IP:5001/log`. It keeps the current session and the three before it,
each marked *closed normally*, *CRASHED* or *ended abruptly*, which is what you want after the app closed by itself.
`tools\Get-Phone-Log.cmd` downloads it to the PC. The same log is on the phone under *Details and log*.
