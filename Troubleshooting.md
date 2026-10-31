# Troubleshooting

## Quick checks

1. The phone says **STREAMING** and the viewer count goes to 1 when OBS connects.
2. `http://127.0.0.1:8020/settings` opens on the PC. If not, the USB link is down: **unplug and replug the cable**,
   and check *IP over USB* is installed (see [[Installation]]).
3. The app is in front and the phone unlocked (see [[Limitations]]).

## Common problems

| Symptom | Fix |
|---|---|
| OBS black / "connecting" | Replug USB. Check the app is streaming and viewers become 1. Toggle the OBS source off and on. Make sure *Input format* is `h264` and *Local File* is unticked. |
| VLC connects but never plays | Add `:demux=h264` under *Show more options > Edit Options*, or run `vlc --demux=h264 tcp://127.0.0.1:8020`. |
| Wi-Fi address doesn't play | *Network > Video over Wi-Fi* must be on. Use the address the phone shows (port 5000 for video, 5001 for pages). The PC and phone must be on the same network. |
| Wi-Fi video stutters | 4K needs about 37 Mbps. Use USB, 1080p or a lower bitrate. |
| Settings page "switched off" | *Network > Web page* is off. Switch it on on the phone (the page can't). |
| Stats or log page "switched off" | Switch on *Network > Stats page* / *Log page* on the phone or the settings page. Stats start empty and fill every 30 s. |
| Can't change settings | Log in, over the USB cable as over Wi-Fi (default **admin / admin**; press **Log in** on the page if the browser doesn't ask). If you forgot the password, set a new one on the phone (*Network > Login*), or save an empty password there to reset it to admin / admin. |
| Stream stops when the screen locks | Expected; see [[Limitations]]. |
| **SAFE MODE** on the phone | The previous launch closed while starting a stream. This launch uses the standard (MP4) engine and doesn't auto-start; press Start. **Return to normal mode** (on the red notice or the settings page) goes back to the low-latency engine. |
| Engine shows *Safe mode* | The low-latency engine stalled twice, so the app switched to the standard engine by itself. **Return to normal mode** retries. |
| **SELF-CHECK** in the log | The app failed to start twice in a row, so its saved settings were reset to defaults (the login is kept). |
| Battery drains / *Charger insufficient* | A better power source (2 A charger, powered hub or dock) or 1080p. Keep *Black screen while streaming* on. See [[Power and Heat]]. |
| Heat notice | Give the phone air, lower the resolution, or turn on *Lower to 1080p if the phone overheats*. |
| The app closes by itself | Switch on *Network > Log page* and open `http://127.0.0.1:8020/log` (or run `tools\Get-Phone-Log.cmd`): the last three sessions are kept, marked *CRASHED*, *closed normally* or *ended abruptly*. Please include it in an issue. |
| Install fails | See [[Installation]]: dependencies first, the certificate, and developer mode. |
| Install says *same identity but different contents* | The version number is unchanged. Uninstall the app first (this resets its settings); see [[Installation]]. |

## Reporting a problem

Open an issue on [GitHub](https://github.com/ClodeMaxxing/W10MWebCam/issues) with the phone model and OS build, the
resolution and bitrate, USB or Wi-Fi, what you saw, and the log from the log page.
