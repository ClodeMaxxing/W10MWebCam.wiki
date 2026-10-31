# Network and Login

## All addresses

| | Over the USB cable | Over Wi-Fi |
|---|---|---|
| Video | `tcp://127.0.0.1:8020` | `tcp://PHONE-IP:5000` |
| [[Web Settings Page]] | `http://127.0.0.1:8020/settings` (or just `/`) | `http://PHONE-IP:5001/settings` |
| Status as JSON | `http://127.0.0.1:8020/status` | `http://PHONE-IP:5001/status` |
| Log *(off by default)* | `http://127.0.0.1:8020/log` | `http://PHONE-IP:5001/log` |
| [[Stats Page]] *(off by default)* | `http://127.0.0.1:8020/stats` | `http://PHONE-IP:5001/stats` |

`127.0.0.1` addresses work only on the PC the phone is plugged into (through *IP over USB*, see [[Installation]]).
`PHONE-IP` is the phone's Wi-Fi address, shown in the app. Both the phone and the settings page list every address
under the switch it belongs to.

## The switches

On the phone under **Network**, and on the settings page under **Network**:

| Switch | Default | What it does |
|---|---|---|
| **Video over Wi-Fi** | On | The video for any viewer that is not on the USB cable. **The video has no login** (OBS and VLC can't send one), so while it is on anyone on your network can watch; the app warns about this *unauthenticated network video*. Off: only the PC on the cable gets video, and Wi-Fi viewers are disconnected. |
| **Web page** | On | The settings page and `/status` (and with them the log and stats pages). Off: only the video is served. Only the phone can switch it back on. |
| **Log page** | Off | The app's log at `/log`, for `tools\Get-Phone-Log.cmd`. |
| **Stats page** | Off | Graphs of the last 12 hours, sampled while it is on. See [[Stats Page]]. |

The switches are remembered across restarts.

## Changing settings, and the login

- **Over the USB cable** the settings page can always change settings: only the PC the phone is plugged into can reach
  it.
- **Over Wi-Fi** the browser asks for the **login** before the first change. Viewing needs no login.
- A new install uses **admin / admin**. The phone and the page show a warning until you change it under
  **Network > Login** (on the phone, or on the page over USB or once logged in). Saving an empty password resets it to
  admin / admin.
- The login uses HTTP Digest (the browser's own login box; the password is not sent in clear) and is kept in the
  Windows password vault on the phone.
- Other websites can't make your browser change settings: changes need a header only the page itself sends, and the
  address the browser used must be the phone's.

The login was ported from W10MSecurityCam.

## Ports

| Port | Over | Carries |
|---|---|---|
| 8020 | USB (IP over USB) | Video and all web pages |
| 5000 | Wi-Fi | Video (when *Video over Wi-Fi* is on; a browser also gets the web pages here) |
| 5001 | Wi-Fi | Web pages |
