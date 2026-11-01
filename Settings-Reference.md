# Settings Reference

Every setting is on the phone and on the [[Web Settings Page]], and is remembered across restarts. Changing resolution,
bitrate, keyframe, camera or stabilization while streaming restarts the stream for a moment; OBS reconnects by itself.

## Video

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Camera** | Rear, Front | Rear | The front camera gives 1080p30; its picture is mirrored on the phone only. |
| **Resolution** | Whatever the camera offers (950 rear: 4K30/25/24, 1440p, 1080p60/30, 720p60/30, ...) | 1920 × 1080 @ 30 | 4K for content, 1080p30 for video calls (less heat, less power, fine over Wi-Fi). |
| **Bitrate** | Auto, 4-60 Mbps | Auto | Encoder target. *Auto* is about 37 Mbps at 4K30 and 9 Mbps at 1080p30. |
| **Keyframe every** | 0.5, 1, 2, 3 s | 1 s | How often a full frame is sent. Shorter: viewers join and recover faster, slightly more data. |
| **Start streaming when the app opens** | On / Off | On | Starts by itself 2 s after the app opens (6 s at 4K, which needs longer to settle). |
| **Preview on the phone** | On / Off | On | The live picture on the phone (hidden by the black screen while streaming). Changes take effect while the stream is stopped. |

## Camera

| Setting | Default | What it does |
|---|---|---|
| **Automatic focus, exposure and white balance** | On | Off: a slider and Auto switch for each of focus, exposure (log scale) and white balance (Kelvin), and the camera picture on the phone until 60 s after your last touch. |
| **Focus once and lock** | | Focuses once and keeps the lens there (good for a fixed scene). |
| **Flashlight** | Off | Only while streaming; off after 30 s because the LED heats the phone and can't be dimmed. |
| **Stabilization off (fixed mount)** | Off | Less processing and heat when the phone doesn't move. Restarts the stream once. |
| **Hold focus once it has settled** | Off | Parks the lens after autofocus settles (no hunting). Not for a subject that moves toward or away from the camera. |

## Power

| Setting | Default | What it does |
|---|---|---|
| **Black screen while streaming** | On | Black OLED screen at minimum brightness; tap for 15 s of controls. |
| **Lower to 1080p if the phone overheats** | On | While the battery is hot: 1080p / 6 Mbps, black screen, stabilization off, focus held, flashlight locked. Off = warning only. See [[Power and Heat]]. |
| **When unplugged, stop streaming after** | Never | 30 s, 1, 2 or 5 min countdown on battery, with *Keep streaming* to skip it once. |

## Network

| Setting | Default | What it does |
|---|---|---|
| **Video over Wi-Fi** | Off (asked once at the first start) | Video for viewers not on the USB cable (no login on the video). |
| **Web page (settings and status)** | On | The [[Web Settings Page]] and `/status`. Only the phone can switch it back on. |
| **Log page (/log)** | Off | The app's log over USB and Wi-Fi. |
| **Stats page (/stats)** | Off | The [[Stats Page]]: 12 hours of graphs, sampled every 30 s while on. |
| **Login (for changes)** | admin / admin | User and password for changes on the settings page, over the USB cable and over Wi-Fi. Reading and the video need no login. A new password needs 8-64 characters (one set before 1.3 keeps working). Empty password = back to admin / admin. |

See [[Network and Login]] for the addresses and how the login works.

## Resetting

If the app fails to start twice in a row it resets its settings to these defaults by itself (the *self-check*; the login
is kept). To reset by hand, uninstall and reinstall the app.
