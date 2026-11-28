# COMPARISON — Reel 1 (OpenShorts) vs Part 2 Reference (OpenJarvis)

Compared: 26 Nov 2026 (coordinator). Mine: `reel1-openshorts.mp4` (46.27s, 720×1280, HEVC+AAC). Reference: `part2-reference-video.mp4` (45.16s, 720×1280, @thetechtien).
Method: frames extracted from both and read visually (mine at 9 mid-beat points; reference from `catalog-frames/part2/`, 7 beats read); audio measured with volumedetect / silencedetect / loudnorm on both. Muse cannot listen — voice/music judgments below are from measurements + transcript only.

## Verdict up front

The **formula and structure match** — same 9 beats, same HUD theme, same caption placement, same CTA mechanic, near-identical length. The **visual richness and the audio do not match**: the reference is a glow-heavy, particle-dense, human-voiced reel with a continuous music bed at −14 LUFS; mine is a flat-vector, TTS-voiced reel with no music bed at −22.7 LUFS. Mine is a correct skeleton of the format, not yet a peer of the reference.

## Beat-by-beat

### Beat 1 — HOOK (ref 0–3s / mine 0–2.8s)
- **Ref:** photographic Iron Man hero (CC BY-SA, credited on screen), face-scan brackets, giant mixed-color kinetic type ("$1 BILLION" yellow, "khatam" red), "$1,000,000,000" huge at bottom, dense side readouts.
- **Mine:** counting timer (07:59:44→08:00:00), "8 HOURS STREAM" red strike-through, caption pill. No hero image.
- **Match:** big-number hook + strike-through device + caption pill. **Mismatch:** no photographic hero (deliberate — script bans Marvel IP; an original AI hero could close this), less type color-play (ref colors word-by-word; mine mostly single-color lines).

### Beat 2 — FREE REVEAL (ref 3–8s / mine 2.8–7.0s)
- **Ref:** glowing HUD core (bright bloom center, thick arc segments), "$1,000,000,000 → $0", FREE ✓ badge tilted in 3D on the grid floor.
- **Mine:** flat thin-line rings, "₹0" + "$12/mo → ₹0" + flat green FREE ✓ badge.
- **Match:** price-collapse + FREE badge. **Mismatch:** no bloom/glow, no 3D-perspective badge — mine reads flat next to the ref's lit core.

### Beat 3 — PRODUCT (ref 8–13s / mine 7.0–14.2s)
- **Ref:** "OpenJarvis" logo over glowing core, credibility badges pop in (Stanford w/ icon, ⭐14.6K, open source, github.com).
- **Mine:** "OPENSHORTS" title, OPEN SOURCE + drawn-star "9.2K STARS" + AI MOMENT DETECTION badges.
- **Match:** logo reveal + badge pop-ins, correct corrected star count. **Mismatch:** mine's title slightly overlaps side readouts; ref badges carry small icons, mine are text-only.

### Beat 4 — OBJECTION (ref 13–16s / mine 14.2–16.5s)
- **Ref:** "main coder nahi hoon 😅" + "SCANNING USER / CODING SKILL 60% → 0%" joke panel.
- **Mine:** "MAIN EDITOR NAHI HOON" + "EDITING SKILL 0%" drained bar.
- **Match:** same joke device, adapted to editing. **Mismatch:** minor — ref panel has a "scanning user" frame; mine is plainer. Closest beat of the nine.

### Beat 5 — HOW-TO (ref 16–25s, two steps / mine 16.5–23.9s, both steps in one beat)
- **Ref:** realistic Claude Code terminal (macOS window, welcome box, typed URL + "install this for me", install log lines, 0:02 timer, "JARVIS ONLINE"), then step-2 connection arcs.
- **Mine:** stylized terminal ("$ docker run openshorts", SCANNING bar 18%, 0:02), STEP 1/STEP 2 headers, yellow "SETUP: FREE GEMINI KEY (1-TIME)" note (honesty line — ref has no equivalent; ours is more honest, slightly less slick).
- **Match:** terminal mockup + typing + progress + timer. **Mismatch:** ref terminal is near-photoreal app UI with log output; mine is a simplified cartoon terminal with no log lines.

### Beat 6 — DEMO (ref 25–32s / mine 23.9–33.9s)
- **Ref:** Gmail panel "40 unread emails 😩" (counter counts up), ~30 envelope icons flying/scattered in 3D over the grid, triage panel, waveform quote.
- **Mine:** "3:42:10" badge, long-stream bar → 3 vertical clip cards, scores counting to 88/94/91, clip caption words.
- **Match:** before/after numbers + counting scores. **Mismatch:** particle density — ref fills the frame with animated objects; mine has 3 sparse cards. Biggest visual-density gap.

### Beat 7 — COST (ref 32–38s / mine 33.9–38.0s)
- **Ref:** giant glowing green "$0 /month", "$29/mo" struck at an angle, "MONTHLY COST" letterspaced, laptop with core on screen, ✗ badges.
- **Mine:** giant green "₹0 / MONTH", laptop card "OPENSHORTS / RUNS ON YOUR PC".
- **Match:** same reveal. **Mismatch:** no glow on the $0; mine's "₹0 / MONTH" text slightly overflows both frame edges (fixable layout bug).

