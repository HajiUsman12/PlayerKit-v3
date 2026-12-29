# 06 - Network Streaming

## Maqsad
Network streams play karna aur khud stream bhejna.

## Features

### 1. Streaming Protocols (Input)
- HTTP/HTTPS
- RTSP
- HLS (.m3u8)
- MPEG-DASH
- UDP/RTP (unicast/multicast)
- FTP, MMS
- SMB/CIFS (NAS)
- WebDAV

### 2. Network Share Browsing
- NAS browse (SMB)
- Shared drive access
- URL direct input

### 3. Streaming Output (Server Mode)
- Local video -> LAN stream
- UDP/RTP/HTTP output
- Multiple client support

### 4. Casting
- Chromecast support
- DLNA/UPnP
- Miracast (system level)

### 5. Adaptive Streaming
- HLS quality switch
- DASH quality switch
- Bandwidth-based auto quality

## Technical Requirements
- Protocol handling: FFmpeg + ExoPlayer (media3)
- SMB: jcifs-ng library
- Casting: Google Cast SDK
- DLNA: cling library

## Implementation Notes
- Buffering strategy: 3-second buffer default
- Network error par retry with backoff
- Stream URL validation

## VLC se Comparison
VLC ke paas same protocols hain.
Hamara extra: Better buffering, cleaner casting UI.
