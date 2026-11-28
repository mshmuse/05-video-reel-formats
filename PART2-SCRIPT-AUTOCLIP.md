# Part 2 — Second Reel Script: AutoClip (Viral AI Tool Reels)

Status: DRAFT script, ready for the user's approval — NOT produced yet.
Built: 23 Nov 2026, morning (09:30 PKT). Target length ~45s, matching the Part 2 reference (45.16s).
Formula: Part 2's 9 beats (PART2-ANALYSIS.md). Series continuity: reel 1 (OpenShorts) ends with
"Follow karo, agla tool kal" — this reel IS that next tool, so it opens by calling back to reel 1.
Voice: Roman Urdu/Hindi narration, English tech terms kept in English — same as the reference reels.

## Facts used (checked 23 Nov 2026)

- AutoClip: open-source AI clip generator — long video ka LINK paste karo, AI khud highlights
  dhoond ke vertical clips + cover + post copy bana deta hai. Desktop app, CLI, MCP, Docker.
  Repo: **zhouxiaoka/autoclip** (MIT). VERIFIED 24 Nov 2026: yehi spelling sahi hai —
  GitHub data 23 Nov sync ke mutabiq 14,319 stars, latest release v1.5.8 (2 Nov 2026);
  hysenlabs, toris, reporadar sab "zhouxiaoka/autoclip" likhte hain. PART9-ANALYSIS.md mein
  ghalat "zhouxiaokai/autoclip" tha — use bhi theek kar diya.
- Stars — FAST-MOVING, exact figure na likhna: reference video (22 Nov) mein on-screen
  "10,369 GITHUB STARS" tha; 22 Nov ke snapshots disagree karte hain (hysenlabs 13,358;
  agentscout 10,192; civitai 11,010 on 19 Nov; nexcode 10,537 on 16 Nov). Is liye reel mein
  sirf **"10K+ stars"** likhna — safe hai, kisi bhi snapshot se ghalat nahi hota.
- Demo (Part 9, reference video ke frames se verified): "JUST PASTE THE LINK" →
  "HIGHLIGHTS FOUND": Insane bridge jump (**96**, cut at 01:12:40), Police chase gone wrong
  (**93**, cut at 02:03:18), First heist reaction (**90**, cut at 02:47:55).
- HONESTY FIX (OpenShorts wali ghalti dobara nahi): reference ne AutoClip ko "FREE" kaha tha,
  lekin poori sachai ye hai — app free hai, **har run par cloud model credits kharch hote hain**
  (DashScope / OpenAI / Gemini / SiliconFlow, pay-per-use). README ka measured example
  (civitaiarchive, 19 Nov snapshot): 1h43m video → 10 clips, 7.5 min, **~¥0.09 text-model cost**
  (takreeban ₹1). Is liye reel mein "₹0" NAHI kehna — kehna hai "app free, AI cost sirf
  takreeban ₹1 per video". Yehi woh farq hai jo viewers ka bharosa banata hai.
- Sohaib ke laptop ke liye note: OpenShorts self-host ko Docker + 8GB+ RAM chahiye (CPU-only:
  8-min video clip karne mein 5–8 min) — us ka ThinkPad X1 Carbon exactly 8GB hai, borderline.
  AutoClip desktop app hai — download karo, link paste karo, koi Docker/setup nahi. Is liye
  ye woh tool hai jo wo khud apne laptop par demo kar sakta hai.
- CTA mechanic (Parts 2 + 9, dono mein same): comment mein keyword likho → DM mein link.
  Reel 1 ka keyword CLIP tha (teeno tools); is reel ka keyword **AUTOCLIP** hai (sirf is tool ka link).

## The script — 9 beats, ~45s

### Beat 1 — HOOK (0–3s)
- **Narration:** "Kal OpenShorts bataya tha — Docker, key, setup. Aaj wala tool? Bas link paste karo."
- **On-screen:** "KAL: DOCKER + KEY ⚙️" → strike-through → "AAJ: SIRF LINK 🔗"; bade yellow text mein "SETUP = ZERO?"
- **Visual:** dark HUD background, reel 1 ka OpenShorts card chhota hota hai, AutoClip card aage aata hai.

### Beat 2 — FREE REVEAL (3–8s)
- **Narration:** "Naam hai AutoClip — app free hai, GitHub par hai, aur AI cost sirf takreeban ₹1 per video."
- **On-screen:** "APP = FREE ✓" · "AI COST ≈ ₹1 / VIDEO"; green "FREE APP ✓" badge.
- **Visual:** HUD rings spin up, "AUTOCLIP" logo reveal, "10K+ ⭐" badge pop-in.