### Beat 8 — CONTRAST (ref 38–41s / mine 38.0–41.9s)
- **Ref:** balance scale, gold bars "$1,000,000,000" vs "tumhara 🔗 link" (link wins).
- **Mine:** balance scale, "PAID PLANS $12/mo+" (red) vs "EK LINK FREE" (green, side down = wins).
- **Match:** same device, same winner. **Mismatch:** ref pans are loaded objects (gold bars); mine are empty pans with labels.

### Beat 9 — CTA (ref 41–45s / mine 41.9–46.3s)
- **Ref:** "Comment 👇" + comment panel (@thetechtien) typing "JARVIS" → DM "setup link ✓" → Follow→Following.
- **Mine:** "COMMENT KARO" + comment box "CLIP" + DM card "link sent ✓ / teeno tools ka link" (+ follow step at tail).
- **Match:** identical mechanic. **Mismatch:** ref uses color emoji (👇); mine text-only. Otherwise equivalent.

## Cross-cutting

| Aspect | Reference | Mine | Match? |
|---|---|---|---|
| Structure | 9 beats, formula order | Same 9 beats, same order | ✅ |
| Length | 45.16s | 46.27s | ✅ |
| Theme | Dark HUD, cyan grid, rings, brackets, top bar, side readouts | Same set | ✅ |
| Coloring | Dark navy + cyan/yellow/red/green **with glow/bloom + scanline texture** | Same palette, **flat, no glow, no scanlines** | ⚠️ palette yes, finish no |
| Captions | 1–2 words at a time, current word white, others dimmed (true word timing) | Whole line builds word-by-word proportionally (not speech-timed) | ⚠️ placement/style yes, timing no |
| Typography | Heavy rounded display font, per-word color changes, glow | DejaVu Sans Bold, flat, mostly single-color | ❌ |
| Motion density | Particles/flying objects, layered simultaneous motion | Rings rotate + one main animation per beat | ❌ |
| Voice | Human Roman Urdu VO | TTS (--language ur, speed 125), intelligible per whisper check but synthetic | ❌ (tool limit) |
| Music/SFX | Continuous bed ducked under VO (inference: steady RMS −18.5…−16.8, only 3 silences ≥0.4s) | **No music bed, no SFX** — voice only | ❌ |
| Loudness | −14.05 LUFS-I, mean −17.4 dB, LRA 2.5 | −22.66 LUFS-I, mean −25.7 dB, LRA 7.1, ~10 silences ≥0.4s | ❌ ~8.6 LU quieter, gappy |
| Facts/honesty | Marketing claims as-is | Corrected 9.2K stars + Gemini-key setup disclosed on screen and in VO | ✅ (ours more honest) |

## What does NOT match — and why

**Skill gaps (fixable with current tools):**
1. No music bed / SFX — biggest single gap. Nothing in the toolchain blocked it; round 1 simply didn't include one. Fix: add a ducked bed (synthesized tone loop or licensed-free track) + whoosh/pop SFX at badge/stamp moments, normalize to ≈−14 LUFS.
2. Flat finish — no glow/bloom, no scanlines. Fix: PIL glow passes (blurred bright core, text shadow/glow), scanline overlay, vignette. All doable in PIL/ffmpeg.
3. Caption timing — proportional reveal vs true word timing. Fix: run whisper-small on the TTS MP3s with word timestamps, drive the caption pill from those.
4. Sparse demo beat + empty scale pans + cartoon terminal. Fix: more animated objects per beat (particle envelopes/clips), loaded pans, richer terminal log lines.
5. Layout bugs: "₹0 / MONTH" edge overflow; beat titles overlapping side readouts. Fix: measure text width, shrink/reposition.

**Tool limits (not skill):**
6. Voice — TTS is synthetic; reference is a human. Only real fix is the user's own voice recording (script already recommends this). TTS quality itself verified intelligible (whisper transcribed the ur-TTS test line nearly perfectly).
7. Hero image — reference uses a Marvel photo; ours deliberately avoids IP. An original AI-generated hero (image tool) could restore the punch without the IP risk — that's a content choice, not a capability gap.
8. Cannot verify by listening — music genre/SFX presence in the reference is inferred from levels, not heard. Same caveat applies to judging our own mix; round 2 should be judged by measurements (LUFS, RMS steadiness, silence count).

## Concrete fixes for round 2 (priority order)

1. **Audio pass:** music bed ducked under VO + SFX pops; loudnorm to −14 LUFS; fill beat gaps so silences ≥0.4s drop from ~10 to ≤3.
2. **Glow finish:** bloom core, glowing key text ($0, FREE), scanline + vignette overlay on all beats.
3. **Word-timed captions:** whisper word timestamps on each beat MP3 → 1–2-word caption pill with current-word highlight, like the reference.
4. **Density:** demo beat gets flying clip-cards/particles; scale pans loaded; terminal gets install-log lines.
5. **Layout:** fix ₹0/MONTH overflow; keep titles clear of side readouts.
6. **Optional:** original AI hero image for the hook beat; user's own voice if he records it.
