# Using it as a Webcam

The phone sends **raw H.264** (no container, no audio) over a plain TCP connection. Every player has to be told that
format; the settings below do it. The same steps are on the phone (*Viewer setup*) and on the settings page.

## Which address

| | Over the USB cable | Over Wi-Fi |
|---|---|---|
| **Video** | `tcp://127.0.0.1:8020` | `tcp://PHONE-IP:5000` (needs *Network > Video over Wi-Fi* on; off by default) |
| **Settings page** | `http://127.0.0.1:8020/settings` | `http://PHONE-IP:5001/settings` |

- **USB** addresses work only on the PC the phone is plugged into (and need the IP over USB service, see
  [[Installation]]). They give the lowest delay and plenty of bandwidth for 4K.
- **Wi-Fi** addresses work from any device on the same network. 4K at Auto bitrate needs about 37 Mbps: fine on good
  5 GHz Wi-Fi, too much for most 2.4 GHz networks (about 7 Mbps was measured on one). Use 1080p (about 9 Mbps) or a
  lower bitrate there.
- The phone's main screen shows exactly these four addresses, grouped *USB cable* and *Wi-Fi*.

## OBS Studio (as a webcam for any app)

1. In OBS, add a **Media Source** to a scene, and in its properties untick **Local File**.
2. **Input:** `tcp://127.0.0.1:8020` (or the Wi-Fi video address).
3. **Input Format:** `h264`
4. **Reconnect Delay:** 1 s, and tick **Restart playback when source becomes active**.
5. **FFmpeg Options** (lowest delay): `fflags=nobuffer flags=low_delay analyzeduration=0 probesize=500000`
6. Untick **Use hardware decoding when available** if you see artifacts (either usually works).
7. Set the canvas to the stream resolution (*Settings > Video*, for example 3840×2160) for a 1:1 picture, then
   **Start Virtual Camera**.
8. In Zoom, Teams, Discord or the browser, choose **OBS Virtual Camera** as the camera.

When you change the resolution or bitrate on the phone, the stream restarts for a moment and OBS reconnects by itself.

## VLC

VLC can't detect the raw H.264 on its own: it connects but never plays. Tell it the format:

- **Media > Open Network Stream**, enter the video address, tick **Show more options**, and add `:demux=h264` to the
  **Edit Options** box (after what is already there).
- Or from a command prompt:
  `"C:\Program Files\VideoLAN\VLC\vlc.exe" --demux=h264 tcp://127.0.0.1:8020`

## ffplay (quick test)

`ffplay -fflags nobuffer -flags low_delay -f h264 tcp://127.0.0.1:8020`

## Delay

The phone adds about 115 ms (camera sensor to encoded frame, shown as *Latency* on the status card). Most of the rest is
the player: the OBS FFmpeg options above matter more than anything on the phone. The keyframe interval does not change
the delay; a shorter one only makes OBS join and recover faster.

## Several viewers

Up to 4 viewers over the USB cable and 4 over Wi-Fi can watch at once (at most 2 from one Wi-Fi address); one more is
closed just before its video would start, and the log says "Too many viewers". Each one starts at the next keyframe;
one that falls more than 1.5 s behind (slow Wi-Fi) skips ahead to the next keyframe instead of building up delay.
