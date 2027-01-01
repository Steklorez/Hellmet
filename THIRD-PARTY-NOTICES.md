# Work of others that comes with Hellmet

## Filter lists of the browser

(unchanged files in the Hellmet Browser package; newer ones are fetched by the program from the same addresses)

- EasyList and EasyPrivacy. The EasyList authors (https://easylist.to/). https://easylist.to/easylist/easylist.txt, https://easylist.to/easylist/easyprivacy.txt
  Used under Creative Commons Attribution-ShareAlike 3.0 Unported: https://creativecommons.org/licenses/by-sa/3.0/
  (the authors also offer GNU GPL version 3 or later)

- RU AdList, addition to EasyList ("RU, UA, UZ, KZ"). The RU AdList authors (https://forums.lanik.us/viewforum.php?f=102). https://easylist-downloads.adblockplus.org/ruadlist.txt
  Creative Commons Attribution 3.0 Unported: https://creativecommons.org/licenses/by/3.0/

The authors of the lists have nothing to do with Hellmet and do not endorse it.

## Program libraries

- AndroidX WebKit (androidx.webkit). Copyright The Android Open Source Project. Apache License 2.0
- ARCore SDK for Android (com.google.ar:core 1.58.0: classes and libarcore_sdk libraries, unchanged). Copyright Google LLC. Governed by the [ARCore Additional Terms of Service](https://developers.google.com/ar/develop/terms), not by an open licence. Google Play Services for AR itself is not included
- OpenXR headers (interface definitions compiled into libhellmetxr.so). Copyright (c) 2017-2025 The Khronos Group Inc. https://github.com/KhronosGroup/OpenXR-SDK  Apache License 2.0 (or MIT)
- apksig. Copyright The Android Open Source Project. Apache License 2.0
- AndroidHiddenApiBypass. Copyright LSPosed. https://github.com/LSPosed/AndroidHiddenApiBypass  Apache License 2.0
- libadb-android. Copyright 2021 Muntashir Al-Islam. https://github.com/MuntashirAkon/libadb-android  Used under the Apache License 2.0
- spake2-java (classes io.github.muntashirakon.crypto and libspake2.so, unchanged). Copyright 2021 Muntashir Al-Islam. https://github.com/MuntashirAkon/spake2-java
  GNU Lesser General Public License 3.0. The source is at that address.
- Bouncy Castle. Copyright The Legion of the Bouncy Castle Inc. (https://www.bouncycastle.org)
  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction,
  including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so,
  subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
  IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH
  THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
- Noto Sans (letters of the VR menu for old games). SIL Open Font License 1.1, text in the SystemActivities package

- smbj 0.15.0, asn-one 0.6.0. Copyright Jeroen van Erp and contributors. https://github.com/hierynomus  Apache License 2.0
- MBassador 1.3.2. Copyright (c) 2012 Benjamin Diedrichsen. SLF4J API 2.0.18. Copyright (c) 2004-2022 QOS.ch Sarl. MIT License
- edge264 (3D discs). https://github.com/tvlabs/edge264  BSD 3-Clause, text in the Hellmet package

## Film player

Uses mpv and FFmpeg (LGPL), with libplacebo, FriBidi, libass, FreeType, HarfBuzz, libunibreak, dav1d and fast_float. Separate, replaceable libraries, built without GPL or non-free parts.
Sources, patches, build scripts and how to put your own libraries in: https://github.com/Steklorez/hellmet-media-libs/releases/tag/mpv-0.42.0-ffmpeg-9.1-1

The full texts of the Apache License 2.0, the LGPL 3.0 and the GPL 3.0 are inside the APKs, in assets/licences.

## ALVR Client (separate, optional app)

- ALVR client library 21.0.0-dev17 (nightly 2026.12.22), unchanged. Copyright (c) 2018-2019 polygraphene, (c) 2020-2024 alvr-org. https://github.com/alvr-org/ALVR  MIT License
- The Rust packages inside it, mostly MIT or Apache License 2.0; Symphonia (https://github.com/pdeljanov/Symphonia), unchanged, under Mozilla Public License 2.0

The full list with all licence texts is in the app under "Licences". ALVR Client is our own program: the authors of ALVR have nothing to do with it and do not endorse it. SteamVR is a trademark of Valve; Hellmet is not affiliated with Valve.
