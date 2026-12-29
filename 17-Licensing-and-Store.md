# 17 - Licensing aur Play Store

Seedhi baat: code likhna asan hai, license aur
store policy mein phansna asan hai. Ye file is liye hai.

## FFmpeg License (sab se ahem)
- FFmpeg ka core **LGPL** hai: use kar sakte ho,
  lekin shartein hain (library alag rakho, source
  ka rasta do, license notice app mein dikhao)
- Kuch hisse **GPL** hain (maslan kuch encoders):
  GPL wala hissa on kiya to poori app GPL ho jayegi,
  matlab apna source code bhi kholna parega
- Safe rasta: sirf LGPL wala build, GPL flags off
- Media3 ka FFmpeg extension bhi yehi rule follow
  karta hai, uski hidayat parh kar build karo
- Faisla pehle karo: app open-source hogi ya closed?
  Us ke baad FFmpeg build ki setting tay hogi

## libass
- ASS/SSA subtitle rendering wali library
- License permissive (ISC jaisa), aam tor par masla nahi
- Phir bhi app ke "About / Licenses" screen mein
  iska notice lazmi do

## libdvdcss / Encrypted DVD - PLAN SE OUT
- Ye encrypted DVD ka lock torta hai
- Kai mulkon mein ye qanoonan risky hai
- Play Store par bhi masla ban sakta hai
- Faisla: ye feature kabhi nahi aayega. Khatam.

## Codec Patents (HEVC, DTS, AC3 waghera)
- Kuch codecs par patent walay paisay mangte hain
- Aam tor par phone banane wali company hardware
  decoder ka license de chuki hoti hai, is liye
  MediaCodec (hardware) se chalana safe rehta hai
- Apna software decoder bundle karna risk barhata hai
- Isi liye v1 mein hardware decoding pehle hai

## OpenSubtitles API
- Muft nahi hai har haal mein: API key, rate limit
  aur terms hain, account banana parta hai
- Zyada users hon to paid plan lag sakta hai
- v1 mein nahi hai, v2 mein terms parh kar add karo
- User ki file ka hash bhejna privacy note mein likho

## Google Play Policies (agar Play Store par jana hai)
- Permissions sirf woh jo lazmi hon, warna reject
- Scoped storage: poori storage ki permission nahi
  milegi, MediaStore / file picker use karo
- Background audio = foreground service, uski
  declaration aur wajah Play Console mein deni hogi
- PiP ke liye sahi declaration, warna feature band
- Target API har saal update karna parta hai,
  warna nayi release ruk jati hai
- Privacy policy ka link lazmi hai, chahe data
  collect na bhi karo
- "VLC" naam ya logo istemal nahi kar sakte,
  apna naam, apni pehchan

## Direct APK (Play Store ke baghair)
- Faida: policy ki tension kam, foran release
- Nuqsan: logon ka bharosa kam, update khud
  pohanchana parta hai, install par warning aati hai
- Shuru mein beta APK theek hai, bara release
  Play Store par soch samajh kar

## Har library ke liye rule
Jo bhi library lagao, uska license app ke andar
"Open Source Licenses" screen mein dikhao.
Ye chhoti si aadat bare maslay se bachati hai.
