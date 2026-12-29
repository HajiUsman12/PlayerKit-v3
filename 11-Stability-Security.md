# 11 - Stability aur Security

## Maqsad
Crash-free aur secure player - VLC ki known issues fix.

## VLC ki Known Issues (Fix karne hain)

### 1. Infinite Recursion in Demuxers
- VLC ke MP4, AVI, ASF, MKV demuxers mein
  infinite recursion issue hai
- Malicious files stack overflow -> crash/hang
- Fix: Recursion depth limit (e.g., max 32 levels)
- Fix: File size validation before parse
- Fix: Timeout on parsing operations

### 2. Audio Track Switch Crash
- Kuch videos mein audio track change par
  player window band ho jata hai
- Fix: Track switch ko async karein
- Fix: Old decoder properly release karein
- Fix: State validation before switch

### 3. Zoom par Subtitle Gayab
- Fix: Subtitle layer alag rakhein (see 02-Subtitle-Engine.md)

## Security Measures

### 1. Malformed File Protection
- Container header validation
- Recursion depth limit
- Memory allocation limits
- Parse timeout

### 2. Network Security
- HTTPS enforcement
- Certificate validation
- No arbitrary code execution

### 3. Permission Handling
- Runtime permissions
- Scoped storage (Android 11+)
- No unnecessary permissions

## Testing Strategy
- Fuzz testing (malformed files)
- Stress testing (large files)
- Memory leak detection (LeakCanary)
- Crash reporting (Firebase Crashlytics)

## Technical Requirements
- Native code: FFmpeg with custom patches
- Crash reporting: Crashlytics / Sentry
- Testing: JUnit, Espresso, Fuzz

## Implementation Notes
- FFmpeg demuxers mein recursion limit patch karein
- Native crash handler implement karein
- Graceful degradation on errors

## VLC se Comparison
VLC mein ye issues documented hain.
Hamara player inhe fix karega - ye hamara
biggest differentiator hai.

## Concrete Testing Plan
- Test file corpus banao: 20-30 asal files
  (MP4/MKV, 360p se 1080p, multi-audio, bari file 2GB+)
- Malformed files: aadhi download hui file,
  ghalat extension wali file, khaali file,
  tooti hui SRT - app crash nahi, error dikhaye
- Urdu/Hindi SRT encoding test (UTF-8 aur purani encoding)
- Low-RAM device test: 2 GB RAM phone par 720p
  poori film, garam hona aur atakna note karo
- Har release se pehle poora corpus chalao,
  result ek sheet mein likho (pass/fail)

## Crash-Free Target
- Apni testing mein crash-free rate 99% se upar
- Release ke baad Crashlytics se asal rate dekho
- Crash aaye to pehle woh fix, naya feature baad mein
