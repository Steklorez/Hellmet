> [!NOTE]
> **Since 0.10 `SystemActivities` contains Hellmet's own fonts, icons and sounds** instead of the Meta / Oculus files. Games that used to ask for a "system update" or showed menus without text should now start. Checked with several games; if you see a menu without text, please report it in the [Hellmet thread on 4PDA](https://4pda.to/forum/index.php?showtopic=1132115&view=findpost&p=146602471) (in Russian).

<p align="center"><img src="assets/hellmet-logo.png" width="520" alt="Hellmet"></p>

<h1 align="center">Hellmet</h1>

**English** | [Русский](README.ru.md)

**Use a Samsung Gear VR (SM-R324) headset on Pixel and other non-Samsung Android phones, without any Samsung software.**

[![Latest release](https://img.shields.io/github/v/release/Steklorez/Hellmet?include_prereleases)](https://github.com/Steklorez/Hellmet/releases)
[![Downloads](https://img.shields.io/github/downloads/Steklorez/Hellmet/total)](https://github.com/Steklorez/Hellmet/releases)

### [⬇ Download Hellmet (APK)](https://github.com/Steklorez/Hellmet/releases)

<p align="center"><img src="assets/overview.png" width="900" alt="Hellmet screenshots"></p>

<p align="center"><sub>Hellmet 0.10 on a Pixel 7 (the language follows the phone). Hellmet shows the games installed on your phone; games are not included. How it works: install Hellmet → insert the phone into the headset → pick games with gaze and touchpad → play in VR.</sub></p>

Hellmet is a driver that makes the **Samsung Gear VR SM-R324** headset work on **non-Samsung Android phones** (Pixel, iQOO and other Android devices). On a Samsung phone the headset needs Samsung's own software stack plus the Oculus runtime; Hellmet replaces it with an independent implementation, so you can run **Gear VR on a Pixel** and other phones, and play old **Oculus Gear VR games** built on the **Oculus Mobile SDK (VrApi)**.

> This is an independent, unofficial project. It is not affiliated with Samsung, Meta or Oculus.

**Guides:** [Installation](docs/install.md) · [Game compatibility](docs/games.md) · [Questions and answers](docs/faq.md) · [How it works](docs/how-it-works.md)

> [!IMPORTANT]
> **Update to 0.12.1.** Up to 0.12 Hellmet could press "Allow" in the permission question of any app, even without the headset, and wrote notification texts into its log. Found in the code, no known case. After updating, look through the permission manager in your phone's settings. [What was wrong](CHANGELOG.md).

## New in 0.12

- ⏸ **Pause when you take the headset off:** games, videos and sound stop and go on when you put it back on. You can switch it off in the settings.
- 📊 **Anonymous statistics, only if you agree:** they show which phones Hellmet runs on. [What is sent](#anonymous-statistics).
- 🛠 **Fixed:** YouTube and some other apps stayed black on the big screen; old games could get the worn / taken-off state the wrong way round.

**In 0.11:** Russian and English, 3D films on the big screen, lying-down mode, phone check, smoother recentering.

All changes: [CHANGELOG](CHANGELOG.md).

## Features

- 3D VR shell: home, games, apps, settings; control by gaze, touchpad or controller ray.
- Menu over any game (long Back or short Home): recenter (the big middle button: look straight ahead and press), screenshot, volume, brightness, exit.
- Low-latency head tracking.
- Headset touchpad, Back and Home buttons, side volume keys.
- Old VR games built on the Oculus Mobile SDK (VrApi) and VR video players such as SKYBOX.
- Regular 2D Android apps and 3D films (side by side, over-under) on a "big screen".
- Lying-down mode and a check whether the phone suits the headset.
- Oculus Go apps: without a controller the headset touchpad takes its place.
- Gear VR Controller (connects over Bluetooth LE from the settings); the new motion handling is experimental.
- Gamepads.
- Lens and picture-size setup, plus a headset test scene.

## Requirements

- A Samsung Gear VR SM-R324 headset and a phone with USB-C and USB OTG (host mode) support.
- 64-bit phones run 64-bit games. Old 32-bit games need a phone with 32-bit support (for example Android 13 or lower) or a special rooted setup.
- A modern Android version (on Android 14+ the system shows warnings about old apps; the driver dismisses them automatically inside the headset).

## Installation

1. Download the APK from [Releases](https://github.com/Steklorez/Hellmet/releases) and install it (allow installs from unknown sources; on some phones the installer asks you to confirm "I understand..." and "Continue installation").
2. Open the accessibility settings and enable the **"Hellmet: headset buttons"** service (it is needed for the headset buttons and for dismissing system dialogs).
3. Insert the phone into the headset. Allow access to the USB device on first connection.
4. For a desk test without wearing the headset, cover the proximity sensor between the lenses (for example with tape): while it is uncovered the headset stays silent and the touchpad and buttons do not work. In normal use nothing needs to be covered.
5. For first-time setup, open "Settings" in the shell and run "Headset test and setup".

## Anonymous statistics

At the first start of the new version Hellmet asks whether it may send one anonymous record a day. Nothing is sent until you press "Send"; without it everything works the same. The record holds: Hellmet version, phone maker and model, Android version, 64 or 32 bit, phone language, refresh rate, whether a headset was connected, whether the big screen was opened, the day of the first and the last sending. It is kept under a random number that is not linked to your name, account or phone. There is no list of games or apps, no times, no place, no files. Why: to see which phones Hellmet is needed on and what to fix first; the author may publish totals. The data is kept in Google Firebase; Google sees the IP address during sending and keeps it for a few weeks, it does not get into the statistics. The author deletes records that were not updated for 400 days. You can switch it off at any time at the bottom of the Hellmet page on the phone or in the settings of the VR menu: the data of this install is erased from the server at once, or the next time Hellmet is opened with internet. Switch it off before uninstalling: afterwards your record cannot be recognised. Responsible for the data: the author of Hellmet (Steklorez), questions through GitHub Issues.

## Tested phones

- Google Pixel 7
- Google Pixel 8 Pro (earlier versions)
- iQOO Neo3

Compatibility with other phones is not guaranteed.

## Known limitations

- Non-Samsung screens have full persistence, so head motion can feel "rubbery". Samsung phones strobe the display in headset mode; other panels do not.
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
