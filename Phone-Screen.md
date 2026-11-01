# The Phone Screen

The phone app and the [[Web Settings Page]] are one design since 1.4.4 (the green look shared with W10MSecurityCam and
W10MDashcam): the same status card, bar buttons and drawers in the same order, so anything you can change on one you can
change on the other. The camera picture (or *Streaming - preview off*) fills the left of the phone screen; the panel on
the right scrolls.

![The phone app while streaming (1.4 layout)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-screen-1.4.webp)

The phone screenshot above is from 1.4; the 1.4.4 panel is laid out exactly as the settings page below.

![The settings page (1.4.4): the status card with the stream button, the tiles, the service groups and the bars](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-status-1.4.4.jpg)

## The status card

The card sits first, with the app name as its top band and the version at the right. Its header row is the **stream
button**: a tall bar with a green edge light while streaming, a red light that pulses, **STREAMING** / **START STREAM**
(or **HEAT PROTECTION** in red) and the format pill (`4K30`, `1080p30`; `SAFE` in safe mode). Under it the **FPS**,
**MBPS** and **VIEWERS** tiles, then the phone tiles:

| Tile | Meaning |
|---|---|
| **Battery** | Level and state (`idle`, `chg`), with a bar; red when low or draining. |
| **Wi-Fi** | Signal bars of the phone's Wi-Fi (the USB video doesn't use Wi-Fi). |
| **Temp** | *Healthy*, *Paused* (charging paused briefly), *Hot* or *Protect*; *HOT, no protection* with heat protection off. Windows gives apps no temperature; see [[Power and Heat]]. |
| **CPU phone / CPU app** | Processor use of the whole phone and of the app. The camera and encoder work mostly outside the CPU. |
| **Memory** | The app's memory, out of about 1.5 GB allowed. |
| **Engine** | **Fast**: the low-latency engine. **Safe mode**: the standard (MP4) fallback, see [[Troubleshooting]]. |
| **Latency** | Camera sensor to encoded frame, inside the phone. Players add their own delay. |
| **Into battery / Battery draw** | Watts into the battery while charging, or the phone's draw on battery (a 5-minute average; *measuring* at first). |

**Notices** appear under the tiles:

- **Red:** heat (charging paused on a good charger: the phone is hot), heat protection active, or safe mode (with a
  **Return to normal mode** button).
- **Amber:** *Charger insufficient* (the battery drains although it says it is charging), and the default login
  (`admin` / `admin`) still in use.

## Service groups

Two boxes under the card, **H.264 VIDEO** and **WEB UI**, each with a **Wi-Fi** and a **USB** row and the full address to
paste into OBS or a browser. The dot is green when that way in works: USB once a PC has connected over the cable (the
phone cannot see the cable itself, so it reads amber *cable?* while on external power before that, and grey *no USB*
otherwise), Wi-Fi video while *Video over Wi-Fi* is on and the phone has an address (*off* otherwise), the web page
while it is on. A tap opens *Network*. They replace the *Connect from the PC* boxes and the service pills of 1.4.

## Preview, Screensaver, Flashlight

Three full-width bar buttons with a short edge light that is green while on, and the state on the right.

- **Preview** shows the camera picture. While streaming with the screensaver on it shows it for 60 s (*ON · 20 s* counts
  down) and the screensaver comes back; otherwise the picture stays until the button is pressed again. Lit, the button
  ends any picture. Adjusting a camera control or tapping the dark preview area does the same as a press. With *Preview
  on always* set (Power) the bar reads *ON · ALWAYS* and there is no countdown.
- **Screensaver** (on by default) blacks the screen out while streaming: zero brightness, black OLED pixels, the preview
  off, so the phone can charge (see [[Power and Heat]]). Tap the black screen to read the status for 15 s. Preview and
  Screensaver exclude each other.
- **Flashlight** (the camera LED) works whenever the camera is open, streaming or not, and switches itself off after
  30 s because the LED heats the phone and cannot be dimmed. With the stream stopped the preview is started quietly to
  carry the LED and ended with it. Locked by heat protection.

Starting and ending the picture while streaming restarts the stream once each, because changing the preview during a 4K
recording can stall the camera; OBS reconnects by itself.

## Video

![Video and Camera drawers on the settings page (1.4.4)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-video-camera-1.4.4.jpg)

**Camera** (rear or front), **Resolution**, **Bitrate** and **Keyframe every** as picker tiles (tap one for a list), then
the **Start streaming when the app opens** row. The default is the highest format the camera offers (4K30 on the Lumia
950) at 24 Mbps; the bitrate follows the resolution across the 1080p line (4 Mbps at 1080p and below). Details in
[[Settings Reference]].

## Camera

- **Automatic focus, exposure and white balance** (on by default).
- **Image stabilization** (on by default): off saves processing and heat on a fixed mount; restarts the stream once.
- **Focus once and lock**: an on/off row. Off, a press focuses once and locks the lens there (*ON · LOCKED*); pressed
  while on, it releases to continuous autofocus.
- **Focus**, **Exposure** and **White balance** tiles, each with an Auto / Manual segment, the current value (the
  exposure tile adds the ISO) and a slider; greyed while automatic. Adjusting on the phone shows the camera picture so
  you can see what you change.

## Power

- **Heat protection** (on by default; was *Lower to 1080p if the phone overheats*): what it does and why is on
  [[Power and Heat]]. Switching it off asks first; off, a hot phone gets a distinct *HOT, no protection* warning.
- **Preview on always** (off by default): the preview runs even behind the screensaver, so a tap shows the picture at
  once; switching it on starts the preview. Costs CPU and heat (about twice the app's CPU); heat protection switches it
  off until charging resumes.
- **When unplugged, stop streaming after**: a picker (Never, 30 s, 1, 2, 5 min). See [[Power and Heat]].

## Network

One row per service, each with its **USB** and **Wi-Fi** addresses underneath (greyed while off):

- **Video over Wi-Fi** (off by default; the phone asks once at the first start). The USB video is always on.
- **Web page (settings and status)**: the [[Web Settings Page]] and `/status`. On by default.
- **Log page (/log)**: the app's log. Off by default.
- **Stats page (/stats)**: the [[Stats Page]], graphs of the last 12 hours. Off by default.

Then **Login (for changes)**: user name and new password (8-64 characters), and **Save login**. The login is needed for
changes over the USB cable and over Wi-Fi. More on [[Network and Login]].

## Viewer setup, Details and log

**Viewer setup** explains which address to use and gives the settings for **OBS Studio**, **VLC** and **ffplay**, the
same as [[Using it as a Webcam]]. **Details and log** shows the full power readout and the app's log; the log is also on
the PC through the *Log page* switch.

## Preview and screensaver: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Control | Where | Default | What it does |
|---|---|---|---|
| **Preview** bar | Main screen | Off | The picture: 60 s while streaming behind the screensaver, otherwise until pressed again. Lit, it ends any picture. |
| **Screensaver** bar | Main screen | On | Black overlay, brightness 0, and the preview stopped while streaming. Tap the black screen to read the status for 15 s. Excludes Preview. |
| **Preview on always** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once; the Preview bar reads *ON · ALWAYS*. Costs CPU and heat; heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, or a tap on the dark preview area) does the same
as a Preview press. The preview can only start or stop while no recording runs, so while streaming each change costs one
stream restart (automatic ones at most once a minute, presses always). A preview that disagrees with the screensaver is
fixed with one restart within a second, so the screen is never black with the preview still running unless *Preview on
always* says so.
