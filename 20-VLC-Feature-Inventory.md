# 20 - VLC Feature Inventory (SparkPlayer Checklist)

VLC for Android ke tamam features ki mukammal list, research 2026-12-29.
Har feature ke saamne checkbox hai: AI builder / developer har stage ke baad
tick kare ke kya ban gaya. Tier: MVP = pehli release lazmi, v2 = doosri
release, Later = baad mein, Skip = kabhi nahi (wajah saath hai).

## Legal hadd (lazmi parho)
- VLC ka naam, VideoLAN naam aur traffic cone logo copy NAHI karna (trademark).
- VLC ka code copy NAHI karna (GPL hai; copy kiya to poori app GPL mein
  kholni padegi). Features apne code se dobara banana bilkul jaiz hai.
- SparkPlayer apna naam, apna logo, apna code rakhega. Engine Media3 pehle,
  FFmpeg extension baad mein (16-Architecture-Decisions.md).
- Encrypted DVD / libdvdcss hamesha Skip (qanooni risk).


## Media Library

- [ ] **Internal storage auto-scan** [MVP] - Permission ke baad poori internal storage scan karke videos/audios khud library mein laata hai
- [ ] **Video tab (library)** [MVP] - Saari videos thumbnails, title, resolution, duration ke saath grid/list mein
- [ ] **Audio tab (library)** [v2] - Artists / Albums / Tracks / Genres views, cover art ke saath
- [ ] **Browse tab (folder browsing)** [MVP] - Internal memory aur SD card ke folders direct browse, file manager jaisa
- [ ] **Favorites** [v2] - Folder ya network share ko favorite mark karke quick access
- [ ] **Search** [MVP] - Indexed media mein naam se search
- [ ] **Sort** [MVP] - Name, length, date, recently added waghera se sort
- [ ] **Grouping** [v2] - Videos ko folder ke hisaab se group karna
- [ ] **Grid / list toggle** [MVP] - Library view badalna
- [ ] **Thumbnails** [MVP] - Video thumbnails auto-generate, on/off setting
- [ ] **Resume playback** [MVP] - Jahan chhoda wahi se chalana, "Play from start" option bhi
- [ ] **Playback history** [MVP] - Haal hi mein chalayi gayi media ki list
- [ ] **Seen marker** [Later] - Khatam ki hui video par tick badge
- [ ] **Playlists** [v2] - Playlist banana, reorder, video/audio add karna, folder ko playlist banana
- [ ] **Play all / Append / Insert next** [v2] - Queue management: sab chalao, queue ke aakhir mein ya agla lagao
- [ ] **Long-press multi-select (ActionMode)** [v2] - Kai files chun kar ek saath action
- [ ] **File context menu** [MVP (basic), v2 (full)] - Play, play as audio, information, add to playlist, delete, share, download subtitles, mark as played
- [ ] **Media information** [v2] - Codec, resolution, bitrate, channels, sample rate, file size
- [ ] **Share file** [Later] - Doosri apps mein share karna
- [ ] **Delete file** [Later (permission care)] - Library se file delete
- [ ] **Set as ringtone** [Skip (scope)] - Audio track ko ringtone banana
- [ ] **Voice search** [Later] - Bol kar search
- [ ] **Last playlist tip** [Later] - App khulte hi pichli playlist chalane ki tip
- [ ] **Shuffle-all button** [v2] - Saari audio tracks shuffle chalana
- [ ] **Cover art** [v2] - Album art library aur player mein

## Playback

- [ ] **All formats/codecs** [MVP (Media3 formats), v2 (FFmpeg extension se zyada)] - MKV, MP4, AVI, MOV, Ogg, FLAC, TS, M2TS, Wv, AAC waghera, codec pack alag se nahi
- [ ] **Hardware decoding** [MVP] - Device chip se decode, battery kam, smooth 4K
- [ ] **Software decoding** [v2 (FFmpeg)] - Chip na chala sake to CPU se decode
- [ ] **Multi-core decoding** [v2] - Kai CPU cores istemal
- [ ] **Playback speed 0.25x–4x** [MVP (0.5–2x), v2 (full range)] - Slider + arrows, pitch correction ke saath
- [ ] **A-B repeat** [v2] - Do points ke darmiyan loop
- [ ] **Repeat one / loop playlist** [MVP] - Ek video ya poori playlist repeat
- [ ] **Shuffle** [v2] - Random order playback
- [ ] **Background play (audio)** [MVP] - Screen band/app band, awaz chalti rahe
- [ ] **Background video (audio only)** [v2] - Video ko background mein sirf awaz
- [ ] **Picture-in-Picture** [v2] - Chhoti floating window mein video, native Android PiP + custom popup
- [ ] **Lock screen / notification controls** [MVP] - MediaSession se lock screen, notification, Wear, headset controls
- [ ] **Sleep timer** [v2] - Waqt ke baad playback band
- [ ] **Jump to time** [MVP] - Exact time par jana
- [ ] **Chapters/titles selection** [Later] - MKV chapters, DVD titles chunna
- [ ] **Bookmarks** [Later] - Video ke andar nishan lagana
- [ ] **Video playlist mode** [MVP] - Ek video ke baad agli khud chalana
- [ ] **Play as audio** [Later] - Video file sirf awaz mein
- [ ] **Restore after multitasking** [MVP] - App switch ke baad wahi position
- [ ] **360 video + 3D audio** [Later] - 360° video ghuma kar dekhna, Ambisonics
- [ ] **HDR + tonemapping** [Later] - HDR video sahi rangon mein
- [ ] **DVD ISO playback** [Skip (legal/libdvdcss risk)] - DVD image file chalana menus ke saath
- [ ] **Deinterlacing** [Later] - Purani interlaced video saaf karna
- [ ] **Frame-by-frame / screenshot** [Later] - Ek ek frame aage, tasveer lena

