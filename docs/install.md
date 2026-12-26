---
title: How to set up a Samsung Gear VR on a non-Samsung phone
description: Step by step installation of Hellmet, OTG and permission settings, first start in the Gear VR SM-R324, and what to do when the headset is not detected.
---
# How to set up a Gear VR on a non-Samsung phone

**You need:** a Samsung Gear VR **SM-R324**, an Android 8.1+ phone with USB-C and USB OTG that fits the headset.

> Do **not** install Hellmet on a Samsung phone that still has the original Gear VR software: it would replace the original driver.

1. Download all three APK files from the [latest release](https://github.com/Steklorez/Hellmet/releases) and install them in order: `1-Hellmet`, `2-Hellmet-Horizon`, `3-Hellmet-SystemActivities`. Update over an older version without uninstalling.
2. Open Hellmet on the phone and allow what it asks for.
3. In the accessibility settings switch on **"Hellmet: headset buttons"**.
4. If the phone has an **OTG** switch, turn it on.
5. Put the phone into the headset. The first time Android asks about the "Gear VR" device: tick "open when connected" and press OK. After that Hellmet starts by itself.
6. In the shell open *Settings → Headset test and set-up* and check picture, buttons and touchpad.

**Gear VR Controller:** *Settings → Gear VR Controller*, then hold Home on the controller for 3 seconds. No Bluetooth pairing in the phone's settings is needed.

**Browser and voice typing** are in the second APK, so install all three.

**Notifications as cards:** on the Hellmet page of the phone press *Give access*. **Room view:** press Back twice on the home page; Hellmet asks for the camera the first time.

**Ordinary apps on the big screen** need a one-time set-up over Wi-Fi; Hellmet guides you through it.

## Play Protect blocks the installation

Google warns about any app from outside Google Play that asks for notification and accessibility access. Hellmet needs them to show notifications in VR and to use the headset buttons. It never saves your notifications or messages or sends them anywhere.

If you trust Hellmet, pause Play Protect (Google Play → your picture → Play Protect → settings), install it and turn Play Protect back on. This is at your own risk. To be extra safe, use a spare phone without personal data or bank apps.

## The headset is not detected

- Check OTG. Some phones switch it off when idle or after a reboot.
- Take the phone out and put it in again.
- Touchpad and keys stay silent until the sensor between the lenses is covered. That is normal when the headset is not worn.

## A game does not start

- Look it up in the [compatibility list](games.md).
- Many Gear VR games are 32-bit. Phones that run only 64-bit apps, such as the Pixel 7 and newer, cannot install them without a special rooted set-up.
- Start the game from the Hellmet shell. If it still does not start, tell us the game and the phone.
