# 08 - UI-UX Design

## Maqsad
Modern, beautiful UI jo VLC se behtar ho.

## Key Screens

### 1. Home Screen
- Continue Watching row
- Recent files
- Folders quick access
- Search bar

### 2. Now Playing Screen (VLC ki kami)
- Large album/cover art
- Track/video title + metadata
- Play/Pause, Next/Prev, Seek
- Speed, subtitle, audio buttons
- Gesture area

### 3. Player Controls Overlay
- Auto-hide (3 seconds)
- Tap to show
- Lock button (accidental touch prevention)

### 4. Settings
- Subtitle settings (full customization)
- Audio settings (EQ, filters)
- Video settings (filters, decoding)
- Theme (dark/light/AMOLED)

### 5. File Browser
- Grid/List toggle
- Sort options
- Multi-select

## Design Principles
- Material Design 3
- Dark theme default
- Smooth animations (60fps)
- One-hand usability
- Accessibility (TalkBack support)

## Technical Requirements
- UI: Jetpack Compose (recommended) ya XML
- Images: Coil
- Animations: Compose animations

## Implementation Notes
- Now Playing screen mein cover art ke liye
  blur background effect (VLC se behtar look)
- Controls auto-hide with fade animation

## VLC se Comparison
VLC ki UI functional hai lekin dated.
Hamara: Modern Material 3, smooth animations,
better Now Playing screen.

## v3 Final Faislay
- UI language English, Open Source Licenses screen hai
- Har device par perfect layout lazmi hai:
  Window Size Classes compact/medium/expanded,
  phone single-column, tablet two-pane (list + player)
- Size sirf dp/sp mein, raw pixel kabhi nahi
- Video aspect ratio hamesha barqarar, letterbox theek hai,
  crop/stretch default mein kabhi nahi
- Controls aur subtitle safe area ke andar,
  notch/punch-hole, portrait aur landscape dono mein
- Poori tafseel: 19-Responsive-Design.md