## Subtitles

- [ ] **Embedded tracks** [MVP] - MKV ke andar wale subtitle tracks chunna/disable
- [ ] **External subtitle file** [MVP] - SRT/ASS file alag se lagana, file explorer se
- [ ] **Auto-load subtitles** [MVP] - Saath wali subtitle file khud lag jana
- [ ] **Subtitle download** [v2] - Internet se metadata ke hisaab se subtitle dhoondh kar download (OpenSubtitles)
- [ ] **Manual subtitle search** [v2] - Naam, season, episode se search, language filter
- [ ] **Subtitle history** [Later] - Pehle istemal/download kiye subtitles
- [ ] **Subtitle delay ±, 50ms step** [MVP (delay), v2 (widget)] - Timing aage peeche, interactive Voice Heard/Text Seen widget bhi
- [ ] **Size (Small–Huge)** [MVP] - Font size setting
- [ ] **Color (6 options)** [MVP] - Font color
- [ ] **Background** [MVP] - Translucent black background
- [ ] **Bold** [MVP] - Mota text
- [ ] **Outline thickness/color** [MVP] - Kinara (SparkPlayer ki apni taqat, VLC se aage)
- [ ] **Position** [MVP] - Upar/neeche jagah
- [ ] **Encoding selection** [MVP] - UTF-8, UTF-16, Windows-1256 waghera, garbled text theek
- [ ] **ASS styling, DVD subtitles, Teletext, Closed Captions** [Later] - Advanced subtitle formats
- [ ] **Multi-track selection UI** [MVP] - Audio+subtitle ek hi sheet mein

## Audio

- [ ] **Multi audio tracks** [MVP] - Dubbed/original track chunna, disable bhi
- [ ] **10-band equalizer** [v2] - Presets + apni preset banana
- [ ] **Audio boost** [v2] - Volume 100% se zyada
- [ ] **Audio delay ±50ms** [v2] - Lip-sync theek karna, Sound Heard/Spotted widget
- [ ] **Audio filters/effects** [Later] - Reverb waghera (LibVLC)
- [ ] **Passthrough (SPDIF/HDMI)** [Later] - DD+, TrueHD, DTS-HD receiver ko direct
- [ ] **Headset controls** [MVP] - Headphone button se play/pause/next
- [ ] **Pause on headset unplug** [MVP] - Headphone nikle to pause
- [ ] **Bluetooth audio** [MVP (system)] - Bluetooth speaker/headphone support
- [ ] **Audio widget** [Later] - Home screen widget se control
- [ ] **Blurred cover background** [Later] - Audio player mein cover ka blurred background
- [ ] **Cover on lockscreen** [Later] - Lockscreen par album art
- [ ] **Gapless playback** [Later] - Gaano ke darmiyan khamoshi nahi
- [ ] **Android Auto** [Later] - Car screen par audio

## Video

- [ ] **Aspect ratio modes** [MVP] - Best fit, Fit screen, Fill, 16:9, 4:3, Center
- [ ] **Crop** [v2] - Kinare kaat kar screen bharna
- [ ] **Pinch zoom** [v2] - Ungliyon se video bara/chhota
- [ ] **Brightness gesture** [MVP] - Left swipe se roshni
- [ ] **Orientation lock** [MVP] - Portrait/landscape lock button, auto-rotation
- [ ] **Video filters/adjustments** [Later] - Brightness/contrast/saturation (LibVLC)
- [ ] **Secondary display** [Later] - HDMI/second screen par video
- [ ] **Screenshot** [Later] - Frame ki tasveer

## Gestures and Controls

