# 18 - Risks aur Open Questions

## Top Risks

### 1. Scope phail jana (sab se bara risk)
Plan mein 100 features hain. Sab ek saath shuru
kiya to kuch bhi mukammal nahi hoga.
Bachao: MVP (15 wali file) se bahar kuch nahi,
jab tak v1 release na ho jaye.

### 2. Do engine wala jaal
ExoPlayer + FFmpeg pehle din se = bugs double.
Bachao: 16 wali file ka faisla, ek engine pehle.

### 3. Low-end phone par performance
Zyada tar users ke phone kamzor hain. Software
decoding wahan garam aur slow hoga.
Bachao: hardware decoding pehle, 2 GB RAM wala
test phone, 720p par smooth hona lazmi.

### 4. License / qanooni masla
FFmpeg GPL flags, libdvdcss, codec patents.
Bachao: 17 wali file, LGPL-only build, DVD out.

### 5. Play Store rejection
Permissions, foreground service, target API.
Bachao: shuru se policy ke hisaab se banao,
aakhir mein theek karna mushkil hota hai.

### 6. Subtitle sync aur encoding
Urdu/Hindi subtitle aksar ghalat encoding mein
aate hain, text toot jata hai.
Bachao: UTF-8/UTF-16 dono test karo, Urdu SRT
test corpus mein lazmi rakho.

### 7. Waqt aur hosla
Solo project hai, papers/parhai bhi hai.
Bachao: chhota MVP, har hafta ek chhoti jeet,
bara waada khud se bhi nahi.

## Ho gaye faislay (v3, 2026-12-29)
- Naam: SparkPlayer, package com.sparkplayer.app
- Release: direct APK + Play Store dono ready
- UI English, Open Source Licenses screen haan
- Speed 0.5x-2.0x, simple packages + manual DI
- SAF picker only, Recent files, brightness/volume
  gestures, subtitle outline customization v1 mein
- Responsive har device par, MVP ke andar

## Abhi bhi khulay faislay (sirf ye)
1. Open-source hogi ya closed-source?
   (FFmpeg build is par depend karta hai, faisla baad mein)
2. Paisay ka model: muft, ads, ya paid features?
3. Pehla user kaun hai: sirf khud, dost, ya public?
4. Roz kitna waqt de sakte ho asal mein?

## Assumptions (jo maan kar plan bana hai)
- Android 8.0+ phone, zyada tar low/mid range
- Users local files chalate hain, streaming baad mein
- Subtitle hi asal farq hai, wahi pehle perfect hoga
- Ek banda / chhoti team, bara budget nahi hai
- English UI pehle, Urdu UI baad mein socha jayega

## Jo abhi maloom nahi
- Asal users kaunsi files chalate hain (format data)
- Kitne log subtitle customization asal mein chahte hain
- Play Store developer account hai ya banana hai
  (account ki fees aur age wali shartein pehle check karo)
