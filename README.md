<p align="center"><img src="docs/logo.png" width="180" alt="FloatMonitor logo"></p>

<h1 align="center">FloatMonitor</h1>
<p align="center">A small, unofficial Onewheel App for Android and Wear OS. Created with Claude and GPT</p>

> **Status:** tested only on a Onewheel Pint with an Android phone and watch.
> Not affiliated with or endorsed by Future Motion.

## Features
- Speed and segmented battery gauge
- Trip and total distance, current, voltage, temperatures, headroom, ride mode
- Ride mode change (only while the wheel is stopped) and lights on/off
- Remembers your board ("Forget board" resets it)
- Phone: stays connected until swiped from recents or force stopped
- Watch: connects directly to the board; disconnects when you leave the app

## Supported boards
| Board | Firmware | Expected support |
|---|---|---|
| V1, Plus | Older stock versions | Should work |
| XR | Up to 4154 | Should work (unlock used from 4034) |
| XR | 4155+ | Uncertain, no voltage reading |
| Pint | 5000–5058 | Should work |
| Pint | 5059+ | Uncertain, no voltage reading |
| Pint X | Any | Uncertain, no voltage reading |
| GT | Stock | Not expected to work |
| GT | Patched with Rewheel | May work |
| Pint S, XR Classic, GT S-Series | Any | Unknown |

Only the Pint has been tested. "Should work" means expected from the code.

## Supported devices
| Device | Requirement | Module |
|---|---|---|
| Android phone | Android 12 or newer, Bluetooth LE | `app` |
| Wear OS watch | Wear OS 4 or newer, Bluetooth LE | `wear` |
| Wear OS 3 or older | Not supported | |
| iPhone, Apple Watch | Not supported | |

## Install
Download the APK from [Releases](https://github.com/skarodwex/FloatMonitor/releases) and install/sideload it on your device.

- **Phone:** open the APK and allow installing unknown apps if asked.
- **Watch:** sideload the watch APK, for example with `adb install` over Wireless debugging.

[View the VirusTotal report](https://www.virustotal.com/gui/file/26523a2eb84b71de3d52de580318bea282d93e00b71b6dd69ac3e1af6258f114?nocache=1)

SHA-256 of the scanned file:
`26523a2eb84b71de3d52de580318bea282d93e00b71b6dd69ac3e1af6258f114`

## Use
1. Close other Onewheel apps. The board accepts one connection, so use phone **or** watch.
2. Turn on only your board nearby for the first connection.
3. Open FloatMonitor and allow Bluetooth.

Speed is calculated from wheel RPM and current is approximate. Don't rely on either for safety.

## Credits
Protocol knowledge comes from community projects such as
[OWCE](https://github.com/OnewheelCommunityEdition/OWCE_App) and
[pOnewheel](https://github.com/ponewheel/android-ponewheel).
Code comes from Claude AI, logo from ChatGPT
