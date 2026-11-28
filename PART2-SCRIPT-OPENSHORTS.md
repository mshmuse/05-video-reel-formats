# Part 2 — First Reel Script: OpenShorts (Viral AI Tool Reels)

Status: DRAFT script, ready for the user's approval — NOT produced yet.
Built: 22 Nov 2026, evening (17:31 PKT). Target length ~45s, matching the Part 2 reference (45.16s).
Formula: Part 2's 9 beats (PART2-ANALYSIS.md). Facts: PART9-ANALYSIS.md (OpenShorts tool 01).
Voice: Roman Urdu/Hindi narration, English tech terms kept in English — same as the reference reels.

## Facts used (all verified from the reference analyses)

- OpenShorts: open-source AI clip generator — long video daalo, AI khud viral moments dhoond ke 9:16 vertical clips bana deta hai. AI moment detection, face tracking, auto subtitles, dubbing. Self-host free with Docker (MIT licence); cloud GPU plan $12/mo se shuru.
- GitHub: mutonby/openshorts — **~9,200 stars, ~2,000 forks (checked 22 Nov 2026: 9,206 stars / 1,922 forks on 19 Nov; 9,545 stars / 2,007 forks per mcpskull ~21 Nov)**. CORRECTION 23 Nov: script mein pehle "1.1K forks" likha tha — wo purana/ghalat tha; sahi figure ~2K forks aur ~9.2K stars hai, jo reel ke liye behtar social proof hai.
- Free-plan nuance (checked 22 Nov 2026, toolsiftly + internetoolbox + dev.to): hosted free plan = pehli video 60 min tak, phir 20 min/month, watermark ke saath; paid $12/mo se. Self-host free hai lekin AI features ke liye **Gemini API key chahiye** (Settings mein daalni hoti hai; `docker compose up --build`). Is liye reel mein "₹0" hamesha self-host se jorna hai, aur Beat 5 ke 2 steps mein key wala step chhupana nahi — neeche correction dekho.
- Fork lineage note: "forked from KamituAutoClipper/Autoclip-vertical" wala daawa verify nahi hua (GitHub API snapshot mein parent kamilstanuch/Autocrop-vertical dikha, lekin wo snapshot Mar 2026 ka stale hai) — narration mein ye line hai hi nahi, is liye reel par koi asar nahi; sirf yahan note hai, dobara bolne se pehle verify karna.
- Reference demo (Part 9, 17s frame se verified): 3:42:10 ki video daali → AI scanning → scores 88 / 94 / 91 → vertical clips with auto subtitles → on-screen "₹0 RUNS ON YOUR PC".
- GTA 6 angle (Part 9 note): GTA 6 19 Nov 2026 ko out ho gaya — countdown khatam, clipping opportunity AB live hai, streamers ghanton stream kar rahe hain. Is liye demo example mein GTA 6 stream use ki hai — "5 din baaki" wala hook dobara NAHI use karna.
- CTA mechanic (Parts 2 + 9, dono mein same): comment mein keyword likho → DM mein link.
- IP note (Part 2 analysis): reference mein Iron Man image thi (Marvel IP) — apni reel ke liye original/AI-generated hero art use karni hai, takedown risk se bachne ke liye.

## The script — 9 beats, ~45s

### Beat 1 — HOOK (0–3s)
- **Narration:** "8 ghante ki stream ki — ek bhi viral clip nahi bana?"
- **On-screen:** "8 HOURS STREAM" → strike-through → "0 VIRAL CLIPS"; bade yellow text mein "8 GHANTE = 0 CLIPS?"
- **Visual:** dark HUD background, timer counting 08:00:00, red "0 clips" stamp.

### Beat 2 — FREE REVEAL (3–8s)
- **Narration:** "Ab clipping bhi free ho gayi. Naam hai OpenShorts — ₹0, tumhare PC par chalta hai."
- **On-screen:** "CLIPPING = FREE ✓"; "$12/mo → ₹0" animation; green "FREE ✓" badge.
- **Visual:** HUD rings spin up, "OPENSHORTS" logo reveal.

### Beat 3 — PRODUCT (8–13s)
- **Narration:** "Open source hai, GitHub par hai — AI khud viral moments dhoondta hai, face track karta hai, subtitles bhi khud lagata hai."
- **On-screen badges (pop-in):** "🔓 open source" · "⭐ 9.2K stars" · "🎯 AI moment detection" · "💬 auto subtitles".
- **Visual:** badges pop around the logo; GitHub page mockup flash.

