# 00 - Project Overview

## Vision
Ek aisa Android media player jo VLC ki universal format support
aur strong decoding ko inherit kare, lekin subtitle, UI aur
modern interaction mein VLC se aage ho.

## Core Pillars
1. Universal Support - Har format chale (VLC jaisa)
2. Subtitle Excellence - VLC se behtar subtitle system
3. Modern UI - Now Playing screen, smooth gestures
4. Stability - Crash-free, secure parsing
5. Streaming - Network streaming aur casting

## VLC se Difference (Hamara Edge)
| Feature | VLC | Hamara Player |
|---------|-----|---------------|
| Subtitle customization | Limited | Full |
| Now Playing screen | Nahi hai | Beautiful design |
| Gesture controls | Basic | Advanced |
| Crash prevention | Issues hain | Recursion limits |
| Subtitle translation | Nahi | Dictionary lookup |

## Target Platforms
- Android 8.0+ (API 26+)
- Android TV
- Chromebook

## Target User
- Android phone par local video chalane wala user
- Anime / drama subtitle ke saath dekhne wala,
  jise subtitle ka size, rang aur jagah apni
  marzi se set karna hai (VLC mein ye mushkil hai)
- Low/mid-range phone wala user, mehenga phone shart nahi

## MVP (Version 1) - Sirf Ye
- Local MP4/MKV playback (Media3/ExoPlayer)
- Play/pause/seek + speed control
- External SRT subtitle + full customization + delay
- Resume position + recent files
- Volume/brightness gestures, dark theme
Poori tafseel: 15-MVP-Scope.md

## Non-Goals (v1 mein bilkul nahi)
- Network streaming, SMB, Chromecast
- 360 video, AI upscaling, cloud
- Encrypted DVD (libdvdcss) - qanooni risk, hamesha out
- Do engine ek saath (FFmpeg baad mein, zaroorat par)

## Development Phases
Phase 1: MVP core playback + subtitle (pehli release)
Phase 2: Subtitle engine mukammal + audio/video filters
Phase 3: Network streaming + Library
Phase 4: Modern UI + Gestures + PiP
Phase 5: Stability hardening + Security
Har phase ki tafseel aur waqt: 14-Roadmap.md

## v3 Final Faislay (2026-12-29, sab tay hai)
- App ka naam: **SparkPlayer**, package `com.sparkplayer.app`
- minSdk 26, targetSdk 35, scoped storage compliant
- Release: direct APK + Play Store dono ke liye ready
- UI language: English. Open Source Licenses screen shamil hai
- Open-source ya closed-source: faisla baad mein
  (tab tak FFmpeg LGPL-only wali shart barqarar)
- Responsive design MVP ka hissa hai, baad ka kaam nahi
  (tafseel: 19-Responsive-Design.md)
