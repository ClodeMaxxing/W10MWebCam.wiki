# Building from Source

The source is on [GitHub](https://github.com/ClodeMaxxing/W10MWebCam). Most people should use the ready-made package
from the [latest release](https://github.com/ClodeMaxxing/W10MWebCam/releases/latest) instead (see [[Installation]]).

## What you need

- **Visual Studio 2019** with *Universal Windows Platform development*, *C++ (v142) Universal Windows Platform tools*
  and *MSVC v142 ARM build tools*.
- **Windows 10 SDK 10.0.19041**.
- The phone in developer mode, connected by USB (or on the same Wi-Fi).

The solution has two projects: **W10MWebCam** (C#, the app, ARM, minimum Windows 10 1607 / 14393) and
**W10MWebCam.Native** (C++/CX, the low-latency Media Foundation sink that hands encoded H.264 frames to the app).

## Signing key

The signing key (`W10MWebCam/W10MWebCam_TemporaryKey.pfx`) isn't in the repository. Make your own: open
`Package.appxmanifest` in Visual Studio > *Packaging* > *Choose Certificate* > *Create test certificate*, publisher
`CN=W10MWebCam`.

## Build and install

`tools\Build-And-Deploy.cmd` builds Release ARM and installs on the phone (USB first, then Wi-Fi); the app opens by
itself afterwards. **Increase `Version` in `Package.appxmanifest` for every install**, or Windows refuses a package with
the same identity but different contents. The script finds Visual Studio 2019's MSBuild with vswhere (the 2019
Community path if vswhere is missing) and writes the one it used to its log.

## Tools (`tools\`)

| Script | Use |
|---|---|
| `Build-And-Deploy.cmd` | Build Release ARM and install. |
| `Install-Only.cmd` | Re-install the last build without rebuilding. |
| `Make-Release.ps1` | Build the release zip (package, certificate, dependencies, INSTALL.txt). |
| `Get-Phone-Log.cmd` | Download the phone's log (the last sessions, which survive a crash) to `tools\phone-log.txt`. Needs *Network > Log page* on. |
| `Test-USB-Video.cmd` | Record 15 s of the USB stream to `tools\usb8020-test.h264`, to check it works without OBS. |
| `Soak-Monitor.ps1` | Long-run recorder from W10MDashcam: samples `/status` every 30 s to a CSV and keeps an HTML report with graphs (see [[Stats Page]]). |
| `Monitor-Portal.ps1` | Logs whole-phone CPU, GPU and battery from Device Portal once a minute (`-Pair PIN` first). |
| `Enable-Crash-Dumps.cmd`, `Get-Crash-Dump.cmd` | Switch on Windows crash dumps for the app through Device Portal, and download them to `tools\dump\`. The method that found the native crash fixed in 1.1 (from W10MSecurityCam). |
| `Sync-Core.ps1` | Compares the source files W10MWebCam, W10MSecurityCam and W10MDashcam share (`-Check`, exits with 1 when one has drifted) or copies one app's copy over the others (`-Fix -From APP`). Needs the three repositories side by side (default `C:\Claude\...`, or `-SecurityCam`, `-Dashcam`, `-WebCam`). |

Put the phone's Wi-Fi address in `tools\phone-ip.txt` (one line, not committed) for the Wi-Fi fallbacks.

## More

- [NOTES.md](https://github.com/ClodeMaxxing/W10MWebCam/blob/main/NOTES.md): developer notes, the camera and encoder
  lessons learned, and pitfalls.
- [CHANGELOG.md](https://github.com/ClodeMaxxing/W10MWebCam/blob/main/CHANGELOG.md): release history.