### Beat 4 — OBJECTION JOKE (13–16s)
- **Narration:** "Ab tum bologe — bhai, main editor nahi hoon."
- **On-screen:** "MAIN EDITOR NAHI HOON 😅" + joke panel "EDITING SKILL 60% → 0%".
- **Visual:** progress bar drains to 0%, then flips to "AI EDITOR: ON ✓".

### Beat 5 — HOW-TO, 2 steps (16–23s)
- **Narration:** "Step 1 — lambi video daalo. Step 2 — AI clips + scores dega. Bas."
- **On-screen:** "STEP 1: VIDEO DAALO" → "STEP 2: AI SCORES DEGA"; terminal/Docker mockup: "docker run openshorts".
- **Visual:** typing animation, "SCANNING…" progress bar, timer "0:02".
- **Correction 23 Nov (honesty fix):** self-host par pehli baar Gemini API key Settings mein daalni hoti hai — ye step chhupaya to viewers atak jayenge. Narration mein ek chhoti line add karo: "Pehli baar free Gemini key daalo — bas ek dafa." Ya on-screen chhota note: "SETUP: FREE GEMINI KEY (1-TIME)". "Bas 2 steps" ka daawa phir bhi theek rehta hai (setup ek dafa, use har baar 2 steps).

### Beat 6 — DEMO (23–32s)
- **Narration:** "Dekho — 3 ghante 42 minute ki stream daali, AI ne scores diye: 88, 94, 91. Vertical clips, subtitles ke saath — tayyar."
- **On-screen:** "3:42:10" → scanning → scores "88 / 94 / 91" counting up; vertical 9:16 clip mockups with captions "THIS JUMP IS…", "WAIT FOR…".
- **Visual:** long-video bar shrinks into three vertical clips; subtitles animate word by word.

### Beat 7 — COST (32–38s)
- **Narration:** "Mahine ka kitna? ₹0. Na subscription, na cloud ka bill — sab tumhare PC par."
- **On-screen:** "$12/mo" struck through → "₹0 / MONTH"; badges "subscription ✗" · "cloud bill ✗".
- **Visual:** laptop graphic with OpenShorts on screen; "$0" giant green.

### Beat 8 — CONTRAST (38–41s)
- **Narration:** "Doosre tools ke paid plans lo, ya ek link se free clipping shuru karo."
- **On-screen:** balance scale — "PAID PLANS" vs "EK LINK 🔗" (link side wins).
- **Visual:** tilting scale, same as Part 2 reference beat 9.

### Beat 9 — CTA (41–45s)
- **Narration:** "Comment karo CLIP — teeno tools ka link DM mein bhej dunga. Follow karo, agla tool kal."
- **On-screen:** "COMMENT 👇 CLIP" + comment box typing "CLIP" → DM notification "link sent ✓" → "Follow → Following ✓".
- **Visual:** comment box + DM mockup, same mechanic as Parts 2 and 9.

## Narration word count check
~135 words total — 45s ke liye natural pace (Part 2 reference: ~140 words / 45s).

## Still open (user se, jaldi nahi)
1. Sab se bara channel kaunsa hai — reel wahin post hogi (7–8 channels: gaming / education / AI / AMV / trading / funny).
2. 21 Nov ko "main tumhein ek bande ki…" — wo creator/reference kaun hai? Quality bar wahi set karega.
3. Narration: user ki apni awaaz best hai (Part 2 analysis) — voice note se record karein, ya TTS try karein (quality pehle verify karni hogi).

## Production notes (jab approval mile)
- Hero art: original/AI-generated (Iron Man jaisi Marvel IP nahi).
- "₹0" hamesha self-host (PC) se jorna hai — hosted free plan mein watermark + 20 min/month limit hai, wo reel mein na chhupana (checked 22 Nov 2026).
- Captions: kinetic, bottom-centre, white text on dark pill (Part 2 style); motion graphic har 2–3 sec.
- Mockups as graphics (terminal, scores, comment box, DM) — real screen recording nahi.
- Editing user footage se nahi — ye AI-graphics reel hai; 10s generation limit yahan apply nahi hoti kyunke clips ffmpeg motion graphics se banenge (Part 1 note: editing ki koi length limit nahi).
