# CHANGELOG

## v3 (2026-12-29) - Faislay tay, responsive lazmi
Kya badla v2 (improved) se aur kyun:
- App ka naam tay: SparkPlayer, package
  com.sparkplayer.app. Kyun: naam ke baghair
  project shuru nahi hota.
- Saaray khulay sawal band: speed 0.5x-2.0x,
  simple packages + manual DI (Hilt/Clean out),
  SAF picker only (koi storage permission nahi),
  Recent files, brightness/volume gestures aur
  subtitle outline v1 mein, SRT encoding
  UTF-8/UTF-16/Windows-1256, delay ±5000ms,
  English UI, Open Source Licenses screen,
  minSdk 26, targetSdk 35, direct APK + Play Store
  dono ready. Kyun: AI/developer andazay na lagaye,
  kaam rukay nahi.
- Nayi file 19-Responsive-Design.md: Window Size
  Classes, phone single-column, tablet two-pane,
  dp/sp usool, safe areas, rotation, testing matrix.
  Kyun: Hasan ki shart hai app har device aur
  tablet resolution par perfect ho, aur ye MVP
  ke andar hai, baad ka kaam nahi.
- 08, 14, 15 update: responsive kaam MVP aur
  roadmap ke andar, aakhir mein nahi.
- 18 saaf kiya: ho gaye faislay alag, ab sirf
  monetization, open/closed source final, pehla
  user aur waqt ka budget khula hai.

## v2 (improved)

## Kya badla aur kyun

### Nayi files
- 15-MVP-Scope.md: Version 1 ka chhota, saaf scope.
  Kyun: asal plan itna bara tha ke kuch mukammal
  na hota. Ab pehli release 6-8 haftay mein mumkin hai.
- 16-Architecture-Decisions.md: Ek engine pehle
  (Media3/ExoPlayer), FFmpeg baad mein zaroorat par.
  Kyun: do engine pehle din se matlab bugs double.
- 17-Licensing-and-Store.md: FFmpeg LGPL/GPL, libass,
  codec patents, OpenSubtitles terms, Play Store policy.
  Kyun: ye hisaab pehle na ho to baad mein phanste hain.
- 18-Risks-and-Open-Questions.md: Top risks aur woh
  faislay jo Hasan ko karne hain (naam, open/closed
  source, Play Store ya APK, paisay ka model).

### Edited files
- 00-Overview: MVP definition, Non-Goals, target user add.
- 01-Format-Support: formats version ke hisaab se
  (v1/later), encrypted DVD (libdvdcss) hata diya
  qanooni risk ki wajah se, low-end phone ki haqeeqat add.
- 02-Subtitle-Engine: v1 mein apna SRT parser,
  libass Phase 2 mein. Pehle dono ek saath likhe thay.
- 11-Stability-Security: concrete testing plan add
  (test corpus, malformed files, low-RAM device,
  crash-free 99% target).
- 12-Modern-Features: parked ka note, ye sab bohat baad.
- 13-Tech-Stack: engine wali baat baqi files se mila di,
  FFmpeg v1 mein nahi, LGPL-only build ki shart add.
- 14-Roadmap: asal waqt, MVP milestone sab se pehle,
  360/AI-upscale/cloud parked, phases ki dependencies.
- README: naya index aur shuru karne ka rasta.

### Jo nahi badla
- Asal vision wahi hai: VLC se behtar subtitle,
  modern UI, crash-free player.
- Baqi feature files (03-10) waisi ki waisi hain,
  woh Phase 2-3 ka khazana hain, delete kuch nahi kiya.
