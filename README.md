<p align="center"><img src="assets/hellmet-logo.png" width="520" alt="Hellmet"></p>

<h1 align="center">Hellmet</h1>

**English** | [Русский](README.ru.md)

**Use a Samsung Gear VR (SM-R324) headset on Pixel and other non-Samsung Android phones, without any Samsung software.**
Hellmet is a free driver and VR shell: put the phone into the headset and play your old Oculus Gear VR games, watch films, browse.

> This is an independent, unofficial project. It is not affiliated with Samsung, Meta or Oculus.

### [⬇ Download Hellmet (APK)](https://github.com/Steklorez/Hellmet/releases)
### [🛒 Hellmet on itch.io: name your own price (from $0)](https://steklorez.itch.io/hellmet)

[![Latest release](https://img.shields.io/github/v/release/Steklorez/Hellmet?include_prereleases)](https://github.com/Steklorez/Hellmet/releases)
[![Downloads](https://img.shields.io/github/downloads/Steklorez/Hellmet/total)](https://github.com/Steklorez/Hellmet/releases)

[What you need](#what-you-need) · [Install](#installation) · [New in 0.17.1](#new-in-0171) · [Quest games](#quest-games-an-experiment) · [What does not work](#known-limitations) · [FAQ](#faq) · [Support](#support-the-project)

<p align="center"><img src="assets/overview.png" width="900" alt="Hellmet home page, list of games, menu over a game and settings"></p>

<p align="center"><sub>Hellmet 0.10 on a Pixel 7 (the language follows the phone). It shows the games installed on your phone; games are not included.</sub></p>

**Guides:** [Installation](docs/install.md) · [Game compatibility](docs/games.md) · [Questions and answers](docs/faq.md) · [How it works](docs/how-it-works.md)

## What you need

- A **Samsung Gear VR SM-R324** headset, or [any box with lenses](#no-gear-vr-headset).
- An **Android 8.1+** phone. For the Gear VR: USB-C with USB OTG (host mode), and a phone that fits the headset.
- **Your own games.** 64-bit phones run 64-bit games. Old 32-bit games need a phone with 32-bit support (for example Android 13 or lower) or a special rooted setup.

### No Gear VR headset?

Hellmet works without one: **any box with lenses** will do, such as Cardboard or a "VR Box".

1. Install Hellmet and press **Without cable** on the phone.
2. Put the phone into the viewer. The phone's own sensors follow your head.
3. Control it by touching the screen, with a Bluetooth gamepad, or by looking.
4. Fit the picture to your lenses once, in the Hellmet settings.

The no-cable mode needs a gyroscope in the phone; it has been tried so far only with the phone in a Gear VR.

## Installation

1. Download the APKs from [Releases](https://github.com/Steklorez/Hellmet/releases) and install **`1-Hellmet`, `2-Hellmet-Horizon`, `3-Hellmet-SystemActivities`**, in this order. Allow installs from unknown sources; some phones ask you to tick "I understand..." first. `4-ALVR-Client` is only for games from a PC.
2. Open Hellmet on the phone, allow what it asks for, and in the accessibility settings switch on **"Hellmet: headset buttons"** (for the headset buttons and for closing system dialogs).
3. Put the phone into the headset (switch OTG on first, if your phone has such a switch). Allow access to the USB device.
4. In the shell open *Settings → Headset test and set-up* and check the picture and the buttons.

Updating: install the new APKs over the old ones, without uninstalling. Close the big screen first.

**Do not install it on a Samsung phone that has the original Gear VR software:** Hellmet would replace the original driver.

> [!IMPORTANT]
> **Update from 0.12 or older.** Up to 0.12 Hellmet could press "Allow" in the permission question of any app, even without the headset, and wrote notification texts into its log. Found in the code, no known case. After updating, look through the permission manager in your phone's settings. [What was wrong](CHANGELOG.md).

<details>
<summary><b>Play Protect blocks the installation</b></summary>

Google warns about any app from outside Google Play that asks for notification and accessibility access. Hellmet needs them to show notifications in VR and to use the headset buttons. It never saves your notifications or messages or sends them anywhere.

If you trust Hellmet, pause Play Protect (Google Play → your picture → Play Protect → settings), install it and turn Play Protect back on. This is at your own risk. To be extra safe, use a spare phone without personal data or bank apps.

</details>

## New in 0.17.1

- ⚔ **Open Saber and Open Saber Plus with Joy-Con:** the sabers no longer tilt upwards, they point where the controller points. New in the Hellmet menu over a game (hold Home): *Controller tilt* with − and +, remembered for each game.
- 🏠 **Joy-Con Home in a game:** once = out to Hellmet, and once more = back into the game; twice = the scene straight ahead; held = Hellmet's menu. L + R straightens the controllers only.
- ⏸ **The game you left** waits on the home page with *Resume* and *Close*. Only one game stays open: starting another one closes the first.
- 🎮 **B is the game's own** in Quest games: holding it no longer opens Hellmet's menu. Plus and minus are the game's own menu.

The tilt, the new Home button and the one-game rule were checked on a Pixel 7 on the desk with simulated controllers, not with real Joy-Con in the headset yet.

### New in 0.17

- 🚶 **Room movement (experimental):** Quest games follow your steps, leaning and crouching by the phone's rear camera. Off until you say yes. You cannot see the real room: clear the space first, and stop if you feel unwell. [Room movement](#room-movement).
- 🎓 **Joy-Con:** a short lesson when they are first connected; Hellmet learns from your ray resets and corrects the drift.
- 🧪 **OpenXR games:** a first try. Many free Quest games show a picture; they were not played in the headset. [Quest games](#quest-games-an-experiment).

### Room movement
Checked on a **Pixel 7** only. This application runs on [Google Play Services for AR](https://play.google.com/store/apps/details?id=com.google.ar.core) (ARCore), which is provided by Google and governed by the [Google Privacy Policy](https://policies.google.com/privacy).

- You need a 64-bit phone that [supports ARCore](https://developers.google.com/ar/devices), Google Play Services for AR and the camera permission. Without them games run as before.
- The phone gets warmer; after some minutes the game may drop to 60 frames a second. Slight jerks are possible, and it may cause discomfort.
- It needs light: in a dark room the camera sees nothing.
- To change your answer: *More* on the game's card → *Room*, or *Settings* → *Room movement*.

## Quest games (an experiment)

Hellmet is made for Gear VR and Oculus Go games. Quest games are an extra, and an early one.

Since 0.17 many free Quest games, made with VrApi or OpenXR (among them games built with Unity, Unreal and Godot), **show their picture at about 90 frames a second on a Pixel 7**. This was checked on a desk, on the phone's screen: **they have not been played in the headset yet.** Meta and Samsung have nothing to do with this and do not support it. [Which games were tried](docs/games.md#quest-games-desk-checks).

- Some games close at once on anything but a Quest. They need a **VR copy**: Hellmet makes it on the phone and leaves the original as it is. It does not offer the copy for every game that needs it yet.
- **No hand tracking and no passthrough.** Games that need them are of no use here.
- Some do not start, show a black screen, stay on loading or stop at an account sign-in.
- Play with a [Joy-Con](#joy-con) pair, a Gear VR Controller or a gamepad. With Joy-Con B belongs to the game; Hellmet's menu opens when you hold Home.
- Joy-Con give only the rotation of the hands. Games where you move your hands through space, such as shooting a bow, are **not playable** with them.

## Features

- 3D VR shell: home, games, apps, settings; control by gaze, touchpad or controller ray.
- Menu over any game (long Back or short Home on the headset, Home held on the right Joy-Con): recenter (the big middle button: look straight ahead and press), screenshot, volume, brightness, exit.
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
- Nintendo Joy-Con as two hands in Quest games, as one gamepad in ordinary games; DualShock 4 as a pointer.
- Gamepads.
- Without a headset cable: the phone's own sensors follow your head (Cardboard and similar viewers).
- SteamVR games from your PC with the optional ALVR Client app: [set-up](https://steklorez.github.io/Hellmet/pc-vr.html) (not tested through to a running game).
- Experiments: Quest games, and room movement by the phone's camera in them.
- Lens and picture-size setup, plus a headset test scene.

## Joy-Con

1. Pair both controllers with the phone over Bluetooth.
2. Open Hellmet in the headset and agree to call the phone "Nintendo". Without this the hand lags. The old name can be brought back in the list of controllers.
3. Reconnect the controllers: press the small round button on the side briefly, then any other button.
4. Put both on a table for about 10 seconds with the headset on.

| Button | Gear VR and Go games | Quest games |
|---|---|---|
| A, B, X, Y | as printed | A and Y are A, B and X are B |
| Plus / minus | Start / Back | the game's own menu |
| ZL, ZR | triggers | triggers |
| Home, in a game | once: out to Hellmet; twice: the scene straight ahead; held: Hellmet's menu | the same |
| Home, in Hellmet | once: back into the game you left; twice or held: straight ahead | the same |
| L + R | ray reset | straightens the controllers only, the scene stays: hold 1 second or press twice (Beat Saber: hold) |

### Why do Joy-Con drift to the side in VR?
The sabres or rays slowly turn away or cross after a few minutes. **This is a limit of the Joy-Con's own motion sensor. Hellmet can reduce it, but not remove it.**

- The motion sensor in a Joy-Con (by its data an [LSM6DS3](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering/blob/master/imu_sensor_notes.md)) has a zero point that moves as it warms up, for example in your hand. The maker of these sensors gives [about 0.05° per second for every °C](https://community.st.com/mems-sensors-48/temperature-impact-over-gyroscope-zero-level-offset-36502), so a few degrees of warmth can turn the ray by several degrees a minute.
- A Joy-Con has no compass, so nothing tells it where "straight ahead" is. Other programs [see the same drift](https://github.com/matiaspalmac/everything-imu), and people who use Joy-Con for VR [write about resetting every 5 minutes](https://steamcommunity.com/app/1366950/discussions/0/3039354010654873086).
- Controllers made for VR are corrected all the time by cameras. A Joy-Con is not.

**What helps:** hold L + R with both hands pointing straight ahead: this resets the ray. Before playing, warm the controllers in your hands for a couple of minutes, then leave them still on a table for 10 seconds. Lay them down again right after playing: a new pair drifts clearly in its first game, and this is how Hellmet learns its warm zero.

## Older versions

<details>
<summary><b>What came in 0.13 to 0.16</b></summary>

### New in 0.16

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

### New in 0.15

- 📱 **No cable:** Hellmet follows your head with the phone's own sensors. For Cardboard and similar viewers, or a Gear VR with the phone not plugged in. Control by touching the screen, a Bluetooth gamepad, or by looking.
- 🔍 **Fit the picture to your lenses** by gamepad; the setting for Gear VR stays as it is.
- 🎨 **New phone screens** in the style of the headset menu.
- 🧾 **Crash records:** the last 20, only on your phone until you share one.

### New in 0.14

Many old VR players no longer start on new phones: they are 32-bit, and the phones are 64-bit only. So Hellmet now brings its own.

- 🎬 **Built-in film player:** 2D, 3D, 180° and 360°, nearly any video, sound and subtitle format; flat or curved screen that remembers its place and size.
- 📁 **Files:** films on the phone and on a computer in your home network.
- 💿 **3D disc images (.iso)** play directly (64-bit phone, Android 10 or newer).
- ✋ **Move the screen:** rest a finger on the touchpad and turn your head. Hold Home to bring it back.
- 🎮 **Player and Files by gamepad alone.**
- ℹ️ **About:** version and the official download link, one press on the version number.

### New in 0.13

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

</details>

All changes: [CHANGELOG](CHANGELOG.md).

## Known limitations

- Quest games are only an experiment, and many will not start: [details](#quest-games-an-experiment).
- Non-Samsung screens have full persistence, so head motion can feel "rubbery". Samsung phones strobe the display in headset mode; other panels do not.
- Joy-Con give only rotation: games that need the hands moved through space, such as bows, are not playable with them.
- Android 17: the movement of Joy-Con needs the big screen connection and Wi-Fi; not checked with real Joy-Con.
- Versions since 0.13 have not been run on iQOO Neo3 yet; on Pixel 8 Pro only the no-cable mode was tried. Lens fitting by gamepad and the last changes of 0.14 were checked on the desk only, not in the headset.
- Player: 3D discs show no subtitles of their own yet; some 4K films stand still for a few seconds after a jump.
- Of roughly 70 tested Gear VR and Go games, about 60 show a VR picture; some of them need a gamepad, internet/servers, game data files or PC streaming.
- About 10 of them do not work: some use a very old built-in VR engine, some are missing data files. Results depend on the phone.
- iQOO Neo3: the lock screen covers the game, so unlock the phone before putting it into the headset.
- Old games do not run on 64-bit-only phones without 32-bit support.
- The Oculus Gear VR servers are gone, so purchases and online features of games that depend on them do not work.
- Some phones switch OTG off after some idle time or after a reboot; the headset is then not detected.

## FAQ

**Do I need root?** No, not for the shell and 64-bit games. Root is only needed to run 32-bit games on phones without 32-bit support.

**The touchpad and buttons do not respond.** Make sure the "Hellmet: headset buttons" service is enabled and the proximity sensor between the lenses is covered (the headset is being worn). For a test on a desk, cover it with tape.

**The headset is not detected after a reboot.** Make sure OTG is enabled and reconnect the headset.

**Android warns that a game is old.** On Android 14 and newer it does; Hellmet closes these notices inside the headset.

**Where do I get games?** Hellmet does not contain or provide games.

**Something else?** [More questions and answers](docs/faq.md), or [report a problem or your phone](https://github.com/Steklorez/Hellmet/issues/new/choose).

## What the new features see

Hellmet has no server of its own for any of this. You can say no to each permission, everything else keeps working.

- **Browser.** Sites are opened directly from your phone, as in any browser. Search words go to the search engine you choose, DuckDuckGo at first. History is off until you switch it on; history, bookmarks and site logins stay on the phone and can be cleared in the browser's settings. Google's check for dangerous sites is on and can be switched off there. The camera and your location are never given to a site; the microphone only after your yes.
- **Ad blocking.** About once a week the browser fetches fresh filter lists from their official addresses, easylist.to and easylist-downloads.adblockplus.org. Nothing about the pages you open is sent there. Nothing is blocked on YouTube.
- **Voice typing.** The microphone is on only while the dot is lit. Speech is turned into text by the phone's own speech service, usually Google; if the phone can do it on the device, that is used first. Hellmet stores neither sound nor text.
- **Notification cards.** With notification access Hellmet can read the phone's notifications. It uses them only while the headset is on and does not store or send the texts. The game you are in receives the card as a finished picture. In the settings you can show only the app's name or switch cards off.
- **Room view.** The camera is on only while you look. Nothing is recorded or sent.
- **Room movement (experimental).** The rear camera is on only in a game for which you said yes, and a notification shows it with a "Turn off" button. It goes off when you take the headset off or leave the game. Hellmet neither stores nor sends the pictures. The tracking is done by Google Play Services for AR (ARCore). Google says it collects account or device identifiers, performance data and data on how ARCore is used; according to its documentation camera video is collected only with features Hellmet does not use. Google's [Terms](https://policies.google.com/terms) and [Privacy Policy](https://policies.google.com/privacy) apply. While it is on, other apps on the phone could read where your head is (numbers, no pictures), as they could always read which way it points.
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
- Redmi Note 9 and Samsung Galaxy M31s in a Gear VR SM-R324 ([user report](https://github.com/Steklorez/Hellmet/issues/5)). The Redmi fits well; the M31s is too thick and had to be forced in, so phones that are bigger or thicker will probably not fit.

Compatibility with other phones is not guaranteed.

## Support the project

Hellmet is free and ad-free. If you want to say thanks for its development, you can make a one-off donation or subscribe. Thank you!

<table align="center">
<tr>
<td align="center" width="200"><a href="https://ko-fi.com/I3I0273OYI"><img src="assets/qr-kofi.png" width="140" alt="Ko-fi QR"></a><br><b>Ko-fi</b><br><sub>one-off donation</sub><br><br><a href="https://ko-fi.com/I3I0273OYI"><img src="https://img.shields.io/badge/Ko--fi-Donate-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Ko-fi"></a></td>
<td align="center" width="200"><a href="https://github.com/sponsors/Steklorez"><img src="assets/qr-github.png" width="140" alt="GitHub Sponsors QR"></a><br><b>GitHub Sponsors</b><br><sub>monthly, via GitHub</sub><br><br><a href="https://github.com/sponsors/Steklorez"><img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a></td>
</tr>
<tr>
<td align="center" width="200"><a href="https://steklorez.itch.io/hellmet/purchase"><img src="assets/qr-itch.png" width="140" alt="itch.io QR"></a><br><b>itch.io</b><br><sub>pay what you want</sub><br><br><a href="https://steklorez.itch.io/hellmet/purchase"><img src="https://img.shields.io/badge/itch.io-Support-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="itch.io"></a></td>
<td align="center" width="200"><a href="https://boosty.to/steklorez"><img src="assets/qr-boosty.png" width="140" alt="Boosty QR"></a><br><b>Boosty</b><br><sub>subscription or donation</sub><br><br><a href="https://boosty.to/steklorez"><img src="https://img.shields.io/badge/Boosty-Donate-F15F2C?style=for-the-badge&logo=boosty&logoColor=white" alt="Boosty"></a></td>
</tr>
<tr>
<td align="center" width="200" colspan="2"><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="assets/qr-yoomoney.png" width="140" alt="ЮMoney QR"></a><br><b>ЮMoney</b><br><sub>card or wallet (Russia)</sub><br><br><a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src="https://img.shields.io/badge/ЮMoney-Donate-8B3FFD?style=for-the-badge" alt="ЮMoney"></a></td>
</tr>
</table>

<p align="center"><sub>Click a button to open the link here, or scan a QR code with another phone.</sub></p>

## Terms

Free to use. You may pass on the unchanged APKs with a link to this page; changed copies and sales are not allowed. Full text: [LICENSE](LICENSE.md). Uses mpv and FFmpeg (LGPL), [sources](https://github.com/Steklorez/hellmet-media-libs/releases/tag/mpv-0.42.0-ffmpeg-9.1-1).

## Legal

Use only with games and apps you own legally. Pirated content is neither provided nor supported. The repository contains no Samsung or Oculus files.

Since 0.10 the `SystemActivities` APK carries Hellmet's own fonts, icons and sounds instead of the Meta / Oculus files. If a game shows a menu without text, please [tell us](https://github.com/Steklorez/Hellmet/issues/new/choose).

## Disclaimer

Hellmet is not affiliated with Samsung, Meta or Oculus; all names belong to their owners. The software is provided "as is", without warranty. Use at your own risk.
