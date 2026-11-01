# The Phone Screen

The phone app and the [[Web Settings Page]] share one green look (the same as W10MSecurityCam and W10MDashcam) and the
same sections, so anything you can change on one you can change on the other.

![The phone app while streaming: camera area on the left (preview off, screen blacked out), panel on the right](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-screen-1.4.webp)

The camera picture (or *Streaming - preview off*) fills the left; the panel on the right scrolls and holds, from the top:

1. **Title and version.**
2. **Start / Stop streaming.**
3. **The status card** (below).
4. **Connect from the PC**: just the video and settings addresses, in a **USB cable** box and a **Wi-Fi** box.
5. Folding sections: **Video**, **Camera**, **Power**, **Network**, **Viewer setup**, **Details and log**. Tap a header
   to open or close it; the ⓘ buttons explain each setting.

Every section of the panel, in order:

![Every section of the phone's settings panel](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-settings.png)

## Black screen while streaming

With *Black screen while streaming* on (the default), the whole screen goes black at minimum brightness a moment after
the stream starts. Black pixels are switched off on the OLED screen, so it costs almost no power and lets the phone
charge (see [[Power and Heat]]). **Tap the screen** to see the controls for 15 s. Adjusting the camera by hand lifts it
for longer (see *Camera* below). The screenshots on this page were taken with a tap during blackout, which is why the
camera area says *preview off*.

## Status card

![Status card on the phone](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-status.png)

| Part | Meaning |
|---|---|
| **Dot and state** | Green: STREAMING. Grey: STOPPED. Red: HEAT PROTECTION. |
| **Pills** | The resolution (`4K30`, `1080p30`, with `SAFE` in safe mode) and the number of viewers. |
| **Big numbers** | Frames per second and Mbps actually being sent. |
| **Battery** | Level and state (`chg` = charging), with a bar; red when low or draining. |
| **Wi-Fi** | Signal bars of the phone's Wi-Fi (the USB video doesn't use Wi-Fi). |
| **Temp** | *Healthy*, *Paused* (charging paused briefly), *Hot* or *Protect*. Windows gives apps no temperature; see [[Power and Heat]]. |
| **CPU phone / CPU app** | Processor use of the whole phone and of the app. The camera and encoder work mostly outside the CPU. |
| **Memory** | The app's memory, out of about 1.5 GB allowed. |
| **Engine** | **Fast**: the low-latency engine. **Safe mode**: the standard (MP4) fallback, see [[Troubleshooting]]. |
| **Latency** | Camera sensor to encoded frame, inside the phone. Players add their own delay. |
| **Into battery / Battery draw** | Watts into the battery while charging, or the phone's draw on battery (a 5-minute average; *measuring* at first). |

**Notices** appear under the card:

- **Red:** heat (charging paused on a good charger: the phone is hot), heat protection active, or safe mode (with a
  **Return to normal mode** button).
- **Amber:** *Charger insufficient* (the battery drains although it says it is charging), and the default login
  (`admin` / `admin`) still in use, as in the picture above.

## Connect and Video

![Connect boxes and the folded sections (1.4)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-connect-1.4.webp)

**Connect from the PC** shows only what you need to get going: the video address and the settings page address, for the
**USB cable** (`127.0.0.1`, only on the PC the phone is plugged into) and for **Wi-Fi** (the phone's address, any device
on your network). Wi-Fi video reads *off* while *Video over Wi-Fi* is switched off. The settings page needs the login to
change anything, over the USB cable and over Wi-Fi. Every other address is listed under **Network**.

**Video**: which camera (rear or front), resolution and frame rate, bitrate, how often a keyframe is sent, start
streaming when the app opens, and the preview on the phone. Details in [[Settings Reference]].

## Camera

![Camera section](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-camera.png)

**Automatic focus, exposure and white balance** is on by default. Switch it off and a slider with its own Auto switch
appears for each of focus, exposure and white balance, and the **camera picture starts on the phone** so you can see what
you change. The picture ends, and the black screen returns, 60 s after your last touch. Starting and ending that picture
restarts the stream once each, because changing the preview during a 4K recording can stall the camera.

Also here: **Focus once and lock**, the **flashlight** (only while streaming, off after 30 s because the LED heats the
phone), **stabilization off** for a fixed mount and **hold focus once it has settled**. The line under *Focus once and
lock* shows what the camera is doing right now.

## Power

![Power section](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-power.png)

Black screen while streaming, *Lower to 1080p if the phone overheats*, and *When unplugged, stop streaming after*. What
these do and why is on [[Power and Heat]].

## Network

![Network section: the switches with their addresses, and the login](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-network.png)

One switch per service, each with its **USB** and **Wi-Fi** addresses underneath (greyed while off):

- **Video over Wi-Fi** (off by default; the phone asks once at the first start). The USB video is always on.
- **Web page (settings and status)**: the [[Web Settings Page]] and `/status`. On by default.
- **Log page (/log)**: the app's log. Off by default.
- **Stats page (/stats)**: the [[Stats Page]], graphs of the last 12 hours. Off by default.

Then **Login (for changes)**: user name and new password (8-64 characters), and **Save login**. The login is needed for
changes over the USB cable and over Wi-Fi. More on [[Network and Login]].

## Viewer setup, Details and log

![Viewer setup and Details and log](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-viewer-setup.png)

**Viewer setup** explains which address to use and gives the settings for **OBS Studio**, **VLC** and **ffplay**, the
same as [[Using it as a Webcam]]. **Details and log** shows the full power readout and the app's log; the log is also on the PC through the *Log page* switch.

## Service pills (1.4.1)

Under **Start/Stop video stream** sit three pills that say what streams where, one line each: **USB tcp 127.0.0.1:8020**
(with its viewers), **Wi-Fi tcp PHONE-IP:5000** (viewers, or *OFF* while Video over Wi-Fi is off) and **Web page ON/OFF**.
The dot is green while that transport streams and grey when stopped. Tapping the Wi-Fi or Web pill flips the same switch
as under *Network* (and opens that section, so the Wi-Fi warning is in view); tapping USB opens *Network*.

## Preview and black screen: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Switch | Where | Default | What it does |
|---|---|---|---|
| **Preview on the phone** | Camera | Off | The picture while stopped, and while streaming unless the screen is blacked out. |
| **Black screen while streaming** | Power | On | Black overlay, brightness 0, and the preview stopped. Tap the black screen to read the status for 15 s. |
| **Keep the preview running behind the black screen** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once. Costs CPU and heat (about twice the app's CPU); heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, *Show camera picture (60 s)*, or a tap on the dark
preview area) lifts the black screen and shows the picture until 60 s after the last touch. The preview can only start or
stop while no recording runs, so while streaming each change costs one stream restart (automatic ones at most once a
minute, button presses always). A preview that disagrees with the black screen is fixed with one restart within a second,
so the screen is never black with the preview still running unless the override above says so. The manual focus,
exposure and white balance sliders are always on screen, greyed while automatic.
