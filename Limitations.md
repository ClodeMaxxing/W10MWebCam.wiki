# Limitations

## The app can't run in the background

**W10MWebCam must stay open, in front, with the phone unlocked.** Windows 10 Mobile only lets the app in front use the
camera: when the screen locks, another app opens, a call comes in or you press Start, Windows suspends the app and the
stream stops. There is no background camera permission an app can ask for, so no update can fix this.

What the app does instead:

- It keeps the screen on while it is open, but **black at minimum brightness** (the OLED pixels are off), so it costs
  almost nothing.
- When you switch back to it, it sets the camera up again and resumes streaming (with *Start streaming when the app
  opens* on).
- The phone's screen timeout doesn't matter while the app is open.

## Other limits

| Limit | Details |
|---|---|
| **No start at boot** | Windows 10 Mobile has no way to start an app at boot. After a phone restart, open W10MWebCam yourself. |
| **No audio** | Video only. Use the PC's microphone. (W10MSecurityCam has an AAC audio path; it isn't in the webcam, since a PC mic is closer to you anyway.) |
| **One app at a time on the camera** | While W10MWebCam streams, the Camera app can't open the camera, and the other way round. |
| **Not a native Windows webcam** | The PC sees a video stream, not a USB camera. OBS Studio's *Virtual Camera* turns it into one for Zoom, Teams, browsers and the rest. |
| **Raw H.264** | No container, so players must be told the format (`h264`); VLC needs `:demux=h264`. See [[Using it as a Webcam]]. |
| **Wi-Fi bandwidth** | 4K at *Auto* needs about 37 Mbps; many Wi-Fi networks can't sustain that. Use the USB cable for 4K, or 1080p / a lower bitrate over Wi-Fi. |
| **No login on the video** | OBS and VLC can't send one. Use *Video over Wi-Fi* off when you don't trust your network (see [[Network and Login]]). |
| **Front camera** | 1080p30. Its picture is mirrored on the phone only; the video sent to the PC is the right way round. |
| **Charging** | A PC USB port often can't keep up with 4K; see [[Power and Heat]]. No temperature reading is available to apps. |
| **Changing the preview while streaming** | Changing the phone preview during a 4K recording can stall the camera, so preview changes restart the stream once. |
| **USB link after a phone reboot** | The PC side of IP over USB sometimes doesn't come back: unplug and replug the cable. |
| **Tested only on the Lumia 950** | Windows 10 Mobile 1709, build 10.0.15254.603. Other phones are untested (see [[Home]]). |
| **Sideloading only** | The app isn't in any store; it is installed with developer mode (see [[Installation]]). |
