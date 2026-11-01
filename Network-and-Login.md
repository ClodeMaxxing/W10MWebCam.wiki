# Network and Login

## All addresses

| | Over the USB cable | Over Wi-Fi |
|---|---|---|
| Video | `tcp://127.0.0.1:8020` | `tcp://PHONE-IP:5000` |
| [[Web Settings Page]] | `http://127.0.0.1:8020/settings` (or just `/`) | `http://PHONE-IP:5001/settings` |
| Status as JSON | `http://127.0.0.1:8020/status` | `http://PHONE-IP:5001/status` |
| Log *(off by default)* | `http://127.0.0.1:8020/log` | `http://PHONE-IP:5001/log` |
| [[Stats Page]] *(off by default)* | `http://127.0.0.1:8020/stats` | `http://PHONE-IP:5001/stats` |
| Viewing the pages, the video | No login | No login |
| Changing settings | Needs the login | Needs the login |

`127.0.0.1` addresses work only on the PC the phone is plugged into (through *IP over USB*, see [[Installation]]).
`PHONE-IP` is the phone's Wi-Fi address, shown in the app. Both the phone and the settings page list every address
under the switch it belongs to.

## The switches

On the phone under **Network**, and on the settings page under **Network**:

| Switch | Default | What it does |
|---|---|---|
| **Video over Wi-Fi** | Off (asked once at the first start, since 1.2) | The video for any viewer that is not on the USB cable. **The video has no login** (OBS and VLC can't send one), so while it is on anyone on your network can watch; the app warns about this *unauthenticated network video*. Off: only the PC on the cable gets video, and Wi-Fi viewers are disconnected. |
| **Web page** | On | The settings page and `/status` (and with them the log and stats pages). Off: only the video is served. Only the phone can switch it back on. |
| **Log page** | Off | The app's log at `/log`, for `tools\Get-Phone-Log.cmd`. |
| **Stats page** | Off | Graphs of the last 12 hours, sampled while it is on. See [[Stats Page]]. |

The switches are remembered across restarts.

## Changing settings, and the login

- **Changes need the login, over the USB cable and over Wi-Fi alike:** the browser asks for it before the first change
  (or press **Log in** on the page). The USB cable is not exempt because any program or web page on the PC the phone is
  plugged into can reach the USB port.
- **Reading needs no login:** the settings page itself, `/status`, `/settings/state` and the video (the log and stats
  pages too, when they are switched on). A login the browser does send must be right, though: a wrong or outdated one
  gets a 401, and the browser renews it or asks again.
- **New passwords need at least 8 characters** (8-64, since 1.3). A shorter password set before keeps working until you
  change it.
- **Wrong logins:** after 5 wrong logins from one address within a minute, that address is refused for 30 seconds
  (`429 Too Many Requests`). Viewing without a login is not affected.
- The phone renews the login every 5 minutes; the browser takes the new one by itself without asking for the password.
- A new install uses **admin / admin**. The phone and the page show a warning until you change it under
  **Network > Login** (on the phone, or on the page once logged in). Changing it needs the current password as well. Saving an empty password resets it to admin / admin;
  it does not remove the login. Forgotten the password? Set a new one on the phone.
- The login uses HTTP Digest (the browser's own login box; the password is not sent in clear) and is kept in the
  Windows password vault on the phone.
- Other websites can't make your browser change settings: changes need a header only the page itself sends, and the
  address the browser used must be the phone's.
- Since 1.3 every page, not only changes, needs the address the browser used (`Host`) to be the phone's: `127.0.0.1` or
  `localhost` over USB, one of the phone's addresses over Wi-Fi. Otherwise the phone answers 403 "Use the phone's
  address", so another site that points its own name at the phone can't read the log or the settings either. A host
  name for the phone doesn't work; tools that send no `Host` still get the pages. The phone's addresses are read again
  when the network changes (a new DHCP lease, another Wi-Fi network).
- The pages can't be shown inside a frame on another site.

The login was ported from W10MSecurityCam.

## Ports

| Port | Over | Carries |
|---|---|---|
| 8020 | USB (IP over USB) | Video and all web pages |
| 5000 | Wi-Fi | Video (when *Video over Wi-Fi* is on; a browser also gets the web pages here) |
| 5001 | Wi-Fi | Web pages |

Limits, counted separately for the USB cable and for Wi-Fi so a busy network never locks the PC out over USB: at most
4 video viewers (at most 2 from one Wi-Fi address) and 8 web requests at a time on the video ports (8020, 5000), and 16
connections on port 5001. More get "503 Busy, try again"; a viewer over the limit is closed just before its video would
start. A web request has to arrive complete within 10 seconds, and a request with a body over 64 KB is refused.
