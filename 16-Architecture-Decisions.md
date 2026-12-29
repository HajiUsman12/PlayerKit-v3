# 16 - Architecture Decisions

## Sab se bara faisla: Ek engine pehle

### Faisla
Version 1 mein sirf **Media3 (ExoPlayer)** engine hoga.
FFmpeg pehle din se nahi lagega.

### Kyun
- Do engine (ExoPlayer + FFmpeg) ek saath matlab:
  do guna bugs, do guna testing, sync ke maslay
- Media3 Android ka official player hai, hardware
  decoding (MediaCodec) khud sambhalta hai
- MP4/MKV ke aam codecs (H.264, H.265, AAC, MP3)
  Media3 mein pehle se chalte hain
- FFmpeg tab add hoga jab asal zaroorat pare:
  woh format jo Media3 na chala sake (maslan kuch
  purane AVI/WMV/DTS wale files)
- FFmpeg Media3 ke "FFmpeg extension" ke tor par
  lagega, alag doosra player nahi banega

### Kab FFmpeg add karna hai
- Jab users ki asal files Media3 par fail hon
- Pehle data dekho, andaza mat lagao
- License wala hissa pehle parho (17-Licensing-and-Store.md)

## Subtitle Architecture
- Subtitle layer video layer se bilkul alag (Overlay View)
- Zoom/pan sirf video par, subtitle apni jagah rahe
- v1: apna SRT parser (simple hai, khud likho)
- v1.1: ASS/SSA ke liye libass (styling ke liye)
- Subtitle settings ek hi jagah (DataStore) se aayen,
  har screen apni copy na rakhe

## Module Boundaries
app/
- player/      -> Media3 wrapper, playback state
- subtitle/    -> parser + overlay rendering
- library/     -> file browser, recent, resume (Room)
- ui/          -> Compose screens (Home, Player, Settings)
- settings/    -> DataStore, theme, subtitle prefs

Rule: ui/ seedha Media3 ko nahi chhedegi,
player/ ke through baat karegi. Is se engine
badalna asan rahega.

## State Management
- Ek hi PlayerState (playing/paused, position,
  duration, speed, subtitle delay)
- UI sirf state dekhti hai, khud hisaab nahi lagati
- Resume position har 5 second + pause par save ho
- Coroutines + Flow, main thread par heavy kaam nahi

## Android Version
- Minimum: Android 8.0 (API 26) - PiP ke liye bhi zaroori
- Target: latest stable API (Play Store ki shart)
- Low-end phone (2 GB RAM) test device lazmi rakho

[v3 mein ye faislay ho gaye hain, neeche dekho]

## v3 Final Faislay
- App ka naam SparkPlayer, package com.sparkplayer.app
- Simple packages: player/, subtitle/, library/,
  ui/, settings/
- Manual DI. Hilt aur Clean Architecture v1 mein nahi,
  zaroorat padi to baad mein socha jayega
- File access sirf SAF (ACTION_OPEN_DOCUMENT),
  koi storage permission nahi mangni
- Recent files Room DB mein
- Responsive layout Window Size Classes se
  (19-Responsive-Design.md)
