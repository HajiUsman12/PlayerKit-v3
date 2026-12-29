# 07 - Media Library

## Maqsad
Media ka complete management - search, history, playlists.

## Features

### 1. Library Scanning
- Auto-scan device storage
- Folder-based scan
- Hidden folder option
- Incremental scan (fast)

### 2. Metadata
- Video: title, duration, resolution, codec
- Audio: artist, album, genre, cover art
- Auto-fetch from filename

### 3. Search
- Instant search (title, artist)
- Filter by type, duration, date
- Recent searches

### 4. History
- Watch history
- Resume position per video
- Clear history option

### 5. Playlists
- Create/edit playlists
- Smart playlists (recent, most played)
- Import/export (M3U)

### 6. Favorites
- Mark favorites
- Quick access

## Technical Requirements
- Database: Room (SQLite)
- Scanning: MediaStore API + custom scanner
- Thumbnails: Glide / Coil

## Implementation Notes
- Large libraries ke liye pagination
- Scan background service mein karein (WorkManager)

## VLC se Comparison
VLC ki library basic hai.
Hamara: Smart playlists, better search, cleaner UI.

## v3 Final Faislay
- v1 mein sirf Recent files list (Room DB)
- File selection sirf SAF File Picker se,
  device video list/MediaStore browser v1 mein nahi,
  is liye koi storage permission nahi chahiye

## v4 Final Faisla (v3 wala note khatam)
- Media library ab MVP ke andar hai, sirf Recent files nahi.
- Poori spec: 21-Media-Library-and-Storage.md
- Permission READ_MEDIA_VIDEO, SAF picker sirf fallback hai.
