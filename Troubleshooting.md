# Troubleshooting

## Quick checks

1. The phone says **STREAMING** and the viewer count goes to 1 when OBS connects.
2. `http://127.0.0.1:8020/settings` opens on the PC. If not, the USB link is down: **unplug and replug the cable**,
   and check *IP over USB* is installed (see [[Installation]]).
3. The app is in front and the phone unlocked (see [[Limitations]]).

## Common problems

| Symptom | Fix |
|---|---|
| Picture blurred (sharp for a second after each start) | The focus was locked at the lens's nearest point. 1.4.5 switches such a saved focus back to automatic when the app opens; otherwise set Focus to Auto under Camera. |
| OBS black / "connecting" | Replug USB. Check the app is streaming and viewers become 1. Toggle the OBS source off and on. Make sure *Input format* is `h264` and *Local File* is unticked. |
| VLC connects but never plays | Add `:demux=h264` under *Show more options > Edit Options*, or run `vlc --demux=h264 tcp://127.0.0.1:8020`. |
| Wi-Fi address doesn't play | *Network > Video over Wi-Fi* must be on. Use the address the phone shows (port 5000 for video, 5001 for pages). The PC and phone must be on the same network. |
| Wi-Fi video stutters | 4K needs about 37 Mbps. Use USB, 1080p or a lower bitrate. |
| Settings page "switched off" | *Network > Web page* is off. Switch it on on the phone (the page can't). |
| Stats or log page "switched off" | Switch on *Network > Stats page* / *Log page* on the phone or the settings page. Stats start empty and fill every 30 s. |
| Can't change settings | Log in, over the USB cable as over Wi-Fi (default **admin / admin**; press **Log in** on the page if the browser doesn't ask). If you forgot the password, set a new one on the phone (*Network > Login*), or save an empty password there to reset it to admin / admin. |
| The new password is refused | Since 1.3 a new password needs 8-64 characters. A shorter one set before keeps working until you change it. |
| "Too many wrong logins - try again in 30 seconds" | 5 wrong logins from one address within a minute lock it out of logging in for 30 seconds. Wait, then log in with the right login. |
| The page answers "Use the phone's address" (403) | Since 1.3 every page needs the phone's address: `127.0.0.1` or `localhost` over USB, the phone's IP address over Wi-Fi, not a host name. |
| A viewer is cut off as soon as it connects ("Too many viewers" in the log) | At most 4 viewers over USB and 4 over Wi-Fi, 2 from one Wi-Fi address. Close viewers you don't need. |
| The page says "Busy, try again" (503) | Too many web requests at once (8 on the video ports, 16 connections on port 5001). Close other tabs or tools polling the phone. |
| Stream stops when the screen locks | Expected; see [[Limitations]]. |
| **SAFE MODE** on the phone | The previous launch closed while starting a stream. This launch uses the standard (MP4) engine and doesn't auto-start; press Start. **Return to normal mode** (on the red notice or the settings page) goes back to the low-latency engine. |
| Engine shows *Safe mode* | The low-latency engine stalled twice, so the app switched to the standard engine by itself. **Return to normal mode** retries. |
| **SELF-CHECK** in the log | The app failed to start twice in a row, so its saved settings were reset to defaults (the login is kept). |
| Battery drains / *Charger insufficient* | A better power source (2 A charger, powered hub or dock) or 1080p. Keep *Screensaver* on. See [[Power and Heat]]. |
| Heat notice | Give the phone air, lower the resolution, and keep *Heat protection* (Power) on. |
| The app closes by itself | Switch on *Network > Log page* and open `http://127.0.0.1:8020/log` (or run `tools\Get-Phone-Log.cmd`): the last three sessions are kept, marked *CRASHED*, *closed normally* or *ended abruptly*. Please include it in an issue. |
| Install fails | See [[Installation]]: dependencies first, the certificate, and developer mode. |
| Install says *same identity but different contents* | The version number is unchanged. Uninstall the app first (this resets its settings); see [[Installation]]. |

## Reporting a problem

Open an issue on [GitHub](https://github.com/ClodeMaxxing/W10MWebCam/issues) with the phone model and OS build, the
resolution and bitrate, USB or Wi-Fi, what you saw, and the log from the log page.
