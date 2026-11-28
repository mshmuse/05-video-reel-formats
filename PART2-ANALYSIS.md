# Part 2 Analysis — "Viral AI Tool Reels" (recommended name)

Source video: `workspace/user/media_library/video/36/367325a9c6af460d90ded8411a650de11d1a556d1299f00deaf53d6b6b8cdefa.mp4`
- 45.16s, 720x1280 vertical, h264 + AAC, 30fps, 5.5MB
- User sent 22 Nov 2026, 04:26 PKT, as Part 2 of the clip project
- Creator visible in CTA frames: @thetechtien
- Topic: OpenJarvis — open-source local JARVIS, built by Stanford, 14.6K GitHub stars

## Recommended task name

**"Viral AI Tool Reels"** — the clip is a viral-format reel explaining one AI tool. The name matches its data: AI tool + viral reel structure (hook, demo, CTA). The user asked Muse to recommend the name; this is the recommendation, saved as Part 2.

## Transcript (whisper-small, language hi; cleaned against on-screen captions)

- [0.00-2.80] "Claude ne $1 billion ka JARVIS khatam kiya"
- [3.04-5.60] "Haan, Tony Stark wala — ab FREE hai"
- [5.92-7.84] "Aur coding aani bhi zaroori nahi"
- [8.16-9.72] "Naam hai OpenJarvis"
- [9.88-10.84] "Stanford ne banaya"
- [11.00-12.84] "GitHub pe, bilkul open source"
- [13.16-15.80] "Ab tum bologe 'Bhai, main coder nahi hoon'"
- [16.12-18.80] "Koi baat nahi, link Claude Code mein paste karo"
- [18.96-20.48] "Bolo 'install this for me'"
- [20.72-22.76] "2 minute mein Claude khud sab set kar deta hai"
- [23.00-24.92] "Phir Gmail aur Calendar connect karo"
- [25.16-28.44] "Kal subah laptop khola — 40 unread emails"
- [28.60-32.16] "JARVIS pehle hi padh chuka hai, kaam ki baat bol ke sunata hai"
- [32.44-33.28] "Mahine ka kitna?"
- [33.60-36.16] "$0 — sab tumhare laptop pe chalta hai"
- [36.36-38.16] "Na subscription, na cloud ka bill"
- [38.44-41.60] "Stark ko $1B lage, tumhe bas ek link"
- [41.60-44.32] "Comment karo JARVIS, setup link bhej dunga"

## Scene-by-scene structure (9 beats)

1. **0–3s HOOK** — Iron Man hero image; giant text "Claude ne $1 BILLION ka JARVIS khatam kiya"; "$1,000,000,000" with face-scan brackets; red "SYSTEM OVERRIDE" stamp + strike-through on the $1B.
2. **3–8s REVEAL** — "haan, Tony Stark wala... Ab FREE hai"; "$1,000,000,000 → $0" animation; green "FREE ✓" badge; "</code>" struck through.
3. **8–13s PRODUCT** — "OpenJarvis" logo reveal over the HUD core; credibility badges pop in: "Stanford", "⭐ 14.6K", "🔓 open source", "github.com".
4. **13–16s OBJECTION** — "Bhai, main coder nahi hoon 😅" + joke panel "SCANNING USER / CODING SKILL 60% → 0%" progress bar.
5. **16–23s HOW-TO step 1** — Claude Code terminal mockup; typing animation "https://github.com/.../OpenJarvis install this for me"; install log (uv installed, Python env ready, Ollama installed, starter model pulled); timer "0:02"; green "JARVIS ONLINE".
6. **23–25s HOW-TO step 2** — "step 2 Gmail + Calendar"; glowing arcs connect the JARVIS core to Gmail and Calendar icons.
7. **25–32s DEMO** — Gmail inbox mockup: "0 unread" counts up to "40 unread emails", flying envelope icons; "JARVIS • YE ZAROORI HAI" triage panel (URGENT invoice / REPLY manager / MOVED meeting); audio waveform + quote "Good morning. Aaj 3 emails zaroori hain."
8. **32–38s COST** — giant "$29/month", "$20/mo" struck through, then "$0/month"; "sab tumhare laptop pe 💻"; laptop graphic with JARVIS core on screen; "subscription ✗" and "cloud bill ✗" badges.
9. **38–45s CONTRAST + CTA** — balance scale: "$1,000,000,000" gold bars vs "tumhara 🔗 link" (link side wins); "Comment 👇" + comment box typing "JARVIS"; DM notification "thetechtien sent you: setup link ✓ steps"; "Follow → Following ✓".

## Style elements

- **One consistent theme:** dark HUD/JARVIS look throughout — cyan grid floor, rotating circular HUD rings, corner brackets, fake side data readouts (CPU stats left, hex codes right), top bar "J.A.R.V.I.S • OPEN SOURCE • LOCAL".
- **Kinetic captions:** bottom-centre, word-by-word, white text on a dark pill.
- **Big kinetic typography:** yellow/white/red/green, strike-throughs, badges popping in, numbers counting up.
- **Motion graphics every 2–3 seconds:** HUD rings, counting numbers, flying envelopes, tilting scale, typing animation, progress bars. No static shot lasts long.
- **Mockup screens:** terminal window, Gmail inbox, comment box, DM notification — all built as graphics, not real screen recordings.
- **Narration:** Roman Urdu/Hindi voiceover, English tech terms kept in English.
- **CTA mechanic:** comment a keyword (JARVIS) to get the setup link by DM + follow prompt.

## The repeatable formula (the "tareeka" to reuse)

HOOK (shocking claim + big number) → REVEAL (it's free) → PRODUCT (name + credibility badges) → OBJECTION (answer the viewer's doubt with humor) → HOW-TO (2 simple steps, screen mockup) → DEMO (show it working, before/after numbers) → COST ($0 reveal) → CONTRAST (them vs you) → CTA (comment keyword for the link + follow).

## How Muse can reproduce this

- **Script:** write the same 9-beat script for any AI tool the user picks.
- **Hero art / backgrounds:** AI-generated images (media tools) in the HUD style; HUD rings/grids drawn with ffmpeg or built as HTML/CSS and recorded.
- **Motion graphics:** ffmpeg (drawtext, zoompan, overlays, fade/slide) for captions, badges, counters, strike-throughs; ASS subtitles for kinetic word captions.
- **Mockups:** terminal/Gmail/comment-box screens built as graphics with ffmpeg drawbox/drawtext or HTML screenshots.
- **Narration:** the user's own voice recording is best; TTS is possible but quality in Hindi/Urdu must be verified per clip before use.
- **Captions:** whisper-small transcription with word timestamps → timed ASS captions.
- **Practical note:** the reference uses an Iron Man image (Marvel IP). For the user's own reels, use original/AI-generated hero art to avoid takedown risk.

## Status

- Analyzed + saved 22 Nov 04:27 PKT. Do NOT start producing yet — user will send more clips/parts.
- Part 1 (rough clip → professional clip) and Part 2 (Viral AI Tool Reels) are both saved under `~/workspace/rough-clip-edit/`.
