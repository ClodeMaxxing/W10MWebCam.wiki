# Power and Heat

Encoding 4K video all day is hard work for a 2015 phone. W10MWebCam 1.1 brought over the power and heat handling that
was developed for its siblings (W10MSecurityCam, which runs for days, and W10MDashcam, which runs in a hot car), so it
can tell you what is happening instead of quietly draining or overheating.

![Power section on the phone](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MWebCam/images/phone-power.png)

## The problem: a PC USB port is often not enough

A PC's USB port typically supplies 0.5-0.9 A. The Lumia 950 encoding 4K can use more than that, so the phone may say
**Charging** while the battery still goes down. On W10MSecurityCam the 950 was measured reporting "Charging" while
7-10 W came out of the battery on a PC port at 4K. A **2 A (10 W) or better charger** keeps up: plug the phone into a
powered USB hub or a USB-C dock that passes both data and power, or use a lower resolution.

## What the app does about it

| Feature | From | What it does |
|---|---|---|
| **Screensaver** (the former *Black screen while streaming*) | LumiaCam | The OLED screen goes black at minimum brightness, which costs almost nothing. On by default. Tap for 15 s of controls. |
| **No preview while streaming** | W10MSecurityCam | Keeping the camera picture running behind the screensaver doubled the app's CPU, so the preview only runs when wanted (*Preview on always* under Power is the opt-in). |
| **Power readout** | W10MSecurityCam | Watts into the battery (charging) or the phone's draw (on battery): the *Into battery* / *Battery draw* tile. A 5-minute average that restarts whenever the charging state changes, so it needs a few minutes. Logged once a minute; full text under *Details and log*. |
| **Charger insufficient** notice | W10MDashcam | Amber notice when the battery drains although the phone says *Charging*. |
| **Heat detection** | W10MSecurityCam | See below. The *Temp* tile and a red notice. |
| **Heat protection** (the former *Lower to 1080p if the phone overheats*) | W10MSecurityCam | On by default since 1.4.1: the full set, see below. Since 1.4.4 it asks before it goes off. |
| **When unplugged, stop streaming after** | W10MDashcam | Optional, *Never* by default. See below. |
| **Flashlight off after 30 s** | W10MSecurityCam | The LED heats the phone and can't be dimmed on the 950. |
| **Image stabilization off** | W10MSecurityCam | For a fixed mount: less processing and heat (under Camera). |

## Heat

Windows 10 Mobile gives apps **no temperature reading**, and the frame rate doesn't show heat either. What does show it:
when the battery gets too hot, **Windows pauses charging**. So when charging pauses for **20 s** on a charger Windows calls
*adequate*, below 95 %, the app takes the battery as hot:

- the **Temp** tile reads *Paused*, then *Hot*, and a red notice explains;
- with **Heat protection** on, it sets in (*Protect* on the tile, a chime and a vibration): the stream drops to
  **1080p at 6 Mbps**, the screensaver goes on, the preview and stabilization are switched off and the flashlight is
  locked, and the greyed controls and the settings page say so. It goes back to your settings (with a short chime)
  once charging has resumed for 30 s and at least 3 minutes have passed. Your saved settings are never changed, so a
  restart comes back with them.
  It also ends when the battery is full and resting on the charger, and at once when you switch Heat protection off.

Since 1.4.1 the option is **on by default**, as in W10MSecurityCam and W10MDashcam. Switch it off if a recording must
never change resolution on its own: the app asks first (a hot phone on a weak charger then drains until it dies), and a
hot phone afterwards gets a distinct **HOT, no protection** warning (the Temp tile, a red line under the switch, the
settings page, the log, a chime) and nothing else.

To keep it cool: take the phone out of its case, keep it out of the sun and away from the PC's exhaust, stand it so air
reaches the back, and use 1080p for long calls (4K is rarely needed for a video call).

## Running on battery

A full Lumia 950 battery lasts a while at 1080p, much less at 4K. **When unplugged, stop streaming after** (30 s, 1, 2
or 5 min; *Never* by default) protects the battery when you pull the cable at the end of a call: a countdown appears on
the screen (it lifts the black screen), and the stream stops when it ends. **Keep streaming** skips it once. The stream
starts again when power comes back while the app is open.

## Reading the numbers

- *Into battery +2.5 W*: the charger keeps up, with 2.5 W to spare.
- *Into battery -1.2 W* plus the amber notice: the charger falls short; the battery is draining slowly.
- *Battery draw 4.1 W*: on battery, the whole phone uses about 4 W.
- *measuring*: the 5-minute average has just restarted.

While charging, the phone's own use can't be measured (only the net flow into the battery). To see power over hours,
switch on the [[Stats Page]].
