# 09 - Gesture Controls

## Maqsad
Intuitive gestures jo VLC se zyada smooth hon.

## Gestures

### 1. Vertical Swipe
- Left side: Brightness
- Right side: Volume
- Visual indicator on screen

### 2. Horizontal Swipe
- Seek forward/backward
- Preview thumbnail (optional)
- Time indicator

### 3. Pinch
- Zoom in/out video
- Subtitle zoom (optional)

### 4. Double Tap
- Left side: Rewind 10s
- Right side: Forward 10s
- Center: Play/Pause

### 5. Long Press
- 2x speed (hold)
- Release: normal speed

### 6. Three-finger Swipe
- Down: Minimize
- Up: PiP

## Technical Requirements
- Gesture detection: Custom GestureDetector
- Visual feedback: Overlay views

## Implementation Notes
- Gesture zones clear define karein
- Conflict resolution: swipe vs tap
- Sensitivity settings mein adjustable

## VLC se Comparison
VLC ke basic gestures hain.
Hamara: More gestures, better visual feedback,
customizable sensitivity.

## v3 Final Faisla
- Left vertical swipe = brightness
- Right vertical swipe = volume
- Ye dono gestures v1 (MVP) mein shamil hain
