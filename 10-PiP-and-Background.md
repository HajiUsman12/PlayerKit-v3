# 10 - PiP aur Background Playback

## Maqsad
Multi-tasking support - PiP aur background audio.

## Features

### 1. Picture-in-Picture (PiP)
- Android 8.0+ PiP mode
- Resizable window
- Play/pause controls in PiP
- Auto-enter PiP on Home press

### 2. Background Playback
- Audio continues in background
- Notification with controls
- Media session integration

### 3. Notification Controls
- Play/Pause, Next/Prev
- Seek bar
- Album art
- Speed control

### 4. Headphone Controls
- Play/Pause (single tap)
- Next (double tap)
- Prev (triple tap)
- Volume

### 5. Auto-Pause
- Pause on headphone disconnect
- Pause on call
- Resume option

## Technical Requirements
- PiP: Android PiP API
- Media session: Media3 MediaSession
- Notification: MediaStyle notification

## Implementation Notes
- PiP aspect ratio video ke hisab se
- Background audio ke liye foreground service

## VLC se Comparison
VLC mein PiP hai lekin controls limited.
Hamara: Better PiP controls, richer notification.
