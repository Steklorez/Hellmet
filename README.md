> [!NOTE]
> **Since 0.10 `SystemActivities` contains Hellmet's own fonts, icons and sounds** instead of the Meta / Oculus files. Games that used to ask for a "system update" or showed menus without text should now start. Checked with several games; if you see a menu without text, please report it in the [Hellmet thread on 4PDA](https://4pda.to/forum/index.php?showtopic=1132115&view=findpost&p=146602471) (in Russian).

<p align="center"><img src="assets/hellmet-logo.png" width="520" alt="Hellmet"></p>

<h1 align="center">Hellmet</h1>

**English** | [Русский](README.ru.md)

**Use a Samsung Gear VR (SM-R324) headset on Pixel and other non-Samsung Android phones, without any Samsung software.**

[![Latest release](https://img.shields.io/github/v/release/Steklorez/Hellmet?include_prereleases)](https://github.com/Steklorez/Hellmet/releases)
[![Downloads](https://img.shields.io/github/downloads/Steklorez/Hellmet/total)](https://github.com/Steklorez/Hellmet/releases)

### [🛒 Hellmet on itch.io: name your own price (from $0)](https://steklorez.itch.io/hellmet)

### [⬇ Download Hellmet (APK)](https://github.com/Steklorez/Hellmet/releases)

<p align="center"><img src="assets/overview.png" width="900" alt="Hellmet screenshots"></p>

<p align="center"><sub>Hellmet 0.10 on a Pixel 7 (the language follows the phone). Hellmet shows the games installed on your phone; games are not included. How it works: install Hellmet → insert the phone into the headset → pick games with gaze and touchpad → play in VR.</sub></p>

Hellmet is a driver that makes the **Samsung Gear VR SM-R324** headset work on **non-Samsung Android phones** (Pixel, iQOO and other Android devices). On a Samsung phone the headset needs Samsung's own software stack plus the Oculus runtime; Hellmet replaces it with an independent implementation, so you can run **Gear VR on a Pixel** and other phones, and play old **Oculus Gear VR games** built on the **Oculus Mobile SDK (VrApi)**.

> This is an independent, unofficial project. It is not affiliated with Samsung, Meta or Oculus.

**Guides:** [Installation](docs/install.md) · [Game compatibility](docs/games.md) · [Questions and answers](docs/faq.md) · [How it works](docs/how-it-works.md)

> [!IMPORTANT]
> **Update from 0.12 or older.** Up to 0.12 Hellmet could press "Allow" in the permission question of any app, even without the headset, and wrote notification texts into its log. Found in the code, no known case. After updating, look through the permission manager in your phone's settings. [What was wrong](CHANGELOG.md).

## No Gear VR headset?

Hellmet works without one: **any box with lenses** will do, such as Cardboard or a "VR Box".

1. Install Hellmet and press **Without cable** on the phone.
2. Put the phone into the viewer. The phone's own sensors follow your head.
3. Control it by touching the screen, with a Bluetooth gamepad, or by looking.
4. Fit the picture to your lenses once, in the Hellmet settings.

## New in 0.16

- 🕹 **Joy-Con as two hands:** the left and right Nintendo Switch controllers in Quest games such as Beat Saber, sticks included.
- 🎮 **DualShock 4 as a pointer:** aim the ray with the gamepad itself. You can connect two controllers and choose the main one.
- 💻 **ALVR Client (a separate app, optional):** SteamVR games from your PC in your Gear VR. [How to set it up](https://steklorez.github.io/Hellmet/pc-vr.html).
- 📺 **Media servers of the home network (DLNA)** in the Files tab: network drives, Plex, routers.
- 🛠 **Fixed:** Russian subtitles inside mkv files, dragging a web video's time line with the ray; a likely cause of the menu hanging after a game is removed.
- 🕹 **0.16.7:** Joy-Con drift less: Hellmet allows for the sensor warming up in the hand and learns from your ray resets.
- 🧭 **0.16.6:** "straight ahead" creeps less; an even 60 frames when the phone is warm; the Gear VR Controller can be disconnected in a game; quicker ray reset for Joy-Con.
- 🎮 **0.16.5:** controllers do not lag any more; plus or minus of the Joy-Con pauses Beat Saber.
- 🕹 **0.16.2:** Joy-Con work in ordinary games too, both together as one gamepad (Minecraft, Pinball FX2 VR). [How to prepare Joy-Con](#joy-con), [why they drift](#why-do-joy-con-drift-to-the-side-in-vr).
- 🔧 **0.16.1:** the menu no longer freezes when the headset is plugged in with a Joy-Con or a gyroscope gamepad switched on; Joy-Con lag and drift less; you can choose the buttons that reset the ray.

## Joy-Con
1. Pair both controllers with the phone over Bluetooth.
2. Open Hellmet in the headset and agree to call the phone "Nintendo". Without this the hand lags. The old name can be brought back in the list of controllers.
3. Reconnect the controllers: press the small round button on the side briefly, then any other button.
4. Put both on a table for about 10 seconds with the headset on.

| Button | Gear VR and Go games | Quest games |
|---|---|---|
| A, B, X, Y | as printed | A and Y are A, B and X are B |
| Plus / minus | Start / Back | the game's menu |
| ZL, ZR | triggers | triggers |
| Home | Hellmet menu, 1 second resets the direction | the same |
| L + R, held | ray reset | ray reset |

### Why do Joy-Con drift to the side in VR?
The sabres or rays slowly turn away or cross after a few minutes. **This is a limit of the Joy-Con's own motion sensor. Hellmet can reduce it, but not remove it.**

- The motion sensor in a Joy-Con (by its data an [LSM6DS3](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering/blob/master/imu_sensor_notes.md)) has a zero point that moves as it warms up, for example in your hand. The maker of these sensors gives [about 0.05° per second for every °C](https://community.st.com/mems-sensors-48/temperature-impact-over-gyroscope-zero-level-offset-36502), so a few degrees of warmth can turn the ray by several degrees a minute.
- A Joy-Con has no compass, so nothing tells it where "straight ahead" is. Other programs [see the same drift](https://github.com/matiaspalmac/everything-imu), and people who use Joy-Con for VR [write about resetting every 5 minutes](https://steamcommunity.com/app/1366950/discussions/0/3039354010654873086).
- Controllers made for VR are corrected all the time by cameras. A Joy-Con is not.

**What helps:** hold L + R with both hands pointing straight ahead: this resets the ray. Before playing, warm the controllers in your hands for a couple of minutes, then leave them still on a table for 10 seconds.

## New in 0.15

- 📱 **No cable:** Hellmet follows your head with the phone's own sensors. For Cardboard and similar viewers, or a Gear VR with the phone not plugged in. Control by touching the screen, a Bluetooth gamepad, or by looking.
- 🔍 **Fit the picture to your lenses** by gamepad; the setting for Gear VR stays as it is.
- 🎨 **New phone screens** in the style of the headset menu.
- 🧾 **Crash records:** the last 20, only on your phone until you share one.

## New in 0.14

Many old VR players no longer start on new phones: they are 32-bit, and the phones are 64-bit only. So Hellmet now brings its own.

- 🎬 **Built-in film player:** 2D, 3D, 180° and 360°, nearly any video, sound and subtitle format; flat or curved screen that remembers its place and size.
- 📁 **Files:** films on the phone and on a computer in your home network.
- 💿 **3D disc images (.iso)** play directly (64-bit phone, Android 10 or newer).
- ✋ **Move the screen:** rest a finger on the touchpad and turn your head. Hold Home to bring it back.
- 🎮 **Player and Files by gamepad alone.**
- ℹ️ **About:** version and the official download link, one press on the version number.

## New in 0.13

- 🌐 **A browser inside the headset:** bookmarks, history, keyboard, 180° and 360° video, ad blocking on sites.
- 👀 **Look around without taking the headset off:** press Back twice on the home page to see the room through the phone's camera.
- 💬 **Notifications as a card**, in games too.
- ⌨️ **Keyboard and voice typing on the big screen**, and ordinary apps stay in the headset.
- 🔒 **Games and apps no longer get every permission they ask for.**
- 🔔 **A sign in the menu when a new version is out.**
- 🛠 **Fixed:** on Android 16 and newer some old games could close suddenly.

New permissions and data: [what the new features see](#what-the-new-features-see).

**In 0.12:** pause when you take the headset off, anonymous statistics only if you agree.

**In 0.13.1:** fixes for the browser (full screen, timeline, scrolling, less lag) and for the big screen; as an experiment, games made for Quest see the Gear VR Controller.

🎵 **Beat Saber 1.13.2 now starts** with the Gear VR Controller, in One Saber mode (so far tested only on a desk, on a Pixel 7). [How to set it up: Reddit](https://www.reddit.com/r/GearVR/comments/1yt8qqr/comment/19uoeop3cqx7m/).

All changes: [CHANGELOG](CHANGELOG.md).

## Features

- 3D VR shell: home, games, apps, settings; control by gaze, touchpad or controller ray.
- Menu over any game (long Back or short Home): recenter (the big middle button: look straight ahead and press), screenshot, volume, brightness, exit.
- Low-latency head tracking.
- Headset touchpad, Back and Home buttons, side volume keys.
- Old VR games built on the Oculus Mobile SDK (VrApi) and VR video players such as SKYBOX (if the phone can run them).
- Built-in film player and Files: films from the phone and from the home network, 2D, 3D, 180°, 360°, 3D disc images.
- Regular 2D Android apps and 3D films (side by side, over-under) on a "big screen".
- Browser: bookmarks, history, full-screen, 180° and 360° video, ad blocking by public filter lists.
- View of the room through the phone's camera, notifications as cards, voice typing.
- Lying-down mode and a check whether the phone suits the headset.
- Oculus Go apps: without a controller the headset touchpad takes its place.
- Gear VR Controller (connects over Bluetooth LE from the settings); the new motion handling is experimental.
- Gamepads.
- Lens and picture-size setup, plus a headset test scene.

## Requirements

- A Samsung Gear VR SM-R324 headset, or another viewer for the no-cable mode (needs a gyroscope in the phone; tried so far only in a Gear VR), and a phone with USB-C and USB OTG (host mode) support.
- 64-bit phones run 64-bit games. Old 32-bit games need a phone with 32-bit support (for example Android 13 or lower) or a special rooted setup.
- A modern Android version (on Android 14+ the system shows warnings about old apps; the driver dismisses them automatically inside the headset).

## Installation

1. Download the APK from [Releases](https://github.com/Steklorez/Hellmet/releases) and install it (allow installs from unknown sources; on some phones the installer asks you to confirm "I understand..." and "Continue installation").
2. Open the accessibility settings and enable the **"Hellmet: headset buttons"** service (it is needed for the headset buttons and for dismissing system dialogs).
3. Insert the phone into the headset. Allow access to the USB device on first connection.
4. For a desk test without wearing the headset, cover the proximity sensor between the lenses (for example with tape): while it is uncovered the headset stays silent and the touchpad and buttons do not work. In normal use nothing needs to be covered.
5. For first-time setup, open "Settings" in the shell and run "Headset test and setup".

### Play Protect blocks the installation

Google warns about any app from outside Google Play that asks for notification and accessibility access. Hellmet needs them to show notifications in VR and to use the headset buttons. It never saves your notifications or messages or sends them anywhere.

If you trust Hellmet, pause Play Protect (Google Play → your picture → Play Protect → settings), install it and turn Play Protect back on. This is at your own risk. To be extra safe, use a spare phone without personal data or bank apps.

## What the new features see

Hellmet has no server of its own for any of this. You can say no to each permission, everything else keeps working.

- **Browser.** Sites are opened directly from your phone, as in any browser. Search words go to the search engine you choose, DuckDuckGo at first. History is off until you switch it on; history, bookmarks and site logins stay on the phone and can be cleared in the browser's settings. Google's check for dangerous sites is on and can be switched off there. The camera and your location are never given to a site; the microphone only after your yes.
- **Ad blocking.** About once a week the browser fetches fresh filter lists from their official addresses, easylist.to and easylist-downloads.adblockplus.org. Nothing about the pages you open is sent there. Nothing is blocked on YouTube.
- **Voice typing.** The microphone is on only while the dot is lit. Speech is turned into text by the phone's own speech service, usually Google; if the phone can do it on the device, that is used first. Hellmet stores neither sound nor text.
- **Notification cards.** With notification access Hellmet can read the phone's notifications. It uses them only while the headset is on and does not store or send the texts. The game you are in receives the card as a finished picture. In the settings you can show only the app's name or switch cards off.
- **Room view.** The camera is on only while you look. Nothing is recorded or sent.
- **Permissions of games and apps.** If you have connected the big screen, Hellmet gives a VR game access to files and media before it starts: many old games do not run without it, and in VR nobody can answer Android's question. For the microphone and the camera it asks you first, separately for each game. Location, contacts, messages, calls, calendar and the like it never gives by itself. An ordinary app on the big screen gets nothing by itself: you answer Android's question. Up to 0.12.1 Hellmet gave an opened game or app everything it asked for; those permissions stay until you take them back in the phone's settings.
- **Files and player.** To see films on the phone Hellmet asks for access to all files; it only lists and plays what you open. Without it the films from your computer still work. The password of a computer you add is stored encrypted on the phone. Files, names and positions are not sent anywhere.
- **New version.** Once a day Hellmet asks GitHub for the newest version number; as with any connection, GitHub sees your IP address. Nothing else is sent and nothing is downloaded by itself. You can switch it off in the settings of the VR menu.

The filter lists and libraries of others, with their licences: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md).

## Anonymous statistics

Hellmet asks whether it may send one anonymous record a day. Nothing is sent until you press "Send"; without it everything works the same. The record holds: Hellmet version, phone maker and model, Android version, 64 or 32 bit, phone language, refresh rate; whether a headset was connected and whether the big screen, the no-cable mode, the film player, the browser, a gamepad and the Gear VR Controller were used; on how many different days Hellmet was used (1, 2-3, 4-7, 8-30, more than 30); how many crashes and hangs of its own it recorded in the last 7 days (0, 1, 2-5, 6 or more; no details of them); the day of the first and the last sending. If you said yes to version 0.12-0.15, the new items are sent only after you agree to them separately; otherwise the record stays as before. It is kept under a random number that is not linked to your name, account or phone. There are no names of games, films, sites or apps, no time of day, no place, no files. Why: to see which phones Hellmet is needed on and what to fix first; the author may publish totals. The data is kept in Google Firebase; Google sees the IP address during sending and keeps it for a few weeks, it does not get into the statistics. The author deletes records that were not updated for 400 days. You can switch it off at any time at the bottom of the Hellmet page on the phone or in the settings of the VR menu: the data of this install is erased from the server at once, or the next time Hellmet is opened with internet. Switch it off before uninstalling: afterwards your record cannot be recognised. Responsible for the data: the author of Hellmet (Steklorez), questions through GitHub Issues.

## Tested phones

- Google Pixel 7
- Google Pixel 8 Pro (earlier versions)
- iQOO Neo3 (earlier versions)
- Samsung Galaxy M31s and A32 4G, without a Gear VR, in a "VR Box" ([user report](https://github.com/Steklorez/Hellmet/issues/5), 0.16.1)

Compatibility with other phones is not guaranteed.

## Known limitations

- Hellmet is made for Gear VR and Oculus Go games. Quest games are only an experiment, and many will not start. Newer ones mostly use OpenXR, which is not supported yet, only planned.
- Non-Samsung screens have full persistence, so head motion can feel "rubbery". Samsung phones strobe the display in headset mode; other panels do not.
- 0.13 to 0.16.1 have not been run on iQOO Neo3 yet; on Pixel 8 Pro only the no-cable mode was tried. Lens fitting by gamepad and the last changes of 0.14 were checked on the desk only, not in the headset.
- Player: 3D discs show no subtitles of their own yet; some 4K films stand still for a few seconds after a jump.
- Of roughly 70 tested games, about 60 show a VR picture; some of them need a gamepad, internet/servers, game data files or PC streaming.
- About 10 games do not work: some use a very old built-in VR engine, some are missing data files. Results depend on the phone.
- iQOO Neo3: the lock screen covers the game, so unlock the phone before putting it into the headset.
- Old games do not run on 64-bit-only phones without 32-bit support.
- The Oculus Gear VR servers are gone, so purchases and online features of games that depend on them do not work.
- Some phones switch OTG off after some idle time or after a reboot; the headset is then not detected.

<details>
<summary><b>FAQ</b></summary>

**Do I need root?** No, not for the shell and 64-bit games. Root is only needed to run 32-bit games on phones without 32-bit support.

**The touchpad and buttons do not respond.** Make sure the "Hellmet: headset buttons" service is enabled and the proximity sensor between the lenses is covered (the headset is being worn).

**The headset is not detected after a reboot.** Make sure OTG is enabled and reconnect the headset.

**Where do I get games?** Hellmet does not contain or provide games.

</details>

## Legal

Use only with games and apps you own legally. Pirated content is neither provided nor supported. The repository contains no Samsung or Oculus files.

## Disclaimer

Hellmet is not affiliated with Samsung, Meta or Oculus; all names belong to their owners. The software is provided "as is", without warranty. Use at your own risk.

## Support the project

Hellmet is free and ad-free. If you want to say thanks for its development, you can make a one-off donation or subscribe. Thank you!

<table align="center">
<tr>
<td align="center" width="220"><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="assets/qr-yoomoney.png" width="160" alt="ЮMoney QR"></a><br><b>ЮMoney</b><br><sub>card or wallet</sub><br><br><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="https://img.shields.io/badge/ЮMoney-Donate-8B3FFD?style=for-the-badge" alt="ЮMoney"></a></td>
<td align="center" width="220"><a href="https://boosty.to/steklorez"><img src="assets/qr-boosty.png" width="160" alt="Boosty QR"></a><br><b>Boosty</b><br><sub>subscription or donation</sub><br><br><a href="https://boosty.to/steklorez"><img src="https://img.shields.io/badge/Boosty-Donate-F15F2C?style=for-the-badge&logo=boosty&logoColor=white" alt="Boosty"></a></td>
<td align="center" width="220"><a href="https://ko-fi.com/I3I0273OYI"><img src="assets/qr-kofi.png" width="160" alt="Ko-fi QR"></a><br><b>Ko-fi</b><br><sub>one-off donation</sub><br><br><a href="https://ko-fi.com/I3I0273OYI"><img src="https://img.shields.io/badge/Ko--fi-Donate-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Ko-fi"></a></td>
</tr>
</table>

<p align="center"><sub>Scan a QR code with another phone, or click the button to open the link here.</sub></p>

## Terms

Free to use. You may pass on the unchanged APKs with a link to this page; changed copies and sales are not allowed. Full text: [LICENSE](LICENSE.md). Uses mpv and FFmpeg (LGPL), [sources](https://github.com/Steklorez/hellmet-media-libs/releases/tag/mpv-0.42.0-ffmpeg-9.1-1).
