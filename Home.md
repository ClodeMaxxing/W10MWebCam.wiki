# W10MWebCam

**A low-latency 4K webcam made from a Lumia 950.** Plug an old Windows 10 Mobile phone into your PC with a USB-C cable,
open the app, and its rear camera becomes a webcam: OBS Studio picks up the video and its *Virtual Camera* passes it to
Zoom, Teams, Discord, browsers and anything else that takes a webcam. Wi-Fi works too.

**New in 1.4.5**: a fix for a blurred picture after *Focus once* (repaired by itself when the app opens), and heat
protection ends reliably when switched off or when a full battery rests on the charger. See the
[release notes](https://github.com/ClodeMaxxing/W10MWebCam/releases/tag/v1.4.5).

**New in 1.4.1** (feature parity with W10MSecurityCam and W10MDashcam): heat protection is on by default and does the
full set (1080p, black screen, stabilization off, focus held, flashlight locked) with a chime and vibration; service
pills under the start button show what streams where (USB, Wi-Fi, web page) and flip the switches; a login change needs
the current password; the 4K start waits 6 s and the camera settings have crash guards. Details in the
[changelog](https://github.com/ClodeMaxxing/W10MWebCam/blob/main/CHANGELOG.md).

| The phone | The web settings page |
|---|---|
| ![The phone app while streaming](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-status.png) | ![The settings page: status card and connect addresses](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-status.png) |

## What it does

| | |
|---|---|
| 🎥 **4K30 H.264** | The phone's hardware encoder, about 35 Mbps at 4K30, any resolution the camera offers (1080p60, 720p, ...). |
| ⚡ **Low latency** | About 115 ms from the camera sensor to an encoded frame, steady frame pacing; viewers that fall behind skip ahead instead of lagging. |
| 🔌 **USB or Wi-Fi** | Over the USB cable (recommended, 60+ Mbps of headroom) or Wi-Fi; both at once if you like. |
| 🔋 **Charges while streaming** | A black OLED screen at minimum brightness while streaming, so the phone can charge even at 4K (given enough power). |
| 🎛️ **Camera controls** | Automatic or manual focus, exposure and white balance, focus once and lock, flashlight, front or rear camera. |
| 🌐 **Web settings page** | Change everything from the PC's browser at `http://127.0.0.1:8020/settings` (or over Wi-Fi); changes need a login. See [[Web Settings Page]]. |
| 📈 **Stats page** | Optional graphs of the last 12 hours (frame rate, bitrate, latency, battery, power, heat...) for long sessions. See [[Stats Page]]. |
| 🌡️ **Power and heat aware** | Shows the real power flow, warns when the charger can't keep up or the phone is hot, optionally drops to 1080p. |
| 🛟 **Safety nets** | Crash guard, safe mode, a stall watchdog and a self-check keep it streaming or tell you why not. |

## Start here

1. [[Installation]]: put the app on the phone and set up the PC (one time).
2. [[Using it as a Webcam]]: OBS Studio, VLC and ffplay, step by step.
3. [[Phone Screen]]: what everything on the phone means, section by section.
4. [[Web Settings Page]] and [[Stats Page]]: control and monitor the phone from the PC's browser.
5. [[Power and Heat]]: charging while streaming, heat, running on battery.
6. [[Limitations]] and [[Troubleshooting]] if something looks wrong.

Reference: [[Network and Login]] · [[Settings Reference]] · [[Building from Source]]

## Compatibility

| | |
|---|---|
| **Tested on** | **Microsoft Lumia 950** only |
| **Windows 10 Mobile** | Version 1709 (Fall Creators Update), OS build **10.0.15254.603** |
| **Likely to work** | Lumia 950 XL (same camera and chipset family) - untested |
| **Unknown** | Other Windows 10 Mobile phones (Lumia 550/650, HP Elite x3, Alcatel Idol 4S...): the app uses whatever formats the camera offers and falls back where it can, but nothing else has been tried |
| **Minimum OS** | Windows 10 build 14393 (1607); only 15254 has been tested |
| **PC** | Windows 10 or 11 with OBS Studio (or VLC / ffplay) |

Check your phone's build under *Settings > System > About* (OS build). Reports from other phones are welcome.

## Important limitation

**The app must stay open, in front, with the phone unlocked.** Windows 10 Mobile takes the camera away from any app
that goes to the background, so the stream stops when the screen locks or you switch apps. The app keeps the screen on
(black, so it costs almost nothing) while it streams. See [[Limitations]] for the rest.

## Where the 1.1 features came from

W10MWebCam was called **LumiaCam** up to version 1.0 and is the original of a small family. Its camera engine and
low-latency encoder went on to [W10MSecurityCam](https://github.com/ClodeMaxxing/W10MSecurityCam) (an RTSP security
camera that runs for days) and [W10MDashcam](https://github.com/ClodeMaxxing/W10MDashcam) (a 4K dashcam in a hot car).
Both had to solve problems a webcam also has, so version 1.1 brought their fixes back:

| Feature | From |
|---|---|
| Fix for the native crash a second after the first 4K frame; preview only changed while the stream is stopped | W10MSecurityCam |
| Self-check (two failed launches reset the settings) | W10MSecurityCam |
| Power readout (watts in or out of the battery, CPU) | W10MSecurityCam |
| Heat detection and optional drop to 1080p | W10MSecurityCam |
| Camera controls: manual focus / exposure / white balance, focus lock, flashlight, stabilization off, hold focus | W10MSecurityCam |
| Login for changes (HTTP Digest; over Wi-Fi in 1.1, over the USB cable too since 1.1.1) | W10MSecurityCam |
| *Charger insufficient* notice, stop streaming when unplugged | W10MDashcam |
| Green look and status card, manual sliders on the phone | W10MDashcam |
| Network switches, stats page, PC soak monitor | W10MDashcam |

New in the webcam itself: Video over Wi-Fi switch, front camera, the *Viewer setup* section, three sessions of crash-safe
log, and the release package. See the [changelog](https://github.com/ClodeMaxxing/W10MWebCam/blob/main/CHANGELOG.md).

MIT licence, hobby software, no warranty.
