# 14 - Development Roadmap

Waqt solo / chhoti team ke hisaab se hai.
Part-time kaam ho to har phase double samjho.

## Phase 1: MVP (6-8 weeks) - PEHLI RELEASE
- [ ] Project setup, Media3/ExoPlayer player
- [ ] MP4/MKV local playback, play/pause/seek/speed
- [ ] File browser + recent files + resume position
- [ ] SRT subtitle + customization + delay
- [ ] Volume/brightness gestures, dark theme
- [ ] Test corpus + low-RAM phone testing
- [ ] Beta APK, 5-10 logo ka feedback
Milestone M1: MVP release. Is se pehle kuch aur nahi.
Tafseel: 15-MVP-Scope.md

## Phase 2: Subtitle + Audio/Video (4-6 weeks)
- [ ] ASS/SSA subtitle (libass)
- [ ] Audio track switch, equalizer, night mode
- [ ] Video adjustments (brightness/contrast waghera)
- [ ] PiP + background audio + notification controls
Dependency: Phase 1 ka subtitle overlay tayyar ho.

## Phase 3: Library + Streaming (5-7 weeks)
- [ ] Media library scan, search, playlists, history
- [ ] HTTP/HLS streaming, URL se chalana
- [ ] Subtitle download (OpenSubtitles, terms parh kar)
Dependency: Phase 2, aur Play Store policy check
(foreground service, permissions - 17 wali file).

## Phase 4: Polish + Store Release (3-4 weeks)
- [ ] Now Playing screen, Material 3 polish
- [ ] Gesture customization, themes
- [ ] Privacy policy, licenses screen, store listing
- [ ] Release: direct APK + Play Store dono ke liye ready (v3 final)

## Phase 5: Stability Hardening (har phase ke saath)
- [ ] Malformed file testing, fuzz testing
- [ ] Crash-free rate 99%+ barqarar rakhna
- [ ] Memory leak check
Note: Ye aakhir mein nahi, har phase ke saath chalega.

## Parked (bohat baad, shayad kabhi nahi)
- 360 video / VR, AI upscaling, cloud integration
- SMB/NAS, Chromecast, streaming output (server mode)
- FFmpeg extension sirf tab, jab asal files fail hon
- Encrypted DVD kabhi nahi (qanooni risk)

## Milestones
- M1: MVP release (Phase 1)
- M2: Subtitle + PiP mukammal (Phase 2)
- M3: Library + streaming (Phase 3)
- M4: Store release (Phase 4)

## v3 Update
- Responsive design MVP ke andar hai, aakhri phase nahi.
  Week 1 se hi Window Size Classes par layout banao,
  warna baad mein poori UI dobara likhni padegi.
- Testing matrix har release se pehle:
  chhota phone, bara phone, tablet, 2 GB RAM device
  (19-Responsive-Design.md)
- Release direct APK + Play Store dono ke liye ready,
  minSdk 26, targetSdk 35
