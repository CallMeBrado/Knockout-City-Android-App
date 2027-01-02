<div align="center">

<img src="docs/images/icon.png" alt="" width="120">

# Knockout City for Android

**The PC version of Knockout City, running on Android phones and tablets, online on the community's servers.**

![Platform](https://img.shields.io/badge/platform-Android%2012%2B-3EC98A?style=for-the-badge&logo=android&logoColor=white)
![Status](https://img.shields.io/badge/status-experimental-FFC933?style=for-the-badge)

[**Download**](https://github.com/CallMeBrado/Knockout-City-Android-App/releases) · [Tested devices](#tested-devices) · [What you need](#what-you-need) · [Install](#install) · [First launch](#first-launch) · [Settings](#settings) · [Help](#help) · [Privacy](#privacy)

</div>

---

> [!WARNING]
> **This is an experimental release.** The whole route, from getting the game ready to a full online match, has been done on one tablet so far (Samsung Galaxy Tab S9+). See the [tested devices](#tested-devices), expect problems on others, and please [report them](https://github.com/CallMeBrado/Knockout-City-Android-App/issues).

> [!IMPORTANT]
> **Anonymous logs and small pictures of the game are sent to the maintainer, and this is on by default.** The pictures can show player names and chat. [What they hold, and how to turn them off](TELEMETRY.md).

## How it works

The app holds no part of the game. You get the game's files from Steam with your own account, and the app then turns your copy into one that runs on your device. That happens **once** and takes a while: 17 to 36 minutes on the devices tested so far. Most app updates don't need it again.

- **Online play** on the community's [Pirate Radio](https://kocity.cc) servers, or on a private server
- **Touch controls or a controller**
- **Presets** for speed, for a sharper picture, or for long play without much heat
- **Tells you about new versions** when it starts

| Get the game | Download it |
| :---: | :---: |
| <img src="docs/images/get-the-game.png" alt="Choosing between full and lower textures"> | <img src="docs/images/download.png" alt="Steam sign-in with a QR code"> |
| **Getting it ready, once** | **Pick how it looks** |
| <img src="docs/images/getting-ready.png" alt="Progress while the game is made ready"> | <img src="docs/images/picture-choice.png" alt="FPS, Quality and Cool presets"> |
| **Sign in to play online** | **Pick a server** |
| <img src="docs/images/sign-in.png" alt="Sign-in with a QR code and six numbers"> | <img src="docs/images/servers.png" alt="List of servers"> |

These are the app's own start screens, with example players and servers.

## Tested devices

| | Galaxy Tab S9+ | Galaxy S25 FE | Galaxy S25 | Galaxy S22 | AYN Odin 3 |
| --- | --- | --- | --- | --- | --- |
| **Chip** | Snapdragon 8 Gen 2 | Exynos 2400 | Snapdragon 8 Elite | Snapdragon 8 Gen 1 | Dragonwing Q8 (CQ8725S) |
| **Memory** | 12 GB | 8 GB | 12 GB | 8 GB | 16 GB |
| **Textures** | Lower | Lower | Lower | Lower | Full |
| **Getting the game ready** | 18 minutes | 24 minutes | 17 minutes | 36 minutes | Not measured |
| **Hottest battery while getting ready** | 26 °C | 46 °C | 44 °C | 45 °C | Not measured |
| **Hideout** | Steady 90 fps (90 limit, 540p) | Steady 60 fps (60 limit, 900p), and 75 to 90 with a 90 limit | Mostly 100 to 120 fps (120 limit, 720p) | 45 to 60 fps at first, then 28 to 58 as it heats up (60 limit, 540p). Mostly 26 to 46 at 720p on a hot phone | Steady 60 fps (60 limit, 900p) |
| **Full match** | Mostly 60 to 75 fps, 42 at the lowest (540p) | Not tested yet | Not tested yet | Not tested yet | Mostly 100 to 120 fps, 94 at the lowest (120 limit, 900p) |

The speeds of the three phones come from short sessions of a few minutes at most, on phones that were still hot from getting the game ready. The tablet was tested with a build from just before the first release. The Odin 3's speeds come from a player's anonymous logs: about five and a half minutes of a *Team KO* match, with the device running hot.

Tried another device? [Tell us how it went](https://github.com/CallMeBrado/Knockout-City-Android-App/issues), with its model and the frame rate you saw.

## What you need

| | |
| --- | --- |
| **Device** | A fast 64-bit phone or tablet with Android 12 or newer. Made for recent high-end chips, such as the Snapdragon 8 series |
| **Memory** | 12 GB is best, with the lower textures. 8 GB works with them too, on the two phones tested so far. Full textures need 16 GB |
| **Free space** | About 21 GB with lower textures, or 27 GB with full textures (16 GB of memory or more) |
| **Steam** | A free account and the Steam app on a phone. The game is [free on Steam](https://store.steampowered.com/app/2915930/) |
| **Pirate Radio** | A free account, which you can make during setup. Not needed for private servers |

## Install

1. On your device, download the `.apk` file from the [releases page](https://github.com/CallMeBrado/Knockout-City-Android-App/releases).
2. Open it. Android asks whether your browser may install apps: allow it for this one.
3. Open **Knockout City** and follow the steps below.

**To update,** install the newer `.apk` over the old one. Don't uninstall the app first: that deletes the game's files, and you would have to download them again.

## First launch

Use Wi-Fi, and keep your device charging.

1. **Get the game.** Devices with less than 16 GB of memory use the lower textures. With 16 GB or more, you can pick lower or full textures. Lower textures run cooler. They come from Google Drive, or from the Internet Archive if Drive doesn't answer. Everything else comes from Steam.
2. **Sign in to Steam** by scanning the code with the scanner in the Steam app.
3. **Wait while the game is made ready.** Your device gets warm. Keep the app open. If it stops, open the app again, and it goes on where it stopped.
4. **Pick how it looks.** *Cool* is a good first choice.
5. **Sign in to Pirate Radio,** and enter the 6 numbers it shows.
6. **Pick a server.** The first time, the game downloads its own update and restarts.

## Settings

Tap the frame counter, or press **L3 and R3** together, to open the app's settings over the game. They hold the preset, a frame rate limit (30, 60, 90 or 120), the resolution, text size, camera speed, the frame counter and the anonymous logs. The game's own graphics options start low, with anti-aliasing off: change them in the game's settings.

| Preset | Aims for |
| --- | --- |
| **FPS** | Up to 120 fps, with a softer picture (540p) |
| **Quality** | 60 fps, starts at 720p, and you can raise the resolution |
| **Cool** | 60 fps for long play, at 720p |

Speeds on real devices are under [tested devices](#tested-devices). Long matches heat any device up, and the frame rate can drop with it.

## Help

| What you see | What to do |
| --- | --- |
| The download stops | Open the app again. Finished parts are kept |
| Steam refuses the game | Add it to your library from its [store page](https://store.steampowered.com/app/2915930/), then try again |
| Part of the game couldn't be made ready | Close other apps, check the free space, and try again |
| The game closes | Open it again. If it keeps happening, [open an issue](https://github.com/CallMeBrado/Knockout-City-Android-App/issues) with your device's model |
| The screen stays black after picking a server | Your device's graphics chip may not work with the game yet. Mali chips, as in many MediaTek Dimensity phones, are untested. Wait a minute for a message, and [tell us](https://github.com/CallMeBrado/Knockout-City-Android-App/issues) what it says |
| The game closes while it loads | Your device may have run out of memory. Get the [latest version](https://github.com/CallMeBrado/Knockout-City-Android-App/releases): with less than 16 GB of memory, it changes you to the lower textures. With 16 GB or more, go to the server list and pick *Picture*, then *Change the textures*, then *Lower textures* |
| It gets slow after a while | Your device is hot. Pick *Cool*, or set a lower frame rate limit |

## Privacy

- **Anonymous logs are on by default** and include pictures of the game. Logs, without pictures, start with the setup. [TELEMETRY.md](TELEMETRY.md) lists everything they hold. To turn them off: app settings, *More settings*, *Anonymous logs, pictures*.
- Your Pirate Radio sign-in is saved only on your device. **Sign out** on the server list removes it.

## Credits

- **Velan Studios** made Knockout City and released the Private Server Edition.
- **Pirate Radio / [kocity.cc](https://kocity.cc)** runs the community servers and accounts.
- **[Recomp-Framework](https://github.com/NightSightProductions/Recomp-Framework)** is what this version is built on.
- **LLVM, Capstone, Mesa's Turnip driver, libadrenotools, zlib and zstd** do much of the work inside. All licenses: [LICENSES.txt](LICENSES.txt).

## Legal

This is an unofficial fan project. It isn't affiliated with or endorsed by Velan Studios, Valve, Samsung or Pirate Radio. No game files are included: each player gets them with their own Steam account. Knockout City, its name and its artwork belong to Velan Studios. Rights holders can reach the maintainer by opening an issue.
