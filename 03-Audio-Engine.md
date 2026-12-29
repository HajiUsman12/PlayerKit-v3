# 03 - Audio Engine

## Maqsad
Multi-track audio, equalizer aur filters ka complete control.

## Features

### 1. Multi-Track Audio
- Multiple audio tracks switch (MKV/MP4)
- Track language selection
- Default track preference

### 2. Audio Delay
- Millisecond level delay adjustment
- Sync with video
- Shortcut: J (delay -50ms), K (delay +50ms)

### 3. Equalizer
- 10-band graphic EQ
- Presets: Flat, Rock, Pop, Jazz, Classical
- Custom presets save

### 4. Audio Filters
- Bass boost, Treble boost
- Volume normalization (ReplayGain)
- Stereo widening
- Night mode (dialog boost)

### 5. Volume Control
- Boost up to 200%
- Per-track volume memory

## Technical Requirements
- Audio output: AudioTrack / OpenSL ES
- Decoding: FFmpeg + MediaCodec
- EQ: Android Equalizer API ya custom DSP

## Implementation Notes
- Audio track switch par crash prevention zaroori
  (VLC ki known issue - see 11-Stability-Security.md)
- Delay adjustment audio clock par apply ho

## VLC se Comparison
VLC mein EQ aur filters hain, lekin:
- Hamara night mode zyada smart hoga
- Per-track volume memory VLC mein nahi
