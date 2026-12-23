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

## New in 0.10

Oculus shut down the Gear VR servers and Samsung abandoned the headset, but it is too early for it to retire. 0.10 is the biggest update so far: almost everything was reworked, from the shell to the way the picture is shown. Oculus Mobile SDK support is wider: each game gets answers that match its own SDK version, from the oldest ones to Oculus Go, and requests to the closed Oculus services no longer hang games.

- 🕹 **Oculus Go apps:** many already ran before, now Hellmet can identify itself to them as an Oculus Go.
- 🌌 **New 3D shell**, built from scratch.
- 🎯 **Quick settings right in the game:** volume, brightness, screenshot and Recenter, which puts the picture straight in front of you.
- ⚡ **The picture follows your head faster:** latency is about 1.5 times lower on some phones, and some old games run twice as smoothly.
- 👁 **The picture sits exactly over the lenses**, also in games where it used to be shifted.
- ↩ **Back and leaving games fixed:** no more black screen.
- 🧟 **InMind and When Aliens! Attack! are alive again.**
- 🎨 **Own fonts, icons and sounds:** no Oculus files inside.

All changes: [CHANGELOG](CHANGELOG.md).

## Features

- 3D VR shell: home, games, apps, settings; control by gaze, touchpad or controller ray.
- Menu over any game (long Back or short Home): recenter (the big middle button: look straight ahead and press), screenshot, volume, brightness, exit.
- Low-latency head tracking.
- Headset touchpad, Back and Home buttons, side volume keys.
- Old VR games built on the Oculus Mobile SDK (VrApi) and VR video players such as SKYBOX.
- Regular 2D Android apps on a "big screen".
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
2. Open the accessibility settings and enable the **"Hellmet: кнопки шлема"** (headset buttons) service (it is needed for the headset buttons and for dismissing system dialogs).
3. Insert the phone into the headset. Allow access to the USB device on first connection.
4. For a desk test without wearing the headset, cover the proximity sensor between the lenses (for example with tape): while it is uncovered the headset stays silent and the touchpad and buttons do not work. In normal use nothing needs to be covered.
5. For first-time setup, open "Settings" in the shell and run "Headset test and setup".

## Tested phones

- Google Pixel 7
- Google Pixel 8 Pro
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

**The touchpad and buttons do not respond.** Make sure the "Hellmet: кнопки шлема" (headset buttons) service is enabled and the proximity sensor between the lenses is covered (the headset is being worn).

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