### Beat 3 — PRODUCT (8–13s)
- **Narration:** "Open source hai — link paste karo, platform chuno, AI khud highlights dhoondta hai, cover aur caption bhi khud likhta hai."
- **On-screen badges (pop-in):** "🔓 open source" · "⭐ 10K+ stars" · "🎯 highlights + scores" · "🖼️ cover + caption".
- **Visual:** badges pop around the logo; GitHub page mockup flash (zhouxiaoka/autoclip).

### Beat 4 — OBJECTION JOKE (13–16s)
- **Narration:** "Ab tum bologe — bhai, Docker to mujh se chalta nahi."
- **On-screen:** "DOCKER NAHI CHALTA 😅" + joke panel "SETUP SKILL 60% → 0%".
- **Visual:** progress bar drains to 0%, then flips to "DESKTOP APP: ON ✓".

### Beat 5 — HOW-TO, 2 steps (16–23s)
- **Narration:** "Step 1 — video ka link paste karo. Step 2 — platform chuno: Reels, Shorts, TikTok. Bas."
- **On-screen:** "STEP 1: LINK PASTE KARO" → "STEP 2: PLATFORM CHUNO"; desktop-app mockup: link field mein URL type hota hai.
- **Visual:** typing animation, "DOWNLOADING…" progress bar, timer "0:02".
- **Honesty note:** Step 2 ke baad on-screen chhota note: "AI ANALYSIS: CLOUD CREDITS (~₹1/VIDEO)" — chhupana nahi.

### Beat 6 — DEMO (23–32s)
- **Narration:** "Dekho — GTA 6 ki stream ka link daala, AI ne highlights diye: bridge jump 96, police chase 93, heist reaction 90. Clips, cover, caption — tayyar."
- **On-screen:** link paste → scanning → scores "96 / 93 / 90" counting up; highlight cards "INSANE BRIDGE JUMP 01:12:40", "POLICE CHASE 02:03:18", "FIRST HEIST 02:47:55"; vertical 9:16 clip mockups with captions.
- **Visual:** long-video bar shrinks into three vertical clips; scores pop as each highlight is named.

### Beat 7 — COST (32–38s)
- **Narration:** "Kitna kharcha? App free. AI wali cost takreeban ₹1 per video — ek ghante 43 minute ki video ke 10 clips."
- **On-screen:** "APP ₹0" + "AI ≈ ₹1 / VIDEO"; badges "subscription ✗" · "Docker ✗".
- **Visual:** desktop-app graphic; "≈₹1" giant green.

### Beat 8 — CONTRAST (38–41s)
- **Narration:** "Ek taraf Docker aur setup, doosri taraf sirf link — jo asaan lage, wahi use karo."
- **On-screen:** balance scale — "DOCKER + SETUP" vs "SIRF LINK 🔗" (link side wins).
- **Visual:** tilting scale, same as Part 2 reference beat 9.

### Beat 9 — CTA (41–45s)
- **Narration:** "Comment karo AUTOCLIP — AutoClip ka link DM mein bhej dunga. Follow karo, teesra tool kal — Opus Clip, jo phone par chalta hai."
- **On-screen:** "COMMENT 👇 AUTOCLIP" + comment box typing "AUTOCLIP" → DM notification "link sent ✓" → "Follow → Following ✓".
- **Visual:** comment box + DM mockup, same mechanic as Parts 2 and 9.

## Narration word count check
~140 words total — 45s ke liye natural pace (Part 2 reference: ~140 words / 45s).

## Still open (user se, jaldi nahi)
1. Sab se bara channel kaunsa hai — reel wahin post hogi (7–8 channels: gaming / education / AI / AMV / trading / funny). Reel 1 ki approval ke saath ye bhi chahiye.
2. Repo spelling VERIFIED 24 Nov 2026 — zhouxiaoka/autoclip sahi hai (23 Nov GitHub sync: 14,319 stars); "10K+ stars" abhi bhi safe hai.
3. Narration: user ki apni awaaz best hai (Part 2 analysis) — voice note se record karein, ya TTS try karein (quality pehle verify karni hogi).

## Production notes (jab approval mile)
- Hero art: original/AI-generated (Marvel IP nahi).
- "10K+ stars" hi likhna — exact star count roz badal raha hai (10,192–13,358 ke beech snapshots hain).
- "₹0" AutoClip ke liye NAHI kehna — app free + AI cost ~₹1/video kehna hai (OpenShorts wali honesty fix).
- Captions: kinetic, bottom-centre, white text on dark pill (Part 2 style); motion graphic har 2–3 sec.
- Mockups as graphics (desktop app, scores, comment box, DM) — real screen recording nahi.
- Editing user footage se nahi — ye AI-graphics reel hai; 10s generation limit yahan apply nahi hoti kyunke clips ffmpeg motion graphics se banenge (Part 1 note: editing ki koi length limit nahi).
- Series note: reel 3 Opus Clip hogi (phone par chalta hai, free plan) — us ka script bhi isi formula par ban sakta hai jab reel 2 approve ho.
