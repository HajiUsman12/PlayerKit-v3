# 21 - Media Library and Internal Storage Manager

## Kyun ye file hai
v3 ko Google AI Studio mein import karne par sirf "Open Video File"
wala bare player bana: na internal storage manager, na library, na
VLC wale features. Ye file us kami ko band karti hai. SparkPlayer
khulte hi user ki apni videos dikhaye ga, bilkul VLC ki tarah,
file picker sirf ek extra rasta hoga, poori app nahi.

Note: v3 ka "sirf SAF picker, koi storage permission nahi" faisla
v4 mein badal gaya hai. Library ke liye media permission lazmi hai.
SAF picker fallback ke tor par rahega.

## App khulte hi kya dikhe (Home)
Neeche navigation (phone) / side rail (tablet, 19-Responsive-Design):
1. Video tab (default pehla screen)
2. Browse tab
3. History / Recent tab
4. More / Settings tab
(Audio tab v2 mein aayega, jagah pehle se rakho.)

## Video Tab (Library)
- MediaStore se internal storage + SD card ki tamam videos auto-scan.
- Har video: thumbnail, title, duration, resolution (720p/1080p),
  file size. Khatam ki hui video par seen tick (Later).
- Grid / list toggle, user ki pasand yaad rahe.
- Search bar: naam se foran search (indexed media).
- Sort: Name, Length (duration), Date added, Recently added,
  File size. Ascending/descending.
- Grouping by folder (v2), lekin data model pehle se tayyar rakho.
- Pull-to-refresh / rescan button. Nayi file aaye to library update.
- Khali library par saaf message + "Browse folders" aur
  "Open file" dono button, sirf ek button nahi.
- Long-press: context menu (Play, Play as audio [Later],
  Information [v2], Add to playlist [v2], Share [Later],
  Delete [Later, permission care], Download subtitles [v2]).
  Multi-select ActionMode v2 mein.
- Video par tap: player khule, resume position se chale,
  "Play from start" ka option bhi mile (resume dialog ya menu).

## Browse Tab (Folder Manager)
- Internal storage ke folders file-manager style mein browse karo:
  folder icon, naam, andar kitni media files.
- SD card alag entry ke tor par, agar card laga ho.
- Har folder mein sirf media files + sub-folders dikhen,
  breadcrumb path upar (Home > Movies > ...), back navigation.
- Folder par long-press: Play all (v2), Add to favorites (v2).
- Favorites: folder quick access (v2).
- USB OTG storage v2 mein.

## History / Recent
- Haal hi mein chalayi gayi videos ki list, sab se nayi pehle.
- Har item par resume progress bar (kitna dekha).
- History clear karne ka option Settings mein (privacy).
- Recent files Room DB mein saved (v3 faisla barqarar).

## Scan aur Data (Technical)
- Source: MediaStore.Video.Media (Android 10+ scoped storage).
  Query: _ID, DISPLAY_NAME, DURATION, WIDTH, HEIGHT, SIZE,
  DATE_ADDED, RELATIVE_PATH, BUCKET_DISPLAY_NAME (folder).
- Thumbnails: MediaStore thumbnail / Coil se video frame,
  cache lazmi, 2 GB RAM phone par bhi scroll smooth.
  Thumbnail on/off setting Settings mein.
- Room DB: resume position, history, recent, sort/grid pasand.
  Library khud MediaStore se aati hai, poori copy DB mein nahi.
- Scan background mein (coroutine/WorkManager), UI kabhi block na ho.
  Bari library (1000+ videos) par pagination/lazy list.
- ContentObserver: nayi video add/delete ho to library khud update.

## Permissions Flow (lazmi, sahi tareeqa)
- Android 13+ (API 33+): READ_MEDIA_VIDEO permission mango.
- Android 12 aur neeche: READ_EXTERNAL_STORAGE (maxSdk 32).
- Permission pehle screen par wajah samjha kar mango:
  "SparkPlayer aapki videos library mein dikhane ke liye
  permission chahiye." Inkaar kare to app band na ho:
  Browse/SAF picker se file kholna phir bhi chale,
  aur Settings se permission dene ka rasta dikhao.
- MANAGE_EXTERNAL_STORAGE kabhi mat mango (Play Store policy).
- Delete file (Later) MediaStore delete request se, user confirm kare.

## SAF Fallback (v3 wala rasta, ab extra)
- "Open file" button: ACTION_OPEN_DOCUMENT se koi bhi video kholo,
  persistable URI permission lo taake Recent mein dobara chale.
- Ye library ka badal nahi hai, sirf extra rasta hai.

## Open From Other Apps
- File manager / gallery se "Open with SparkPlayer" intent:
  ACTION_VIEW, video/* mime types, player seedha khule.

## Acceptance Test (library pass kab)
- App khulte hi Video tab par phone ki videos thumbnails ke saath.
- Search, sort, grid/list teeno kaam karen.
- Browse mein folders aur SD card nazar aaye.
- Video chala kar band karo, dobara kholo: wahi se resume,
  History mein nazar aaye.
- Permission inkaar karne par bhi SAF se video chale.
- 2 GB RAM device par 500 videos ki library smooth scroll ho.
