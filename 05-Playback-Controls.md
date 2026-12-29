# 05 - Playback Controls

## Maqsad
Complete playback control - speed, delay, bookmarks.

## Features

### 1. Speed Control
- 0.5x se 2.0x (v3 final faisla)
- Pitch correction (voice natural rahe)
- Per-video speed memory

### 2. Delay Adjustment
- Audio delay: +/-5000ms
- Video delay: +/-5000ms
- Subtitle delay: +/-5000ms
- Millisecond precision

### 3. Bookmarks
- Multiple bookmarks per video
- Named bookmarks
- Resume from last position

### 4. Snapshots
- Frame capture (PNG/JPG)
- Subtitle included/excluded option
- Save location configurable

### 5. Screen Recording
- Video clip recording
- Audio recording option

### 6. A-B Repeat
- Loop between two points
- Useful for learning/study

### 7. Frame-by-Frame
- Pause + step forward/backward
- Frame counter display

## Technical Requirements
- Speed: MediaCodec playback rate / FFmpeg pts scaling
- Pitch: Sonic audio library
- Snapshot: MediaCodec output buffer -> Bitmap

## Implementation Notes
- Speed change par audio pitch correction zaroori
- A-B repeat ke liye seek loop implement karein

## VLC se Comparison
VLC mein speed, delay, bookmarks hain.
Hamara extra: A-B repeat, frame counter, pitch correction.
