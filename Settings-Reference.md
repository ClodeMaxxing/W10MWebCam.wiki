# Settings Reference

Every setting is on the phone and on the [[Web Settings Page]] (the same drawers in the same order), and is remembered
across restarts. Changing resolution, bitrate, keyframe, camera or stabilization while streaming restarts the stream for
a moment; OBS reconnects by itself.

## Main screen (not settings)

| Control | Default | What it does |
|---|---|---|
| **Stream button** (the status card's header row) | | START STREAM / STREAMING / HEAT PROTECTION, with the format pill. |
| **Preview** bar | Off | The camera picture: 60 s while streaming behind the screensaver, otherwise until pressed again. Lit, it ends any picture. *ON · ALWAYS* with Preview on always. |
| **Screensaver** bar | On | Black OLED screen at minimum brightness and the preview off while streaming; tap for 15 s of controls. Excludes Preview. |
| **Flashlight** bar | Off | Whenever the camera is open, streaming or not; off after 30 s because the LED heats the phone and can't be dimmed. Locked by heat protection. |

## Video

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Camera** (picker) | Rear, Front | Rear | The front camera gives 1080p30; its picture is mirrored on the phone only. |
| **Resolution** (picker) | Whatever the camera offers (950 rear: 4K30/25/24, 1440p, 1080p60/30, 720p60/30, ...) | The highest the camera offers (4K30 on the Lumia 950) | 4K for content, 1080p30 for video calls (less heat, less power, fine over Wi-Fi). |
| **Bitrate** (picker) | Auto, 1-60 Mbps | 24 Mbps above 1080p, 4 Mbps at or below; follows the resolution across that line | Encoder target. *Auto* is about 37 Mbps at 4K30 and 9 Mbps at 1080p30. |
| **Keyframe every** (picker) | 0.5, 1, 2, 3 s | 1 s | How often a full frame is sent. Shorter: viewers join and recover faster, slightly more data. |
| **High bandwidth (over 24 Mbps)** | On / Off | Off | Unlocks 30-60 Mbps (5 GHz Wi-Fi or USB). |

## Camera

| Setting | Default | What it does |
|---|---|---|
| **Automatic focus, exposure and white balance** | On | Off: the Focus, Exposure (log scale, with the ISO) and White balance (Kelvin) tiles get their Auto / Manual segment and slider, and the camera picture shows on the phone while you adjust. |
| **Image stabilization** | On | Off saves processing and heat when the phone doesn't move. Restarts the stream once. |
| **Focus once and lock** (on/off row) | Off | Off: a press focuses once and keeps the lens there (*ON · LOCKED*). On: a press releases to continuous autofocus. |

## Power

| Setting | Default | What it does |
|---|---|---|
| **Heat protection** | On | While the battery is hot: 1080p / 6 Mbps, screensaver on, stabilization off, flashlight locked. Off asks first; off and hot, a *HOT, no protection* warning only. See [[Power and Heat]]. |
| **Preview on always** | Off | The preview runs behind the screensaver, so a tap shows the picture at once; switching it on starts the preview. Costs CPU and heat (about twice the app's CPU); heat protection forces it off. |
| **When unplugged, stop streaming after** (picker) | Never | 30 s, 1, 2 or 5 min countdown on battery, with *Keep streaming* to skip it once. |

## Network

| Setting | Default | What it does |
|---|---|---|
| **Video over Wi-Fi** | Off (asked once at the first start) | Video for viewers not on the USB cable (no login on the video). |
| **Web page (settings and status)** | On | The [[Web Settings Page]] and `/status`. Only the phone can switch it back on. |
| **Log page (/log)** | Off | The app's log over USB and Wi-Fi. |
| **Stats page (/stats)** | Off | The [[Stats Page]]: 12 hours of graphs, sampled every 30 s while on. |
| **Start streaming when the app opens** | On | Starts by itself 2 s after the app opens (6 s at 4K, which needs longer to settle). |
| **Login (for changes)** | admin / admin | User and password for changes on the settings page, over the USB cable and over Wi-Fi. Reading and the video need no login. A new password needs 8-64 characters (one set before 1.3 keeps working). Empty password = back to admin / admin. |

See [[Network and Login]] for the addresses and how the login works.

## Resetting

If the app fails to start twice in a row it resets its settings to these defaults by itself (the *self-check*; the login
is kept). To reset by hand, uninstall and reinstall the app.