- [ ] **Vertical swipe left/right** [MVP] - Brightness / volume
- [ ] **Horizontal swipe seek** [MVP] - Aage peeche karna, time preview
- [ ] **Double-tap sides seek** [MVP] - 10s aage/peeche
- [ ] **Double-tap center play/pause** [MVP] - Beech mein do tap
- [ ] **Long-press fast play (2x)** [v2] - Dabaye rakho tez chale
- [ ] **Pinch scale** [v2] - Zoom gesture
- [ ] **Lock controls** [v2] - Screen lock, slide to unlock, accidental touch band
- [ ] **Gesture toggles in settings** [v2] - Har gesture alag on/off
- [ ] **Player tips first time** [Later] - Pehli dafa controls samjhane wali tips
- [ ] **Themes** [MVP (dark/light), v2 (full)] - Light, Black, DayNight, Follow System
- [ ] **Interface customization** [Later] - Title ellipsize (marquee/left/right/middle), thumbnail toggle, seen marker toggle
- [ ] **Remote/headset/lock controls** [MVP] - MediaSession har jagah

## Network

- [ ] **Network stream URL** [v2] - HTTP/HLS/DASH stream link chalana
- [ ] **SMB browsing** [Later] - PC/NAS shared folder browse + play
- [ ] **NFS / FTP / SFTP / WebDAV** [Later] - Doosre network protocols
- [ ] **UPnP/DLNA discovery** [Later] - Local network servers khud dhoondhna
- [ ] **Plex discovery** [Skip (niche)] - Plex server dhoondhna
- [ ] **NAS/shared drives** [Later] - Upar wale sab mila kar
- [ ] **Chromecast** [v2] - TV par cast karna
- [ ] **UPnP renderer casting** [Later] - Doosre renderer par bhejna
- [ ] **Remote Access (3.6+)** [Later] - Browser se doosre device par control, file transfer, OTP + HTTPS
- [ ] **Downloads from network** [Later] - Network se file download
- [ ] **Metered connection warning** [Later] - Mobile data par warning

## Files and Platforms

- [ ] **SD card browsing** [MVP] - External card library + browse
- [ ] **USB OTG storage** [v2] - USB drive se play
- [ ] **SAF / file picker** [MVP] - System picker se file kholna (SparkPlayer MVP wala rasta)
- [ ] **Open from other apps** [MVP] - File manager se "Open with" intent
- [ ] **Media permissions handling** [MVP] - Photos/Media/Files permission, folder scan choice
- [ ] **Android TV interface** [Later] - Remote-friendly TV UI
- [ ] **ChromeOS support** [Later] - Chromebook par chalana
- [ ] **Tablet layout** [MVP] - Bari screen par sahi layout (SparkPlayer responsive plan)
- [ ] **Architectures** [MVP (universal)] - ARMv7, ARM64, x86, x86_64 APKs

## Settings

- [ ] **Interface settings** [MVP (theme/language)] - Theme, locale/language, TV interface, title style
- [ ] **Video settings** [MVP (basic)] - Hardware acceleration, background/PiP mode, custom PiP popup, orientation, playlist mode, thumbnails
- [ ] **Audio settings** [v2] - Equalizer, boost, passthrough, headset behavior, cover options
- [ ] **Subtitle settings** [MVP] - Size, color, background, bold, encoding, auto-load
- [ ] **Controls settings** [v2] - Gesture toggles, double-tap seek time
- [ ] **Playback settings** [MVP] - Resume behavior, speed, repeat defaults
- [ ] **Network/casting settings** [Later] - Chromecast quality, network caching
- [ ] **Advanced/extra settings** [Later] - Network caching, deinterlace, clock, privacy (history clear), auto-rescan toggle
- [ ] **Privacy** [MVP] - History clear, koi ads/tracking nahi
- [ ] **About/licenses** [MVP] - Open source licenses screen

## Accessibility and Languages

- [ ] **App languages (locale setting)** [Later (English MVP, Urdu v2)] - Darjanon zubanen, device default ya khud chunna
- [ ] **TalkBack/screen reader** [v2] - Accessibility labels
- [ ] **Large system fonts** [MVP (sp units)] - Bari font setting par UI na toote
- [ ] **Closed Captions/Teletext** [Later] - Sunne mein mushkil walon ke liye
- [ ] **Subtitle styling control** [MVP] - Parhne mein asani ke liye size/color/background

## Ginati (research ke mutabiq)
- Kul features: 134 (58 MVP, 33 v2, 40 Later, 3 Skip).
  Kuch features do tier mein hain (basic MVP, full v2), is liye
  checkbox ginati tier ginati se thodi mukhtalif ho sakti hai.
- MVP wale tamam checkbox tick hue baghair v1 release nahi hogi.
