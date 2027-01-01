---
title: Gear VR on Pixel and other Android phones - questions and answers
description: Does Gear VR work without a Samsung phone? Is root needed? Which Gear VR models and games work after Oculus closed its servers? Answers about Hellmet.
---
# Questions and answers

### Does the Gear VR work with a phone that is not a Samsung?
With Samsung's own software, no. With Hellmet, yes: it replaces the Samsung and Oculus software the headset needs. It is tested on Pixel 7, Pixel 8 Pro and iQOO Neo3 (both earlier versions).

### Which Gear VR models are supported?
Only the **SM-R324** (2017, USB-C, sold with the controller) has been tested.

### Does the Gear VR still work after Oculus shut down its servers?
Games that need nothing from the servers can run with Hellmet. Store purchases, multiplayer and downloads that depended on the servers do not work.

### Do I need root?
Not for the shell, 64-bit games and ordinary apps. Root is only needed to run **32-bit** games on phones that cannot run 32-bit apps, such as the Pixel 7 and newer.

### Can I run Oculus Go games?
Many of them. For every game you can choose whether Hellmet introduces itself as a Gear VR or an Oculus Go. Without a controller the headset touchpad takes its place where the game allows it. See the [list](games.md).

### Can I play Quest games?
Only as an experiment. Many free ones, made with VrApi or OpenXR, show their picture on a Pixel 7; this was checked on a desk, not played in the headset. There is no hand tracking or passthrough, some need a VR copy, some do not start. Meta does not support this. [Details](https://github.com/Steklorez/Hellmet#quest-games-an-experiment).

### Does the Gear VR Controller work?
Yes, over Bluetooth: *Settings → Gear VR Controller*, hold Home for 3 seconds. The new motion handling is experimental.

### Why do Joy-Con drift to the side in VR?
The sabres or rays slowly turn away or cross after a few minutes. **This is a limit of the Joy-Con's own motion sensor. Hellmet can reduce it, but not remove it.**

- The motion sensor in a Joy-Con (by its data an [LSM6DS3](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering/blob/master/imu_sensor_notes.md)) has a zero point that moves as it warms up, for example in your hand. The maker of these sensors gives [about 0.05° per second for every °C](https://community.st.com/mems-sensors-48/temperature-impact-over-gyroscope-zero-level-offset-36502), so a few degrees of warmth can turn the ray by several degrees a minute.
- A Joy-Con has no compass, so nothing tells it where "straight ahead" is. Other programs [see the same drift](https://github.com/matiaspalmac/everything-imu), and people who use Joy-Con for VR [write about resetting every 5 minutes](https://steamcommunity.com/app/1366950/discussions/0/3039354010654873086).
- Controllers made for VR are corrected all the time by cameras. A Joy-Con is not.

**What helps:** hold L + R with both hands pointing straight ahead: this resets the ray. Before playing, warm the controllers in your hands for a couple of minutes, then leave them still on a table for 10 seconds.

### Can I play PC VR games?
The ALVR and VRidge clients open and wait for a PC server, but streaming a game has not been tested. Moving through the room by the phone's camera works only in games on the phone, not in PC games.

### Can I watch YouTube or films?
Yes: films in the built-in player (Files tab), YouTube in the browser of the shell, in VR players such as SKYBOX if your phone can run them, or in ordinary Android apps on the big virtual screen. The big screen can also show 3D films (side by side or over-under): hold Back → *Screen* → *3D*.

### Why does the picture feel "rubbery" when I turn my head?
Samsung phones flash the screen for a very short time in headset mode. Other phones keep each frame lit longer, which the eye sees as blur.

### Does it work on Samsung phones?
Do not install it over the original Gear VR software. It uses the same package name, because games look for it, and would replace the original driver.

### Why does it want the camera, the microphone and notifications?
To show you the room, to follow your steps in Quest games if you turn that on, to type by voice and to show notifications in the headset. You can say no to each. Speech is recognised by the phone's own service, usually Google. [Details](https://github.com/Steklorez/Hellmet#what-the-new-features-see).

### Does Hellmet collect data?
For the author, only if you agree. Hellmet asks once whether it may send one anonymous record a day: Hellmet version, phone model, Android version and a few similar facts. No list of games, no times, no place, no files. Nothing is sent before you press "Send", and you can switch it off at any time. [Full text](https://github.com/Steklorez/Hellmet#anonymous-statistics).

### Is it free? Is the source open?
It is free and without ads. The source is not published yet.
