# 04 - Video Processing

## Maqsad
Real-time video adjustments aur filters.

## Features

### 1. Picture Adjustments
- Brightness, Contrast, Saturation, Hue
- Sharpness
- Gamma correction
- Real-time apply (no restart)

### 2. Geometry
- Aspect ratio switch (16:9, 4:3, Fill, Fit)
- Crop (custom + presets)
- Zoom (pinch + buttons)
- Rotation (90, 180, 270)
- Flip (horizontal/vertical)

### 3. Filters
- Deinterlacing
- Denoising
- Color temperature

### 4. Hardware Acceleration
- MediaCodec (primary)
- FFmpeg software (fallback)
- Auto-detect best decoder

## Technical Requirements
- Processing: OpenGL ES shaders
- Decoding: MediaCodec surface output
- Fallback: FFmpeg swscale

## Implementation Notes
- Filters GL shader chain se apply karein (fast)
- Subtitle layer ko filter chain se bahar rakhein
  (warna subtitle bhi adjust ho jayega)

## VLC se Comparison
VLC ke adjustments hain, lekin:
- Hamara zoom subtitle-safe hoga
- Shader-based processing zyada smooth hogi
