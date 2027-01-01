---
title: How Hellmet makes a Gear VR work without Samsung software
description: The parts of a Gear VR driver for non-Samsung phones - head tracking over USB, an own VrApi runtime, lens correction, late rotation and measured latency.
---
# How it works

A Gear VR is more than a plastic holder with lenses. It has its own motion sensor, touchpad, buttons and wear sensor, and talks to the phone over USB. On a Samsung phone the firmware and several Oculus apps handle that. On any other phone nobody does. Hellmet fills the gap:

1. **USB driver.** Reads the headset's motion sensor, touchpad, keys and wear sensor.
2. **VR runtime.** Old games were built with the Oculus Mobile SDK and expect its runtime, VrApi. Hellmet has its own implementation, 32- and 64-bit, that answers each game according to its SDK version. An experimental OpenXR runtime on top of it serves newer games.
3. **Picture.** Lens and colour-fringe correction, flat, curved, 360 and video layers, and placing the picture exactly over the lenses even if the phone shifts the game's window.
4. **Low delay.** The runtime predicts where the head will be and turns the finished frame once more just before it is shown. Measured on a Pixel 7 at 90 Hz: about 26.5 ms from head position to screen, about 17 ms for the last correction.
5. **Services.** Games ask Oculus services that no longer exist. Hellmet answers in the expected form, so games do not wait forever. Purchases stay empty.
6. **Shell.** A 3D home with games, apps and settings, and a menu over every game.

## What cannot be done

- **Walking around in Gear VR games:** the headset senses only rotation. In Quest games there is an experiment with the phone's camera ([room movement](https://github.com/Steklorez/Hellmet#room-movement)).
- **Samsung's short screen flash:** other phones do not let apps control the panel that way.
- **Old 32-bit games on 64-bit-only phones** without root.
