# Installation

> **Compatibility:** tested only on the **Lumia 950** with Windows 10 Mobile 1709, OS build **10.0.15254.603**
> (*Settings > System > About*). Other phones may work but are untested; see [[Home]].

The app is not in a store: it is installed ("sideloaded") from a PC through the phone's **Device Portal**, a web page the
phone serves in developer mode. You need a browser on the PC, plus (for USB streaming) one small Microsoft service.

## 1. Download

From the **[latest release](https://github.com/ClodeMaxxing/W10MWebCam/releases/latest)**, download
`W10MWebCam_<version>_ARM.zip` (for example `W10MWebCam_1.1.1_ARM.zip`) and unzip it. It is ready-built: no compiling
and nothing else to download. Check it against `SHA256SUMS.txt` from the same release if you like: in PowerShell
`Get-FileHash .\W10MWebCam_<version>_ARM.zip -Algorithm SHA256`, or in a command prompt
`certutil -hashfile W10MWebCam_<version>_ARM.zip SHA256`. It holds:

| File | What it is |
|---|---|
| `W10MWebCam_<package version>_ARM.appx` | The app (the package version is explained below the table) |
| `Dependencies\Microsoft.NET.Native.Framework.1.7.appx` | Required: .NET Native framework 1.7 (ARM) |
| `Dependencies\Microsoft.NET.Native.Runtime.1.7.appx` | Required: .NET Native runtime 1.7 (ARM) |
| `Dependencies\Microsoft.VCLibs.ARM.14.00.appx` | Required: Visual C++ runtime 14.00 (ARM), for the native encoder |
| `W10MWebCam.cer` | The self-signed test certificate the app is signed with |
| `INSTALL.txt` | These steps in short |
| `LICENSE` | The MIT licence |

The three dependencies are Microsoft's redistributable runtime packages, the same ones Visual Studio puts next to every
sideload package; they are included so you don't need Visual Studio.

The package version in the `.appx` name has four parts and is not the same as the release number: release 1.1.1 holds
`W10MWebCam_1.1.0.15_ARM.appx`.

## 2. Prepare the phone

1. **Settings > Update & security > For developers**: choose **Developer mode**.
2. On the same page switch on **Device discovery** and **Device Portal**. Note the address it shows
   (for example `http://192.168.0.121` over Wi-Fi, or `http://127.0.0.1:10080` over USB).

## 3. Install the app

1. On a PC on the same Wi-Fi, open that address in a browser. Accept the certificate warning if there is one, and pair
   with the code the phone shows (**Pair** on the phone).
2. Go to **Apps > App manager > Install app**. Choose the `.appx` under *App package*, then under *Dependency* add
   **all three** files from the `Dependencies` folder, and press **Go**. It takes a minute or two. Without them the
   install stops with a missing framework error (unless another app already installed them).
3. Open **W10MWebCam** on the phone and allow the **camera** when asked. It starts streaming after about 2 s.

*Alternative for developers:* `WinAppDeployCmd install -file W10MWebCam_<package version>_ARM.appx -ip PHONE-IP -dependency
<the three files>` from the Windows 10 SDK (add `-pin CODE` the first time).

## 4. Set up the PC (one time)

### For USB (recommended)

Streaming over the cable uses Microsoft's **Windows Phone IP over USB Transport** service, which maps the PC's
`127.0.0.1:8020` to the phone. Windows doesn't include it; it comes with the developer tools:

- If you have ever installed Visual Studio's Windows Phone / UWP tools, you probably have it already: look for
  **Windows Phone IP over USB Transport** (`IpOverUsbSvc`) in *Services*.
- Otherwise get the **Windows 10 SDK, version 1709 (10.0.16299)** from Microsoft's
  [Windows SDK archive](https://developer.microsoft.com/windows/downloads/sdk-archive/) (the ISO, or the installer
  with *Download for installation on a separate computer*), and run
  `Installers\Windows Phone IP over USB Transport (IpOverUsb)-x86_en-us.msi` from it. You don't need the rest of the SDK.

Plug the phone in with a USB-C cable; nothing else to set up.

### For Wi-Fi only

Nothing to install on the PC. The phone shows its Wi-Fi address on the main screen.

### OBS Studio

Install [OBS Studio](https://obsproject.com/) and follow [[Using it as a Webcam]].

## 5. First settings worth a look

- **Change the login** (*Network > Login*): changes from the settings page need the login over the USB cable and over
  Wi-Fi alike (any program or web page on the PC the phone is plugged into can reach the USB port). It is `admin` /
  `admin` until you change it, and a warning shows until then. A new password needs at least 8 characters. Viewing the
  page and the video need no login.
- **Video over Wi-Fi** (*Network*) is off. On the first start the phone asks once whether to turn it on (*Keep it off* /
  *Turn it on*). The video stream has no login (OBS and VLC can't send one), so while it is on anyone on your network
  can watch. Leave it off if you only use the USB cable.
- **Screensaver** (the bar under the status card) is on: keep it on, it is what lets the phone charge while streaming 4K.
- The resolution starts at 1080p30; choose 4K30 under *Video* for the full quality (best over USB).

## Updating

Download the newer release and install the newer package the same way. Settings and the login are kept. If Device
Portal refuses with *same identity but different contents*, the version number is unchanged: uninstall the app first
(this resets its settings).

W10MWebCam installs beside LumiaCam (the old
name), W10MSecurityCam and W10MDashcam: each has its own identity, but only one app can use the camera at a time. If you
used LumiaCam, uninstall it; its settings are not carried over.

## Removing

Hold the app in the app list > **Uninstall**.
