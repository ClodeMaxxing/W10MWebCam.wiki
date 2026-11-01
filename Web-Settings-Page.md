# The Web Settings Page

A page served by the phone itself: the same status card and settings as the phone, in any browser. Nothing to install
on the PC. It came to W10MWebCam 1.1 from W10MSecurityCam and W10MDashcam.

## Opening it

| From | Address | Can change settings? |
|---|---|---|
| The PC the phone is plugged into | **`http://127.0.0.1:8020/settings`** (or just `http://127.0.0.1:8020/`) | After logging in; viewing needs no login |
| Any device on the same Wi-Fi | **`http://PHONE-IP:5001/settings`** | After logging in; viewing needs no login |

The browser asks for the login before the first change, over the USB cable too: any program or web page on the PC the
phone is plugged into can reach the USB port. See [[Network and Login]].

The phone shows both in its **WEB UI** group under the status card, with its real Wi-Fi address in place of `PHONE-IP`.
The USB port serves the video and the page together: a player gets video, a browser gets the page.

## Switching it on and off

- It is **on by default** (phone: *Network > Web page (settings and status)*).
- Switching it **off** stops the settings page and `/status`; only the video is served. The [[Stats Page]] and the log
  page are served by the same web server, so they stop too.
- The page **can't switch itself off**: its own *Web page* switch is greyed out ("switch off on the phone only"), so you
  can't lock yourself out from the PC. Switch it back on **on the phone**.
- From the page you can switch every other service on or off: Video over Wi-Fi, the log page and the stats page.

## What's on it

Since 1.4.4 the page is a mirror of the [[Phone Screen]]: the same status card with the stream button as its header
row, the **H.264 VIDEO** and **WEB UI** groups, the **Preview**, **Screensaver** and **Flashlight** bars, and the same
drawers in the same order. The screenshots below are from 1.4 and show the older arrangement.

### Status and the service groups

![Status card (1.4)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-status.png)

The status card is the phone's, refreshed every 2 s (the tiles are explained on [[Phone Screen]]); its header row is the
stream button, so a logged-in browser starts and stops the stream from here. Hover over or tap a tile for its
explanation. The two service groups list the video and page addresses for the USB cable and Wi-Fi with their state.
Notices (heat, safe mode, charger insufficient, default login) show here as on the phone, and the **View only** notice
with its **Log in** button until you sign in; a tap on a control while view-only goes to the login.

### Video, Camera and Power

![Video, Camera and Power sections (1.4)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-video-camera.png)

The same rows, picker tiles and camera tiles as on the phone. Switching off *Automatic focus, exposure and white
balance* enables the Auto / Manual segment and slider on each tile. Camera changes apply at once, even while streaming,
so you can watch the result in OBS (the camera picture on the phone only starts when you adjust on the phone itself).
Changing resolution, bitrate, keyframe or stabilization restarts the stream for a moment; OBS reconnects by itself.
Switching *Heat protection* off asks for confirmation here too.

### Network

![Network section of the settings page (1.4)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-network.png)

Each row shows its real state as **ON** / **OFF**, with its USB and Wi-Fi addresses as links (greyed while off); the
page's own *Web page* row is locked. Below them is the **login** used for changes (over the USB cable and over Wi-Fi; a
new password needs 8-64 characters). See [[Network and Login]].

### Viewer setup

![Viewer setup section](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/web-viewer.png)

OBS Studio, VLC and ffplay settings with the right addresses, as on [[Using it as a Webcam]].

Folded sections are remembered by that browser.

## Status as JSON

`/status` (e.g. `http://127.0.0.1:8020/status`) returns the status card's values as JSON (version, streaming, fps,
Mbps, viewers, latency, battery, power, heat, CPU, memory, notices, ...) for your own monitoring. It is on and off with
the web page, and `tools\Soak-Monitor.ps1` reads it (see [[Stats Page]]).
