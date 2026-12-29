# 22 - AI Builder Instructions (Google AI Studio ke liye)

Ye file us AI builder ke liye hai jo is kit se SparkPlayer banaye ga.
Insaan developer bhi yehi stages follow kare.

## Sab se pehle ye parho
1. README.md, 00-Overview.md
2. 20-VLC-Feature-Inventory.md (134 features, checkbox list)
3. 21-Media-Library-and-Storage.md (library/storage spec)
4. 15-MVP-Scope.md, 16-Architecture-Decisions.md,
   19-Responsive-Design.md

## Anti-Bare-Player Rule (sab se ahem)
Sirf "Open Video File" button wali app = FAILURE. Pichli koshish
mein yehi hua tha. SparkPlayer khulte hi Video library dikhaye ga.
File picker sirf ek extra rasta hai, poori app nahi.
MVP ke tamam checkbox (20 wali file, [MVP] tier) tick hue baghair
kaam mukammal mat kaho.

## Legal hadd
- VLC/VideoLAN ka naam, logo, traffic cone icon copy mat karo.
- VLC ka code copy mat karo. Features apne code se banao.
- App: SparkPlayer, package com.sparkplayer.app, apna logo.

## Tay faislay (andaza mat lagao)
- Kotlin + Jetpack Compose, Media3/ExoPlayer engine pehle,
  FFmpeg baad mein extension ke tor par.
- Simple packages (player/, subtitle/, library/, ui/, settings/)
  + manual DI. Hilt/Clean Architecture v1 mein nahi.
- minSdk 26, targetSdk 35, English UI, dark + light theme.
- Speed 0.5x-2.0x, subtitle delay ±5000ms (50ms step),
  SRT encoding UTF-8 + UTF-16 + Windows-1256 fallback.
- Responsive: Window Size Classes, phone single-column,
  tablet two-pane, dp/sp, safe areas (19 wali file).
- Media permission READ_MEDIA_VIDEO (21 wali file ka flow),
  SAF picker fallback.

## Stages (isi tartib mein banao, stage skip mat karo)

### Stage 1: Library pehle
- Bottom navigation: Video, Browse, History, Settings.
- Permission flow, MediaStore scan, Video tab thumbnails ke saath,
  search, sort, grid/list toggle.
- Browse tab: folders, SD card, breadcrumb.
- Room DB: resume position, history/recent.
Stage ke aakhir mein batao: 20 wali file ke kaunse [MVP] checkbox
ho gaye, kaunse baqi hain.

### Stage 2: Player core
- Play/pause/seek, speed 0.5x-2.0x, aspect ratio modes
  (Best fit, Fit, Fill, 16:9, 4:3, Center), orientation lock,
  jump to time, repeat one/playlist, video playlist mode.
- Gestures: left swipe brightness, right swipe volume,
  horizontal swipe seek (time preview), double-tap sides 10s,
  double-tap center play/pause.
- Lock screen / notification controls (MediaSession),
  background audio, headset controls, pause on headset unplug,
  restore after multitasking.
Phir checkbox report do.

### Stage 3: Subtitles (SparkPlayer ki taqat)
- Embedded tracks chunna/disable, external SRT lagana,
  saath wali subtitle auto-load.
- Size, color, background, bold, outline thickness/color,
  position, delay, encoding selection.
- Audio + subtitle tracks ek hi sheet mein, multi audio track switch.
Phir checkbox report do.

### Stage 4: Settings aur polish
- Settings screens: Interface (theme), Video, Subtitle,
  Playback (resume behavior), Privacy (history clear),
  About + Open Source Licenses.
- Open from other apps (ACTION_VIEW intent), SAF open file.
- Tablet layout check, 2 GB RAM smoothness check.
Phir checkbox report do. MVP tab mukammal jab saaray [MVP]
checkbox tick hon.

### Stage 5 (v2, MVP ke baad)
Audio library (artists/albums/tracks/genres), playlists,
10-band equalizer, PiP, sleep timer, A-B repeat, lock controls,
subtitle download (OpenSubtitles terms parh kar), Chromecast,
USB OTG, network stream URL, shuffle, pinch zoom/crop.

### Later (abhi nahi)
SMB/NFS/FTP/SFTP/WebDAV/UPnP browsing, Remote Access,
Android TV, 360/HDR, video filters, passthrough, bookmarks.
Skip hamesha: encrypted DVD/libdvdcss, Plex, ringtone.

## Har stage ke baad lazmi report
1. Kaunsi screens ban gayin (Library, Browse, Player,
   Subtitle settings, Settings - sab ka naam lo).
2. 20 wali file ke tick hue checkbox ki list aur ginati
   (masalan MVP 41/58).
3. Kya baqi hai aur agla stage kya hoga.
4. Agar kuch kit mein saaf nahi, andaza mat lagao, sawal poochho.

## Screen checklist (ye sab hona lazmi hai)
- [ ] Video library screen (thumbnails, search, sort)
- [ ] Browse folders screen (internal + SD card)
- [ ] History/Recent screen (resume progress)
- [ ] Player screen (controls, gestures, aspect, speed)
- [ ] Track selection sheet (audio + subtitle)
- [ ] Subtitle settings screen (size/color/outline/delay)
- [ ] Settings screen (theme, playback, privacy, licenses)
In mein se koi screen ghayab ho to app adhoori hai.
