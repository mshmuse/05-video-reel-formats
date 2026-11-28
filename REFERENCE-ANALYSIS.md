# Reference Analysis — "I FILMED IT / CLAUDE EDITED IT"

Source video: `workspace/user/media_library/video/56/56e685d45797776ec7e404889ca2540c93b485497d7320ac0667a3b22337587e.mp4`
- 8.745s, 720x1280 vertical, h264 + AAC, 30fps, 795KB
- User sent 22 Nov 2026, 04:16 PKT, as the style reference for Part 1: "ruff clip convert in professional clip"

## Transcript (whisper-small, verified)

- [0.00-2.50] "Wait, how are these words going behind my head?"
- [2.50-6.50] "It's tracking my face 10 times a second and it knows where all of Instagram's buttons are"
- [6.50-8.60] "so my captions never end up underneath them."

## Style elements (from frames at 0s / 1.1s / 2.3s / 3.4s / 4.6s / 5.7s / 6.9s + 4s frame verified)

1. **Cinematic color grade** — raw footage is flat/bright; the edit is warm, moody, high-contrast, darkened background (the kitchen/stairs backdrop becomes a warm brown room).
2. **Face tracking, 10x/second** — a yellow corner-bracket box tracks the face with a readout ("FACE 0.926", X/Y coords). Captions and framing follow the face.
3. **Kinetic typography captions** — big animated words synced to speech: "Wait.", "behind my head?", "tracking my FACE", "10x", "a second", "It knows where all of Instagram's", "so my captions". Mixed serif italic + bold sans, white and yellow.
4. **Instagram-safe caption placement** — captions avoid the right-side UI button zone and bottom bar; text sits where Instagram's overlay won't cover it.
5. **Graphic interlude** — one white-background beat with a black silhouette + a film-frame graphic ("EASTMAN 400TX" style), breaking the talking-head monotony.
6. **Split-screen before/after presentation** — "I FILMED IT / CLAUDE EDITED IT" header, SOURCE panel (raw_take_01.mov) vs PROGRAM panel (claude_edit_v5), timecode bars at the bottom.
7. **Background removal + replacement** — the raw clip's real background (kitchen, stairs, fridge) was REMOVED and replaced with a completely different warm room (lamp, bookshelf, plant). This is why the backdrop changes entirely between SOURCE and PROGRAM — it is not just a color grade.
8. **HD enhance** — the edited side is visibly sharper and cleaner than the raw (upscale + sharpening).

## How Muse can reproduce this (editing, NOT AI generation)

The 10-second limit applies ONLY to AI video generation. Editing user-provided footage with ffmpeg has no length limit — a 30-minute clip is editable.

Pipeline:
- **Grade:** ffmpeg curves / eq / colorbalance (warm shadows, lifted contrast, vignette).
- **Captions:** whisper-small transcription with word timestamps → timed drawtext overlays (ASS subtitles give more control: font, size, position, animation).
- **Face tracking:** OpenCV face detection per frame (or every 3rd frame ≈ 10x/sec) → smoothed crop/zoom coordinates → ffmpeg crop/zoompan; optional tracking-box overlay.
- **Instagram-safe zones:** keep captions in the left/centre safe area, away from the right ~15% and bottom ~20%.
- **Interludes:** ffmpeg-generated graphic cards (drawbox/drawtext) or stills.
- **Background replace:** segmentation model (rembg/u2net or MediaPipe selfie segmentation) to cut the subject out, then composite onto a new background (generated still or graded plate). Slow per-frame on this CPU VM; the practical route is the Colab GPU (freefield has segmentation-capable apps — verify per clip).
- **HD enhance:** ffmpeg upscale (lanczos) + unsharp, or the freefield `upscale` app on Colab T4 (already verified working: 256→512 in 21s).
- **Before/after presentation:** hstack split-screen with header/timecode, same as the reference.

## Honest limits (stated upfront to the user)

- **Render time:** 30 min of 1080p with grading + captions on this shared-CPU VM takes a long time (hours-scale). Run in background; deliver when done. No precise time estimate given.
- **Delivery:** chat attachments cap at ~45MB. A 30-min video will NOT fit — deliver via Google Drive (needs Drive connected, still pending) or a Muse storage link, or split into parts.
- **Creative cuts:** Muse cannot "watch" footage like a human editor; cut decisions come from the transcript + frame analysis. Fine for talking-head + caption style; not a replacement for a human editor's taste on complex narratives.

## Status

- User correction 22 Nov 04:21 PKT: elements 7–8 (background remove+replace, HD enhance) were missed in the first analysis; added on the user's note.
- **Do NOT start editing yet** — user will send rough clips later, plus Parts 2/3/4. Everything is saved and waiting.
