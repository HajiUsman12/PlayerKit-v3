# 02 - Subtitle Engine

## Maqsad
VLC se behtar subtitle experience dena. VLC ki kami:
font, size, position customization limited hai.

## Supported Subtitle Formats
- External: SRT, ASS, SSA, VTT, SUB
- Embedded: MKV internal, MP4 internal, DVD subtitles
- Teletext, Closed Captions

## Features (VLC se Advanced)

### 1. Full Customization
- Font family, size, weight, style
- Color (text, outline, shadow, background)
- Position (top, bottom, custom X/Y)
- Opacity, outline thickness
- Line spacing, margin

### 2. Real-time Sync
- Delay adjustment (millisecond level)
- Shortcut keys: G (delay -50ms), H (delay +50ms)
- Sync with audio track

### 3. Zoom-safe Rendering
- VLC ki problem: zoom karne par subtitle gayab
- Hamara solution: Subtitle layer ko video layer se alag rakhein
  (Overlay View pattern)

### 4. Translation aur Dictionary (Unique)
- Selected word par tap -> dictionary lookup
- Subtitle translation (online API optional)
- Subtitle search

### 5. Subtitle Download
- OpenSubtitles API integration
- Auto-match by filename/hash

## Technical Requirements
- Rendering: Custom View overlay (Canvas/OpenGL)
- Parsing v1: custom SRT parser (khud likho, simple hai)
- Parsing Phase 2: libass (ASS/SSA styling ke liye)
- Encoding: UTF-8, UTF-16 support

## Implementation Notes
- Subtitle View ko video SurfaceView ke upar alag rakhein
- Zoom/pan sirf video par apply ho, subtitle par nahi
- ASS styling ko respect karein, lekin user override allow karein

## VLC se Comparison
| Feature | VLC | Hamara |
|---------|-----|--------|
| Font/color/position | Limited | Full |
| Zoom-safe | Nahi | Haan |
| Translation | Nahi | Haan |
| Dictionary | Nahi | Haan |

## v3 Final Faislay
- Encoding: UTF-8 + UTF-16 + Windows-1256 fallback
  (Urdu/Hindi subtitle ke liye)
- Delay ±5000ms, 50ms step
- Outline thickness aur color customization v1 mein hai
- Subtitle overlay safe area ke andar rahega,
  notch/punch-hole se takrayega nahi
  (19-Responsive-Design.md)
