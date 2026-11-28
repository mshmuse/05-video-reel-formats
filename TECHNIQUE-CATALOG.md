# TECHNIQUE CATALOG — 9 Reference Formats (Deep Study, 26 Nov 2026)

Built from: all 9 analysis files + INDEX-9-FORMATS.md + PART7-PREMIUM-PROMPT.md (read in full), **204 fresh frames** extracted 26 Nov 2026 under `catalog-frames/part1..part9/` (every ~2–3s, long videos ~3–4s, plus key beats), each frame read visually, and **fresh audio measurements** (volumedetect, silencedetect noise=-40dB d=0.4, loudnorm, per-5s RMS) for all 9 videos. All videos: 720×1280 vertical, 30fps, H.264 + AAC, single mixed audio track. Muse cannot listen — audio claims below are measurements + marked inference.

Frame counts extracted: Part1=13, Part2=23, Part3=19, Part4=23, Part5=27, Part6=18, Part7=35 (+10 pre-existing in `part7-frames/`), Part8=22, Part9=24. Total new: **204**.

---

## PART 1 — Rough clip → professional clip ("I FILMED IT / CLAUDE EDITED IT", 8.7s)

**Hook (first 3s):** Split-screen from frame 0 — left SOURCE `raw_take_01.mov` (bright kitchen/stairs, hoodie subject standing), right PROGRAM `claude_edit_v5` (curtain close-up, blurred serif "Wait," fading in). Header "I FILMED IT / CLAUDE EDITED IT" stays all video. Timecodes 00:00:00:00 both panels. The hook device is the before/after contrast itself + the self-aware line "Wait, how are these words going behind my head?" — words literally orbit/behind the head (t1.4: "these words going" floating around the subject's head in PROGRAM).

**Beat timing:** 0–2.5s words-behind-head gag → 2.5–6.5s face-tracking explainer (t2.8: white interlude, black silhouette, "trackin[g]" typing, yellow brackets "FACE 0.926 X 0712 Y 0972"; t4.2: back to room, giant yellow "10x", "a second", brackets on face) → 6.5–8.6s Instagram-safe caption claim (t5.6 "it knows where all of instagram's"; t7.0 "so my captions" + white arrows pointing at caption zone; t8.3 "end up underneath them." with dashed box marking the safe zone). ~1 visual idea per 2–3s.

**Animation style:** Continuous live footage both panels (same take, timecode-synced); PROGRAM adds: words drifting/orbiting, tracking brackets following the face, silhouette interlude. No frame-rate trickery — 30fps smooth.

**Motion graphics devices:** (1) split-screen SOURCE/PROGRAM panels with timecode bars; (2) face-tracking corner brackets + numeric readout (FACE confidence, X/Y); (3) kinetic words (blur-in serif "Wait,", bold sans phrases); (4) silhouette interlude card; (5) dashed safe-zone box + directional arrows; (6) giant "10x" number.

**Cut rhythm:** No hard cuts inside the take; the interlude (white silhouette) is a cutaway beat, then return. Both panels play in sync throughout.

**Text/captions:** Mixed serif italic (emotional words: "Wait,", "them.") + heavy bold sans; white + yellow; words placed *around* the subject (behind head, beside face), never bottom-centre; large relative size (headline-scale, ~8–12% of frame height). No pill/box except the final dashed safe-zone outline.

**Coloring/grade:** SOURCE flat/bright daylight. PROGRAM warm cinematic: amber curtains, dark wood, lamp glow, plant, deep shadows, high contrast. Fresh frames confirm the background is *fully replaced* (kitchen/stairs/fridge → curtained room with bookshelf/lamp/painting) — not just a grade; subject clothing also darkens (grade on subject).

**Transitions:** Cut to/from silhouette interlude; words fade/blur in.

**Voice/narration:** English male, conversational, the narration *describes the edit while it happens* (meta-narration). Pace ~150wpm.

**Music/SFX (measured):** mean −16.5 dB, max −2.4 dB, LUFS −14.1, LRA 1.1 (very flat dynamics). Per-5s RMS: 0s −16.7, 5s −16.2. **No silence ≥0.4s at −40dB.** Inference: voice-forward with a low continuous bed (or none audible in gaps) — dynamics too flat for dramatic music swells.

**To reproduce with Muse's tools:**
- PIL/ffmpeg: warm grade (curves/eq/colorbalance + vignette), split-screen hstack + timecode drawtext, kinetic captions (whisper word timestamps → ASS with per-word styles), tracking-bracket overlay (OpenCV face detect every 3rd frame ≈ 10/s → drawtext/drawbox coords), interlude card (PIL), safe-zone arrows/box (PIL/drawbox).
- Needs user footage (the rough clip) — editing has NO 10s limit.
- Background replace: segmentation (rembg/MediaPipe) + composite — slow on CPU VM; practical route is Colab GPU. HD enhance: lanczos upscale + unsharp, or freefield upscale app on Colab.
- TTS: only if user wants re-voicing; normally keep original audio.
- Limits: 30-min render = hours on this VM (background); >45MB delivery needs Drive/link; Muse can't judge creative cuts like a human — transcript-driven cuts only.

**Fresh-frame notes vs old analysis:** Confirms all 8 elements. Extends: (a) the "10x" beat also shows FACE 0.939 readout (t4.2) — readout value changes, proving live tracking; (b) final frame's dashed box explicitly draws the Instagram safe zone — the analysis mentioned placement but not the drawn box; (c) arrows in t7.0 point at the caption area. No contradictions.

---

## PART 2 — Viral AI Tool Reels (OpenJarvis, 45s, @thetechtien)

**Hook (first 3s):** Iron Man hero shot (t0.5): giant stacked text "Claude ne $1 BILLION ka JARVIS khatam kiya" ($1 BILLION yellow, "khatam" red), "$1,000,000,000" in huge yellow at bottom, cyan face-scan brackets on the helmet, top bar "J.A.R.V.I.S • OPEN SOURCE • LOCAL", side data columns. Shocking claim + big number + pop-culture anchor in <1s.

**Beat timing (9 beats):** 0–3 HOOK → 3–8 REVEAL (t4: HUD core, "haan, Tony Stark wala… Ab FREE hai", "$1,000,000,000 → $0" struck through) → 8–13 PRODUCT (OpenJarvis + badges: Stanford, 14.6K, open source) → 13–16 OBJECTION (t14: '"Bhai, main coder nahi hoon" 😅' + "SCANNING USER / CODING SKILL 60%" red bar) → 16–23 HOW-TO 1 (t20: Claude Code terminal mockup, "> https://github.com/…/OpenJarvis install this for me") → 23–25 HOW-TO 2 (Gmail+Calendar arcs) → 25–32 DEMO (t26: Gmail "0 unread emails 😩" counter about to climb to 40; t32: HUD + waveform + '"Good morning. Aaj 3 emails zaroori hain."') → 32–38 COST (t38: laptop with HUD core, "subscription ✗" / "cloud bill ✗" red badges) → 38–45 CONTRAST+CTA (t44: DM banner "thetechtien sent you: setup link ✓ steps", giant cyan "JARVIS" comment box, blue Follow button with cursor).

**Animation style:** HUD rings rotate continuously; counters roll; typing animations; badges pop; envelopes fly; scale tilts. Something moves every 2–3s; no static shot >3s. 30fps smooth easing.

**Motion graphics devices:** rotating concentric HUD rings with glowing core; cyan perspective grid floor; corner brackets; fake telemetry columns (PWR/SYS/CPU left, hex right); strike-through price animation; credibility badges; scanning progress bar; terminal mockup (macOS traffic lights); Gmail inbox mockup; waveform visualizer; laptop mockup; balance scale; comment box + DM toast + Follow button.

**Cut rhythm:** Beat changes every ~3–7s via element swaps on the persistent HUD stage (background never changes) — reads as one continuous scene, not jump cuts.

**Text/captions:** Two layers: (1) big kinetic headlines top/centre (bold sans, white/yellow/red/green, ~10–15% frame height); (2) bottom-centre word-by-word captions, white on dark pill, current word bold (t0.5 "ne 1", t4 "wala", t8 "bhi zaroori nahi", t44 "dunga"). Roman Urdu + English tech terms.

**Coloring/grade:** Dark navy/black HUD world, cyan (#2EE6E6-ish) grid/rings, yellow/red/green semantic accents. Iron Man red/gold only in hook.

**Transitions:** Element pop/fade/slide on persistent stage; HUD core pulses between beats.

**Voice/narration:** Roman Urdu/Hindi male VO, energetic sales pace (~170wpm), English terms kept English. Every badge/counter lands on its spoken word.

**Music/SFX (measured):** mean −17.4 dB, max −1.3 dB, LUFS −14.05, LRA 2.5. Per-5s RMS −16.8…−18.5 (steady). **3 silences ≥0.4s:** 12.74–13.16 (0.42s), 39.98–40.40 (0.42s), 44.17–45.07 (0.90s tail). Inference: continuous bed ducked under VO; the two mid gaps are phrase breaths where the bed dips below −40dB; final 0.9s is a fade-out tail.

**To reproduce:**
- PIL/ffmpeg: HUD stage (rings/grid/telemetry as PIL layers + rotate via ffmpeg), counters (drawtext with time expressions), strike-throughs, badges, terminal/Gmail/comment mockups (HTML/CSS screenshots or PIL), kinetic captions (ASS), DM toast, scale.
- AI images: hero art only (original robot/AI core — avoid Marvel IP). **0 AI video clips needed.**
- TTS: Roman Urdu VO — user recording best; TTS quality must be verified per clip.
- Limits: no listening (can't verify SFX pops); Iron Man image is Marvel IP — replace with original art.

**Fresh-frame notes:** Confirms 9-beat structure. Extends: t26 shows counter at "0 unread" *before* climbing (analysis said "0 counts up to 40" — frame catches the start state); t8 is a pure HUD-core transition frame with only the caption "bhi zaroori nahi" — i.e., beats sometimes clear to the empty stage (breathing frame) — not noted in old analysis. No contradictions.

---

## PART 3 — Clean Motion Graphics Explainers (FreeLLMAPI, 28s, cookin.code)

**Hook (first 3s):** Glowing orange Claude starburst logo on black grid (t0.5: "run" fading in at top, "$100/mo" below logo) → $100/mo struck through, green FREE stamp, ∞ UNLIMITED badge. Paid→free in one beat.

**Beat timing (7 beats):** 0–4.3 HOOK → 4.3–8.5 NUMBER PROOF (t5: "7 billion" blue-highlighted, GitHub cat, counter mid-roll at 5,352,206,760) → 8.5–13.3 MODEL POOL (t9.5: "for models" + "Models in the pool / free tiers, one endpoint" card with 6 empty slots about to fill) → 13.3–16.3 REVEAL (t14: light grid, "Free" serif italic highlighted, freellmapi repo card 38.1k stars/5.1k forks/MIT, typing cursor) → 16.3–24.1 HOW IT WORKS (t18.5: "FreeLLMAPI server / localhost:3001 / ● running" + "/v1/messages ✳ Anthropic API format" chip, "as Claude's" highlighted) → 24.1–25.3 SETUP (t24.5: dark again, terminal "$ npx freellmapi se…" typing, "The setup takes" building) → 25.3–28.3 CTA (t27.5: cookin.code profile card "Following", Comments panel, "COOK" bubble, "Sent! Check your DMs", "straight to your DMs." with DMs highlighted).

**Animation style:** Smooth ease-out pops; counter rolls continuously; tiles stagger in; diagram builds node-by-node; dotted connector with moving dots; typing cursors. Camera fixed — all motion is graphic-internal. New beat every 2–4s.

**Motion graphics devices:** glowing logo; animated token counter; monthly bar chart; orbiting model icons; tile grid; repo card; architecture diagram (server card + connector + pool card); terminal window; timer pill; profile/comments mockups; **signature: blue text-selection highlight box with corner handles sweeping across the currently-spoken word** (visible t5 "7 billion", t14 "Free", t18.5 "Claude's", t27.5 "DMs.").

**Cut rhythm:** No cuts — continuous flow; section changes = background flip (dark→light at 13.3s reveal, light→dark at 24s setup) + elements fading/sliding.

**Text/captions:** Kinetic typography at **top** of frame, word-by-word build synced to VO; key words bold white, filler grey; serif italic for emphasis ("every single month", "Free", "Claude's", "DMs."); blue selection-highlight on the live word. Big numbers hero-scale.

**Coloring/grade:** Two palettes on one grid: dark (black + white/yellow/green) and light (off-white + dark text + blue/green). Grid persists across the flip.

**Transitions:** Background color flip; fade/slide element exchange; counter→chart→card continuous chain.

**Voice/narration:** English male, calm explainer pace (~160wpm), continuous 0–27.5s, zero dead air. Near-perfect word→visual sync (each model tile pops on its name).

**Music/SFX (measured):** mean −16.5 dB, max −2.2 dB, LUFS −14.18, LRA 2.6. Per-5s RMS −16.1…−16.6, last block 25s −18.7. **No silence ≥0.4s.** Inference: continuous bed ducked under VO with end fade (last-second dip to −47.9 dB per old per-second check; per-5s shows −18.7 for the 25–28s block, consistent).

**To reproduce:**
- PIL/ffmpeg + HTML/CSS: everything — counters, bars, tiles, diagram, cards, terminal, highlight sweep (ASS \clip or PIL per-word boxes), typing. **0 AI video clips, 0 AI images** (logos = brand assets).
- TTS: English VO feasible; user voice still best.
- Limits: highlight sweep needs word-level timestamps (whisper) — doable; brand logos need SVG/PNG assets.

**Fresh-frame notes:** Confirms all 7 beats + highlight device. Extends: t9.5 catches the pool card *empty* (slots outlined, tiles not yet in) — the build is staged card-first, tiles-second; t24.5 catches typing mid-command ("npx freellmapi se") confirming character-by-character typing. No contradictions.

---

## PART 4 — Chaptered App Guides (NectarLink, 66s, MadeToScale)

**Hook (first 3s):** t0.5: "Phone = PC" giant title (orange "="), phone mockup showing the app Home screen, top-right chapter pill "ANDROID × WINDOWS • 01 / 8", MadeToScale logo top-left, caption "Android phone" building. The chapter system is visible from frame 1.

**Beat timing (8 chapters):** 01/8 HOOK 0–6.6 → 02/8 NOT PHONE LINK 6.6–9.2 → 03/8 REVEAL 9.2–12.8 (t9 frame actually shows 03/8 pill with the NOT PHONE LINK stamp still on — see note) → 04/8 FEATURES 12.8–23.8 (t21: phone+laptop, "WiFi transfer 6%", four pills Notifications/Messages/Calls/Copy→Paste all ✓, caption "Photos aur files,") → 05/8 BETTER PART 23.8–33.9 (t30: "Good part → ⭐ BETTER PART", laptop with mirrored phone, "Wireless debugging (ek baar)" toggle ON green, "Screen mirror • 60 fps" pill) → 06/8 NO CLOUD 33.9–43.3 (t42: Cloud/Account/Login cards with red ✗, QR dialog "Scan with your phone", "Your WiFi" dashed line, green "End-to-end encrypted" pill) → 07/8 1 CONDITION 43.3–49.2 → 08/8 COMMENT LINK 49.2–65.9 (t57: "Us dost ko bhejo jo har 2 minute phone uthata hai" card, DM card with checklist, comment box "LINK" + Post button, caption "Comment karo LINK,").

**Animation style:** Smooth slide/fades; notification flies phone→laptop; file icons fly; WiFi bar 3%→100%; toggle flips; QR scan line; pills pop with stagger; progress bar fills continuously. Calm, premium pace — ~8s per chapter.

**Motion graphics devices:** chapter pill + orange progress bar (signature); device mockups with real app UI; accumulating feature pills with green ✓; myth-bust stamp "NOT PHONE LINK ✗" (red, rotated); strike-through "Good part"; toggle switch; QR pairing dialog; dashed WiFi connector; summary checklist card; comment box; Road-to-50K bar; Follow/Subscribe state-change buttons.

**Cut rhythm:** Chapter changes = pill increment + progress advance; visuals crossfade/slide. Phone+laptop persist across ch.1/4 for continuity; ch.2/3/6/7 use centered cards (breathing room).

**Text/captions:** Bottom, large white Devanagari/Hindi, word-by-word; keywords in white box (product terms) or orange box (actions: "nahi hai", "end to end encrypted", "LINK") — t9/t42/t57 confirm. Chapter titles in pill (mono caps).

**Coloring/grade:** Dark brown/black background, warm orange radial glow top-right, orange accent throughout; app UI is light lavender (contrast pop).

**Transitions:** Crossfade/slide; stamp slam; toggle flip; progress-bar continuity.

**Voice/narration:** Hindi (Devanagari captions) male VO, steady tutorial pace (~150wpm); narration ends 62.3s, final ~3.5s music-only end card.

**Music/SFX (measured):** mean −17.6 dB, max −2.0 dB, LUFS −14.27, LRA 2.1. Per-5s RMS −16.7…−18.9, final 60s block −20.1. **No silence ≥0.4s.** Inference: continuous bed under VO, music-only tail fading out.

**To reproduce:**
- PIL/ffmpeg + HTML/CSS: chapter template (pill+bar), pills, stamps, toggles, QR card, checklist, comment box — all reusable components. Device mockups need the app's real screenshots (user provides or from store listing). **0 AI video clips.**
- TTS: Hindi VO — verify quality; user recording preferred.
- Limits: Devanagari ASS rendering needs a Devanagari font (Noto Sans Devanagari) — available via fontconfig; test before promising.

**Fresh-frame notes:** One **timing nuance**: at t9 the pill already reads "NECTARLINK • 03 / 8" while the NOT PHONE LINK stamp (ch.02 content) is still on screen — the pill advances slightly *before* the visual swaps (or the stamp lingers into ch.03's first moment). Old analysis placed the stamp purely in ch.02; in practice there's a ~1s overlap. Also t21 confirms WiFi bar at 6% mid-animation (analysis said 3%→99%→100%). Otherwise confirms.

---

## PART 5 — SOC Security Tutorials (brute-force detection, 103s, @TechSupportWithAnish)

**Hook (first 3s):** t0.5: "Koi tumhara PASSWORD guess kar raha hai?" (PASSWORD in hot pink), Windows login card (Administrator, password dots, "The password is incorrect. Try again.", "trying: P@…"), hacker icon + "FAILED LOGINS 042" in pink, caption box below. Fear + climbing counter.

**Beat timing:** 0–4 HOOK → 4–10 TOPIC → 10–20 STEP 1 (t12: "STEP 1 / Event Viewer open karo", Win+R keycaps) → 20–30 STEP 2 (t28: "STEP 2 / Event ID 4625 dhundo", Event Viewer table, filter "4625", 6× Audit Failure rows, "Same account Administrator ×171") → 30–47 STEP 3 (t40: "STEP 3 / Source IP identify karo", Event Properties Details, fields listed, Workstation Name KALI highlighted purple) → 47–61 STEP 4 (t52: "STEP 4 / Pattern pehchano", ×173 in 2 minutes, IP 203.0.113.45, bar chart) → 61–87 STEP 5 (t68: PowerShell typing "Get-WinEvent -FilterHa…"; t88: full command + output rows + green pill "Last 24 hours ke failed logins") → 87–92 REMEMBER ("1 failed login ≠ Attack") → 92–103 CTA (t100: @TechSupportWithAnish card, Following ✓, "Let's become Cybersecurity Ready! 🔥").

**Animation style:** Counters climb (042→344, ×15→×347); typing in Run/filter/PowerShell; event list scrolls; field highlight moves down the Details list; bar chart spikes; red alert flashes. Slowest pace of the 9 (~20s/step) — teaching speed.

**Motion graphics devices:** STEP pills (color-coded: blue/pink/yellow/orange); simulated Windows UI (login, Event Viewer table, Properties dialog, PowerShell); verdict stamps (SUSPICIOUS!/BRUTE FORCE/PASSWORD SPRAYING); highlight boxes/circles on fields; hacker icon; counters; bar chart; REMEMBER card; profile CTA card.

**Cut rhythm:** Step pill marks sections; screens crossfade in workflow order (login→Event Viewer→PowerShell).

**Text/captions:** Bottom Devanagari word-by-word, keywords yellow/pink; big English titles ("BRUTE FORCE ATTACK", "SUSPICIOUS!"); monospace for commands/fields; "≠" symbol in REMEMBER.

**Coloring/grade:** Black background, hot pink/red accent, blue PowerShell, yellow highlights — security-console look.

**Transitions:** Crossfades between simulated screens; stamp slams.

**Voice/narration:** Hindi male, instructional pace (~140wpm); reads the PowerShell command aloud piece by piece (64–83s) — deliberately slow. Whisper gap 12.8–30.8s in old transcript is a transcription miss, not silence (captions carry it).

**Music/SFX (measured):** mean −17.6 dB, max −0.5 dB, LUFS −14.31, LRA 2.7. Per-5s RMS −16.2…−19.3 (widest spread of the tool reels). **8 silences ≥0.4s:** 3.82 (0.44s), 12.76 (0.44s), 35.57 (0.45s), 41.99 (0.44s), 71.22 (0.42s), 92.26 (0.41s), 94.61 (0.41s), 101.78–102.89 (1.11s tail). Inference: **voice-forward mix, little/no music bed** (gaps drop below −40dB between phrases); no end fade — level holds to ~100s (−17.8) then hard tail silence. This is the ONLY format with true-quiet phrase gaps.

**To reproduce:**
- PIL/ffmpeg + HTML/CSS: Windows UI mockups (Event Viewer table, PowerShell) as reusable templates; typing animations; counters; stamps; highlight boxes. **0 AI video clips.**
- TTS: Hindi instructional VO feasible; command must be read exactly — safer to show text + short VO.
- Limits: exact command syntax must come from on-screen text (whisper garbles it); longest runtime of the 9 (103s) = most mockup work.

**Fresh-frame notes:** Confirms structure. Extends: t28 counter reads ×171 (analysis range ×15→×214 — frame catches mid-climb); STEP pill colors rotate per step (1=blue, 2=pink, 3=yellow, 4=orange, 5=blue) — old analysis didn't note color-coding; t40 shows the highlight on Workstation Name with Source Network Address still dimmed below (staged reveal, field by field). No contradictions. Fresh silencedetect found 8 gaps vs old analysis's 5 (adds 92.26, 94.61, and the 1.11s tail) — old count was from a partial pass; conclusion (voice-forward) unchanged.

---

## PART 6 — Mascot-Led Tool Reels (PhoneBox, 27s, @botsgone.wild)

**Hook (first 3s):** t0.5: solid red background, white serif "Don't throw away", pixel-art mascot (messy brown hair, glasses, red headphones, black hoodie) holding a cracked phone with cobweb + dust, worried face, yellow emphasis marks. Emotion + "don't throw it away" in <1s.

**Beat timing:** 0–2.3 HOOK (red) → 2.3–4.6 REVEAL (t3.5 dark: phone desk-panel UI 12:17, Spotify "Midnight Circuit", CPU/GPU/RAM/Network widgets, "a desk panel", footer "phonebox by ersinkoc · MIT · footage: the project's live demo (made-up data)") → 4.6–7.3 SOURCE (red: mascot pointing up, PhoneBox logo/badges) → 7.3–11.6 FEATURE TOUR (t8 dark: PROCESSOR card AMD Ryzen 9 7950X 20% 55°C + graph, "It shows your CPU,") → 11.6–15.2 KILLER FEATURE (t12.5: permission dialog "Run a command: git push origin main --force-with-lease", Deny/Allow, "When Claude needs permission,") → 15.2–17.8 BONUS (usage rings) → 17.8–20.1 SCALE (t18.5 red: layout editor window, "16 widgets" counter mid-climb, mascot at laptop excited) → 20.1–22.7 CTA JOKE (permission parody, Deny pressed) → 22.7–23.7 LINK (red: pointing down) → 23.7–27.1 BRAND (t24.5 red: "Bots Gone Wild / EVERY NEW AI SKILL AND MCP, EXPLAINED / @botsgone.wild", mascot waving with phone on stand).

**Animation style:** Mascot is static poses swapped per beat (6 poses: worried/pointing-up/at-laptop/smug/pointing-down/waving) — no character animation; UI cards slide/fade; counter 0→113; dialog tap→toast. Hard red↔dark flips.

**Motion graphics devices:** mascot character (host); phone mockup; widget cards; permission dialog + toast; usage rings; layout-editor window; widget counter; platform pills.

**Cut rhythm:** Color flip IS the transition (red=host talking, dark=product showing); ~2–4s per beat.

**Text/captions:** Serif display headlines on red; word-by-word bottom captions on dark (current word bold white, key word red: "panel", "CPU,"); pills for platforms/stats; honesty footer in tiny mono.

**Coloring/grade:** RED world (#E33-ish solid) vs DARK world (near-black teal). Mascot: black hoodie/red drawstrings echo the red world.

**Transitions:** Hard color flips; fade/slide within worlds.

**Voice/narration:** English male, friendly pace (~160wpm); each widget card lands on its spoken name; "Denied." lands on the toast.

**Music/SFX (measured):** mean −17.4 dB, max −1.0 dB, LUFS −14.11, LRA 2.3. Per-5s RMS −16.5…−17.9, final 25s block −28.0. **No silence ≥0.4s.** Inference: continuous bed under VO, ~2s fade-out under brand card.

**To reproduce:**
- AI images: mascot character sheet + 6 poses (media image tools) — the only format besides 7/8 needing character art; reuse across episodes.
- PIL/ffmpeg + HTML/CSS: red/dark worlds, serif headlines, UI cards (or project's own demo screenshots + honesty footer), counter, dialog/toast, captions. **0 AI video clips.**
- TTS: English VO feasible.
- Limits: mascot consistency across poses (same face/hair/headphones) — generate sheet first, pose from it; pixel-art style must hold.

**Fresh-frame notes:** Confirms two-worlds + 6 poses. Extends: t3.5 desk panel shows more widgets than analysis listed (Network 9.0 MB/s, RAM 21.1GB, "Claude 34% · Codex 12% · 1 waiting" status line); t18.5 counter at "16 widgets" mid-climb (analysis: 0→9→48→108→113 — frame catches an intermediate value, so the climb is smooth, not just those stops). No contradictions.

---

## PART 7 — Animated Story Episodes ("ZERO | EP 01", 66s, NOVRIFT)

**Hook (first 3s):** t0.5: hero face front-on, red seven-segment "00:00:03" above his head, crowd silhouettes with white clocks behind, giant white "EVERYONE" at bottom, top bar "NOVRIFT / ZERO | EP 01". Countdown + face + mystery in <1s; narration "Everyone dies at zero." then 2–5s of *visual-only* countdown (no VO).

**Beat timing (16 beats):** 0–3 HOOK → 3–7 TWIST (t5: eyes closed, half-face halftone shadow, red rim light, "-00:00:02") → 7–10 THREAT+TITLE → 10–17 WORLD RULE (t14: old man on bench, "00:00:02", subtitle "It counts down to the second you die,") → 17–22 BACKSTORY → 22–26 ANOMALY → 26–31 COLLECTOR (t28: giant clock-headed silhouette over crowd with phones, hero small at left "-00:00:25", subtitle "It comes when your clock runs out,") → 31–35 RULE 1 (t32: cracked white clock face, red minute hand, red "RULE 1" box) → 35–38 CHASE BEGINS → 38–43 CHASE (t38: Collector left, hero running right with speed lines, "-00:01:15") → 43–47 RULE 2 → 47–51 ESCAPE (t48: Collector framed in subway doors, hero's spiky hair silhouette foreground, "-00:02:45", subtitle "So I counted the ticks…") → 51–56 PHONE (t52: lock screen Tuesday 4:15, "Mom — 11 missed calls" red, subtitle "Then I saw my phone.") → 56–60 TWIST (eye reflection) → 60–62 REVELATION → 62–66 NEXT EP (t64: "-00:03:12", "NEXT • EP 02 / ELEVEN MISSED CALLS", LIKE/SHARE/FOLLOW icons, "FOLLOW FOR EP 02").

**Animation style:** Limited animation — still illustrated frames + slow push-ins/pans + parallax city layers + small motions (ticking hands, falling cane, closing doors, speed lines). Flat vector, bold outlines, halftone shadow dots. 30fps container, ~12fps feel on character motion.

**Motion graphics devices:** **live negative-clock HUD** (counts up in real time = episode timer, signature); RULE cards (cracked clock face); persistent top bar; heartbeat flatline; eye close-ups with reflections; speed lines; phone lock-screen UI; end card with social icons.

**Cut rhythm:** Hard cuts between beats (~4s each); RULE cards as chapter breaks; eye close-up as recurring transition.

**Text/captions:** Bottom-centre white subtitles sentence-by-sentence (black outline); giant condensed bold for "EVERYONE"/"ZERO"/"ELEVEN MISSED CALLS"; red boxes with black text for RULE 1/2; seven-segment red digits for clocks.

**Coloring/grade:** Strict monochrome (greys/black/white) + RED only (clocks, eyes, title, RULE boxes, missed-call badge, rim light). Halftone dots in shadows.

**Transitions:** Hard cuts; clock-face wipe; RULE-card breaks; eye-reflection match cuts.

**Voice/narration:** Calm young male English, short sentences, deliberate pauses (2–5s countdown, 61–63s ticking — silence as storytelling). ~130wpm with gaps.

**Music/SFX (measured):** mean −16.9 dB, max −2.0 dB, LUFS −14.80, LRA **4.0** (widest dynamics of all 9). Per-5s RMS: peaks 5s −15.1, 60s −14.9; troughs 20s −19.5, 55s −19.8; final 65s −28.2. **Only silence: 65.29–66.03 (0.74s tail).** Inference: dark ambient tension bed with real dynamic swells (quiet/loud storytelling), ticking/flatline SFX inside the mix, fade-out final second. (SFX presence is inference from the premium-prompt/analysis + level shape — cannot be heard.)

**To reproduce:**
- AI images: illustrated frames per beat (hero, Collector, crowd, bench, subway, phone) in locked style (see PART7-PREMIUM-PROMPT.md style-lock) — ~10–16 stills.
- AI video clips: **optional** — reference is stills+camera moves; can do 0 clips (zoompan/parallax in ffmpeg) or a few 3–5s clips for chase/doors. Practical Muse route: stills + zoompan + PIL clock HUD overlay (drawtext time expression) + RULE cards (PIL) + subtitles (ASS).
- TTS: English calm narration — feasible; pauses must be scripted (silence beats).
- Limits: character consistency across stills (hero face/hair, Collector silhouette) — use reference-locked prompts; clock HUD must count in real time (ffmpeg `text='%{eif\:…}'` or pre-rendered frames); no true lip-sync needed (no talking close-ups with mouth movement — faces are mostly static/eyes-closed).

**Fresh-frame notes:** Confirms all 16 beats + clock-as-timer (t28 −00:00:25 at ~28s, t38 −00:01:15 at ~38s — wait: −00:01:15 = 75s of story time at 38s of video, so the clock runs ~2× real time in the chase section, or the chase compresses story time; t48 −00:02:45 at 48s, t64 −00:03:12 at 64s — the offset grows then stabilizes ~+128s. Old analysis claimed "clock value matches elapsed time" — fresh frames show it counts up continuously but **ahead** of wall-clock (story time > video time after the backstory jump). Minor correction, device unchanged.) Also t5 confirms halftone dot shading on the shadow half-face. No other contradictions.

---

## PART 8 — Lip-Sync Character Explainers ("Find Skills", 30s, @jako.frames)

**Hook (first 3s):** t0.5: "01 / 11 — CLAUDE SKILLS" pill + progress bar, wall of floating skill chips (video, seo, figma, ui-ux, blender, security, python…), giant glowing yellow "988" (counting toward 999) + "CLAUDE SKILLS", caption "There are thousands" ("thousands" orange italic serif), chibi character (black hair, sunglasses, Barcelona-style jersey) mouth open "o". Scale + character in <1s.

**Beat timing (11 micro-chapters, ~2.7s each):** 01 CLAUDE SKILLS → 02 ONE SKILL (t4.5: giant orange "1", "ONLY ONE", "masterpiece" serif, character in orange frame, sunglasses on, arms out) → 03 PRICE → 04 REAL TALK (sunglasses up on forehead) → 05 EVERY FIELD (t10: Design/Video/Code cards popped, "code" serif caption, character pointing, sunglasses off) → 06 PROBLEM (404s, TIME SPENT 01:11:38) → 07 THE FIX (t16: terminal "> find a skill for editing reels / searching the internet…", "for you" with orange box on "you", character happy pointing) → 08 THE NAME (spotlight, hands on cheeks) → 09 THE FILE (t22: "claude skills — search" window, "it online", character pointing) → 10 INSTALL → 11 GET IT (t28: comment bar + "@jako.frames sent you find-skills.zip" + green ✓, "send it to you" with orange box on "it", sunglasses back on, fist up).

**Animation style:** Character poses/expressions swap per beat; mouth shapes change with speech (open-o / smile / flat / wavy); chips drift; cards pop staggered; terminal types; 404 windows pile; counter runs. Fastest cut rhythm of the 9.

**Motion graphics devices:** 11-chapter pill + progress bar; floating skill-chip wall; giant "999"/"1" numerals; skill cards; search/404 windows; TIME SPENT counter; terminal; zip file card; install UI; DM mockup; giant outlined background words (ONE/EVERY FIELD/REAL TALK/READY/COMMENT); spotlight; orange frame.

**Cut rhythm:** Chapter change every ~2.7s (pill+bar advance); character persists, world swaps around him.

**Text/captions:** Word-by-word; current word in orange box ("you", "it") or orange italic serif ("thousands", "masterpiece", "code", "online"); chapter titles in pill; giant outlined bg words as depth layer.

**Coloring/grade:** Dark background, warm orange-brown radial glow, grid floor, dust particles; orange accent (bar, boxes, "1", zip icon). Background hue shifts subtly per chapter (t16 blue-ish for THE FIX).

**Transitions:** Crossfade/slide per chapter; sunglasses on→up→off→on as reaction device.

**Voice/narration:** English male, upbeat explainer (~170wpm); mouth moves with voice rhythm; expressions land on emotional beats.

**Music/SFX (measured):** mean −16.8 dB, max −0.6 dB, LUFS −14.23, LRA 2.9. Per-5s RMS −15.8…−18.7. **No silence ≥0.4s; no end fade** (25s block −16.6, level to end). Inference: continuous bed under VO, hard end (no tail fade — unique with Part 5).

**To reproduce:**
- AI images: chibi character sheet + per-beat poses/expressions/mouth shapes (media image tools).
- PIL/ffmpeg + HTML/CSS: chapter template, chips, cards, terminal, DM, captions, bg words. **0 AI video clips** if mouth-swap approach used.
- **Lip-sync (hard limit):** Muse's video tool has no lip-sync control. Options: (a) mouth-shape variants swapped per word in ffmpeg (approximate — works at chibi scale, ~6 mouth shapes); (b) hosted lip-sync tool for talking segments. State honestly before promising true phoneme sync. Fresh frames confirm mouth *varies* per beat; per-phoneme accuracy cannot be verified from stills.
- TTS: English VO feasible; mouth timing from whisper word timestamps.

**Fresh-frame notes:** Confirms 11 chapters + sunglasses device (on t0.5/t4.5/t28, off t10/t16/t22). Extends: t0.5 counter reads **988** mid-count (analysis said "999" — it's an animated count-up to 999, frame catches 988); t16 background is blue-shifted vs the usual orange glow (per-chapter hue shift — analysis said consistent orange); t22 search window shows skeleton bars (loading state) before results — staged UI. No contradictions on structure.

---

## PART 9 — Event Countdown Tool Reels (GTA 6 clipping, 35s, classified.ai)

**Hook (first 3s):** t0.5: GTA VI logo (purple/pink/orange gradient) over Vice-City-style backdrop, "OUT WORLDWIDE / NOV 19, 2026", caption "GTA 6 aane" ("GTA 6" yellow). Event + date + urgency instantly; "5 DAYS left" + ticking countdown follows at 1–2s.

**Beat timing:** 0–2 HOOK → 1–2 COUNTDOWN → 2–6 PROMISE (t5: "3 FREE AI TOOLS", three locked cards 01/02/03 with FREE pills + padlocks, host in rounded frame bottom over giant yellow "FREE") → 6–9 OPPORTUNITY (Twitch mockup, viewers 103,840→212,480) → 9–14 MODEL (t11: "ONE LONG STREAM" filmstrip 08:14:09 → "SMALL VIRAL CLIPS", 3 clip cards NO WAY 0:24 / HE LANDED IT 0:31 / DAY 1 CHAOS 0:18, caption "chote viral clips") → 14–15 TERM ("THIS IS CALLED CLIPPING") → 15–22 TOOL 01 OPENSHORTS (t17: "01 FREE TOOL OPENSHORTS", long-video 3:42:10 gameplay, "DROP A LONG VIDEO") → 22–27 TOOL 02 AUTOCLIP (t23: "02 FREE TOOL AUTOCLIP", GitHub card zhouxiaoka/autoclip 1.8k forks, caption "Doosra hai Auto") → 27–31 TOOL 03 OPUS CLIP → 31–35 CTA (t33.5: "ALL 3 LINKS", three "Link locked" cards, classified.ai comment box 24.8K likes, "like kariye,", host frame).

**Animation style:** Countdown ticks; viewer counter climbs; stream timer runs; upload bars 0→100%; AI scan + score pops (88/94/91…); cards slide; comment types. Numbers move in almost every beat.

**Motion graphics devices:** countdown timer; locked tool cards (curiosity device, returns at CTA); Twitch/stream mockup; filmstrip timeline; clip cards with durations; GitHub cards; score badges; upload progress; comment/DM mockups; talking-head rounded frame (host: glasses, cap, denim jacket, hexagon lights).

**Cut rhythm:** Section headers mark beats ("IF I STARTED TODAY", "AFTER NOV 19", "ONE LONG STREAM", "01/02/03 FREE TOOL", "ALL 3 LINKS"); crossfade/slide; host frame appears/disappears (2–6s, 15s, 27–35s).

**Text/captions:** Gradient display type (pink/orange on dark purple — GTA palette); Roman Urdu word-by-word bottom captions, keywords yellow ("GTA 6", "tools", "viral", "Auto", "kariye"); pills ("FREE", "₹0 RUNS ON YOUR PC", "No PC needed").

**Coloring/grade:** Dark purple base + GTA gradient (purple→pink→orange) + yellow accents; host segment warm red wall.

**Transitions:** Header-led crossfades; locked-card shimmer; host frame slide-in.

**Voice/narration:** Roman Urdu male (host's own voice, on-camera segments), energetic (~170wpm); counters climb on their spoken claims.

**Music/SFX (measured):** mean −16.0 dB (loudest mean of the 9), max −2.7 dB, LUFS −14.14, LRA 1.9 (flattest with Part 1). Per-5s RMS −15.6…−16.7 (very steady). **No silence ≥0.4s.** Inference: continuous bed under VO, soft tail (no hard fade; old per-second check: 35s −18.7).

**To reproduce:**
- PIL/ffmpeg + HTML/CSS: countdown, counters, locked cards, stream/GitHub/comment mockups, gradient type, captions. Gameplay b-roll: user's own footage (Rockstar footage in reference is theirs — don't reuse). Talking-head slot: user's own recording (Part 1 workflow) or mascot host (Parts 6/8). **0 AI video clips.**
- TTS: Roman Urdu — user voice best (host trust); TTS verify per clip.
- Limits: format needs a real dated event (GTA 6 date already passed 19 Nov 2026 — reuse for next event); numbers (stars/scores) must be fact-checked per tool.

**Fresh-frame notes:** Confirms all beats. Extends: t5 host frame has giant yellow "FREE" *behind* the host (depth typography — analysis mentioned gradient type but not this host-behind-text layer); t33.5 like count reads 24.8K (analysis said 24.2K — counter animates, frame catches later value). No contradictions.

---

## Cross-format summary

### Shared devices (appear in 3+ formats)
1. **Comment-keyword → DM CTA** (Parts 2, 3, 4, 8, 9 — JARVIS/COOK/LINK/FIND/CLIP) with comment-box typing + DM toast mockups. The single most reused mechanic.
2. **Chapter/step system + progress bar** (Parts 4: 8 chapters, 5: 5 steps, 8: 11 chapters; Part 9 section headers; Part 7 RULE cards as chapters).
3. **Word-by-word kinetic captions synced to VO** (all except 7 which uses sentence subtitles) — current-word highlight via pill (2), blue selection sweep (3), white/orange boxes (4), yellow (5, 9), bold+red (6), orange box/serif (8).
4. **Animated counters/numbers as proof** (2: $1B→$0, 40 emails; 3: 7B tokens; 4: WiFi %; 5: failed logins ×347; 6: 113 widgets; 8: 999 vs 1, 01:11:38; 9: viewers, scores, stars).
5. **Screen mockups instead of screen recordings** (terminals, Gmail, GitHub cards, Event Viewer, PowerShell, comment boxes, DM toasts — Parts 2–6, 8, 9).
6. **Persistent stage** — one background/theme holds while elements swap (2 HUD, 3 grid, 4 dark+glow, 8 glow+grid, 9 purple); cuts are element exchanges, not scene changes (except 7's hard cuts, 1's live take).
7. **Credibility badges** (stars/forks/MIT/open-source — Parts 2, 3, 4, 6, 9).
8. **Strike-through / stamp verdicts** (2: $1B struck; 3: $100/mo struck, FREE stamp; 4: NOT PHONE LINK stamp, Good→BETTER; 5: SUSPICIOUS!/BRUTE FORCE stamps).
9. **Continuous music bed ducked under VO, ~−14 LUFS, no true silence** (Parts 2, 3, 4, 6, 8, 9 by measurement; Part 1 flat/voice-forward; Part 5 voice-forward with real gaps; Part 7 dynamic tension bed, LRA 4.0).
10. **Hook = big number or shocking claim in first 2s** (all 9).

### Audio measurement table (fresh, 26 Nov 2026)

| Part | Mean | Max | LUFS-I | LRA | Silences ≥0.4s @−40dB | Per-5s RMS range | End behavior |
|---|---|---|---|---|---|---|---|
| 1 | −16.5 | −2.4 | −14.11 | 1.1 | none | −16.7…−16.2 | level |
| 2 | −17.4 | −1.3 | −14.05 | 2.5 | 3 (12.7s, 40.0s, 44.2s tail 0.9s) | −18.5…−16.8 | fade tail |
| 3 | −16.5 | −2.2 | −14.18 | 2.6 | none | −18.7…−16.1 | fade (last block dip) |
| 4 | −17.6 | −2.0 | −14.27 | 2.1 | none | −20.1…−16.7 | music-only tail, fade |
| 5 | −17.6 | −0.5 | −14.31 | 2.7 | **8** (3.8, 12.8, 35.6, 42.0, 71.2, 92.3, 94.6, 101.8 tail 1.1s) | −19.3…−16.2 | no fade, hard tail |
| 6 | −17.4 | −1.0 | −14.11 | 2.3 | none | −28.0…−16.5 | ~2s fade |
| 7 | −16.9 | −2.0 | −14.80 | **4.0** | 1 (65.3s tail 0.74s) | −28.2…−14.9 | fade final second |
| 8 | −16.8 | −0.6 | −14.23 | 2.9 | none | −18.7…−15.8 | no fade |
| 9 | −16.0 | −2.7 | −14.14 | 1.9 | none | −16.7…−15.6 | soft tail |

All 9 sit at ≈ −14 LUFS integrated (social-ready loudness). Inference (cannot listen): 7 of 9 use a continuous bed ducked under VO; Part 5 is voice-forward; Part 7's bed swells dynamically. Genre/track/SFX cannot be named from levels.

### Reproducibility ranking (ffmpeg/PIL/TTS alone, easiest → hardest)

1. **Part 3 — Clean Motion Graphics Explainers** ⭐ Easiest. 100% graphics, no characters, no footage, no AI clips/images. Counters/tiles/diagram/highlight-sweep all PIL/ffmpeg/HTML. English TTS viable.
2. **Part 2 — Viral AI Tool Reels.** Same graphics pipeline + 1 hero image (AI-generated, original). Roman Urdu VO is the only friction (user recording preferred).
3. **Part 9 — Event Countdown Tool Reels.** Graphics + counters + locked cards; needs a dated event + (optionally) user talking-head clip or gameplay b-roll.
4. **Part 4 — Chaptered App Guides.** Graphics + chapter template; needs real app screenshots; Devanagari captions (font check needed); Hindi VO.
5. **Part 5 — SOC Security Tutorials.** Graphics + Windows UI templates (reusable); longest (103s) = most mockup screens; exact command text handling; Hindi VO. Voice-forward mix = simplest audio.
6. **Part 6 — Mascot-Led Tool Reels.** Needs mascot character sheet + 6 poses (AI images) once, then graphics. English TTS viable.
7. **Part 1 — Rough clip → professional clip.** Needs user footage; grade/captions/tracking all doable; background-replace needs Colab GPU segmentation; long renders on CPU VM.
8. **Part 7 — Animated Story Episodes.** Needs ~10–16 style-locked AI stills + story bible; stills+zoompan route works (0 AI clips possible); clock HUD + RULE cards are PIL; character consistency is the risk.
9. **Part 8 — Lip-Sync Character Explainers** ⭐ Hardest. Everything in Part 6 *plus* lip-sync: no native lip-sync control — mouth-swap approximation or hosted tool required. Do not promise true phoneme sync.

**Practical first builds:** Part 3 or Part 2 (both need only a topic/tool name + script; Part 2's OpenShorts script already exists). Part 7 is already in production (ZERO EP 01). Parts 6/8 unlock after a character sheet exists.

### Contradictions / corrections vs old analyses (fresh frames + measurements)
- **Part 4:** chapter pill advances to 03/8 while ch.02's stamp is still on screen (t9) — ~1s pill/visual overlap; old analysis implied clean separation.
- **Part 5:** silencedetect finds **8** gaps, not 5 (adds 92.26s, 94.61s, 1.11s tail); STEP pills are color-coded per step (not noted before).
- **Part 7:** clock HUD counts up continuously but runs **ahead** of video wall-clock after the backstory (t38 −00:01:15 at 38s; t64 −00:03:12 at 64s) — old claim "matches elapsed time" is approximate, not exact.
- **Part 8:** "999" is an animated count-up (t0.5 = 988 mid-count); background hue shifts per chapter (t16 blue) vs "consistent orange".
- **Part 9:** like counter animates (24.8K at t33.5 vs 24.2K noted before); host-behind-giant-"FREE" depth layer not previously noted.
- **Part 2:** empty-stage breathing frames exist (t8: HUD core + caption only).
- **Part 6:** widget counter climbs smoothly through intermediate values (16 at t18.5), not just the logged stops; desk panel has extra widgets/status line.
- **Part 1:** final frame draws an explicit dashed Instagram safe-zone box + arrows (extends, not contradicts).
- No structural contradictions: all beat lists, formulas, and style claims in the 9 analyses held up against fresh frames.
