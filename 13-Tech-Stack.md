# 13 - Tech Stack

## Maqsad
Development ke liye libraries aur tools.

## Core

### Language
- Kotlin (primary)
- C/C++ (NDK - FFmpeg integration)

### Media Engine
- Media3 (ExoPlayer): v1 ka wahid engine
- MediaCodec: Hardware decoding (Android native)
- FFmpeg: v1 mein NAHI, baad mein Media3 extension
  ke tor par, LGPL-only build (16 aur 17 dekho)
- libass: ASS/SSA subtitle rendering (Phase 2)

### UI
- Jetpack Compose (recommended)
- ya XML + Material 3

### Architecture
- Simple packages: player/, subtitle/, library/, ui/, settings/ (v3 final)
- Kotlin Coroutines + Flow
- Manual DI (v3 final, Hilt v1 mein nahi)

### Database
- Room (SQLite)

### Networking
- OkHttp + Retrofit
- jcifs-ng (SMB)
- Google Cast SDK

### Image Loading
- Coil

### Background Work
- WorkManager

### Testing
- JUnit, Espresso
- LeakCanary (memory leaks)
- Crashlytics (crash reporting)

## FFmpeg Build Notes (jab zaroorat pare, v1 mein nahi)
- NDK r25+ use karein
- Minimal build (sirf zaroori codecs), GPL flags OFF
- Recursion limit patch apply karein
- License notice app mein lazmi (17-Licensing dekho)

## Project Structure
app/
- data/          (repositories, database)
- domain/        (use cases, models)
- presentation/  (UI, ViewModels)
- player/        (media engine, decoders)
- subtitle/      (subtitle engine)
- native/        (FFmpeg JNI wrappers)
