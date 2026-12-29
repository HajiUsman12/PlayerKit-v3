# 01 - Format Support

## Maqsad
Har media format support karna - "Kuch bhi chalao" philosophy.

## Supported Video Formats
- MPEG-1, MPEG-2, MPEG-4
- H.264 (AVC), H.265 (HEVC), H.263
- DivX, Xvid
- WMV 1/2/3, VC-1
- Theora, MJPEG
- Real Video
- VP8, VP9, AV1

## Supported Audio Formats
- MP3, AAC, AC3, EAC3
- Vorbis, WMA, DTS
- FLAC, ALAC, WAV
- Speex, Real Audio
- Opus

## Container Formats
- MP4, MOV, 3GP
- MKV (Matroska)
- AVI, ASF, WMV
- OGG/OGM
- FLV
- TS/PS (MPEG Transport Stream)
- WebM

## Special Inputs
- VCD, Audio CD
- ISO images
- Network streams (see 06-Network-Streaming.md)

## Version ke hisaab se
- v1 (MVP): MP4, MKV - H.264/H.265 video,
  AAC/MP3 audio. Media3/ExoPlayer se chalega.
- v1.1: MKV multi-audio track switch, FLAC/Opus
- v2: AVI, WMV, purane formats - ye tab jab
  FFmpeg extension add ho (16-Architecture dekho)
- Kabhi nahi: encrypted DVD (libdvdcss, qanooni risk)

## Technical Requirements
- v1 Decoder: Media3/ExoPlayer + MediaCodec (hardware)
- Baad mein: FFmpeg extension sirf un codecs ke liye
  jo Media3 na chala sake
- Container demuxing: Media3 (v1), libavformat (baad mein)

## Low-end phone ki haqeeqat
- Hardware decoding = smooth, battery kam, garam nahi
- Software decoding (FFmpeg) kamzor phone par
  1080p mein atak sakta hai, phone garam hoga
- Rule: hardware pehle, software sirf fallback,
  aur user ko batao ke ye file software se chal rahi hai

## Implementation Notes
- v1 mein FFmpeg nahi hai, Media3 hi engine hai
- FFmpeg baad mein Media3 extension ke tor par lagega,
  NDK build LGPL-only hogi (17-Licensing dekho)
- Hardware decoding priority: MediaCodec > FFmpeg software
- Malformed files ke liye recursion depth limit zaroor lagayein
  (see 11-Stability-Security.md)

## VLC se Comparison
VLC same formats support karta hai, lekin:
- Hamara player AV1 ko better handle karega
- Hardware decoding zyada optimized hogi
