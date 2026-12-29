# 15 - MVP Scope (Version 1)

## Maqsad
Pehli release chhoti, mukammal aur crash-free ho.
Bara plan baad mein, pehle woh cheez jo asal mein
chalti ho aur log use kar saken.

## MVP Definition (v1 mein sirf ye)
- Local file playback: MP4 aur MKV (H.264 / H.265)
- Play / Pause / Seek (aage peeche)
- External SRT subtitle load karna
- Subtitle customization: size, color, position, outline
- Subtitle delay adjust (+/- ms)
- Resume position (jahan chhoda, wahi se shuru)
- Basic file browser (folder se video chuno)
- Volume + brightness gesture (left/right swipe)
- Dark theme, saaf player screen

Bas. Is se zyada v1 mein nahi.

## MoSCoW

### Must Have (v1 lazmi)
- MP4/MKV playback, Media3/ExoPlayer engine
- Play/pause/seek, speed 0.5x-2x
- SRT subtitle + customization + delay
- Resume position + recent files list
- Crash-free playback (malformed file par hang na ho)

### Should Have (v1.1, MVP ke foran baad)
- ASS/SSA subtitle (libass)
- Audio track switch (MKV multi-audio)
- Equalizer (10-band)
- PiP mode + background audio
- Playlist (simple)

### Could Have (v2)
- Network streaming (HTTP/HLS)
- Subtitle download (OpenSubtitles)
- Smart library, search, thumbnails
- Chromecast
- A-B repeat, bookmarks, snapshot

### Won't Have (abhi nahi, park kar diya)
- 360 video / VR
- AI upscaling
- Cloud integration (Drive/Dropbox)
- SMB/NAS browsing
- Streaming output (server mode)
- Encrypted DVD (libdvdcss) - qanooni risk, hamesha ke liye out

## Success Criteria (MVP pass kab hoga)
- 20 test videos (MP4/MKV, alag sizes) bina crash chalen
- Subtitle size/color change foran apply ho, restart na chahiye
- App band kar ke dobara kholo to video wahi se resume ho
- 2 GB RAM wale phone par bhi 720p smooth chale
- Crash-free rate 99% se upar (apni testing mein)

## Week by Week Plan (solo / chhoti team)
- Week 1: Project setup, Media3 player, ek video chalana
- Week 2: File browser + recent files + resume position
- Week 3: SRT subtitle parser + overlay rendering
- Week 4: Subtitle customization screen + delay
- Week 5: Gestures (volume/brightness/seek) + polish
- Week 6: Testing (test corpus, low-RAM phone), bug fix
- Week 7: Beta APK, 5-10 logo ko test karwana
- Week 8: Feedback fix, v1 release

Note: Ye waqt tab hai jab roz kuch ghantay diye jayen.
Part-time ho to double samjho. Jhootay waaday nahi.

## v3 mein MVP mein shamil (final)
- Recent files list, Room DB mein saved
- File selection: sirf SAF File Picker
  (ACTION_OPEN_DOCUMENT), koi storage permission nahi
- Left vertical swipe = brightness, right = volume
- Subtitle outline thickness aur color customization
- Playback speed 0.5x se 2.0x
- SRT encoding: UTF-8 + UTF-16 + Windows-1256 fallback
- Subtitle delay ±5000ms, 50ms step
- English UI + Open Source Licenses screen
- Responsive layout har device par
  (19-Responsive-Design.md), MVP ke andar, baad mein nahi
- App: SparkPlayer, package com.sparkplayer.app
  minSdk 26, targetSdk 35
