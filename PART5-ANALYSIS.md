# Part 5 Analysis — "SOC Security Tutorials" (recommended name)

Source video: `workspace/user/media_library/video/08/08b09545253a3dc7be5f70e79c44145d953b98fbf6f987e3a2ac3a337e8d1812.mp4`
- 102.97s, 720x1280 vertical, h264 + AAC, 30fps, 3.9MB
- User sent 22 Nov 2026, 04:48 PKT, as Part 5 of the clip project
- Creator: TechSupportWithAnish (@TechSupportWithAnish, "Practical SOC Analyst tutorials")
- Topic: detect a brute force attack on Windows with built-in tools — no third-party tool

## Recommended task name

**"SOC Security Tutorials"** — a step-by-step security tutorial series for SOC analyst skills: one defensive skill per reel, taught with numbered steps on simulated screens. The user asked Muse to name it; this is the recommendation, saved as Part 5.

## Transcript (whisper-small, language hi; cleaned against on-screen captions)

- [0.00-4.00] "Kya koi hacker tumhare Windows system ka password guess karne ki koshish kar raha hai?"
- [4.20-8.16] "Aaj main tumhe dikhaunga ki Windows mein brute force attack kaise detect karte hain?"
- [8.36-10.04] "Bina kisi third-party tool ke."
- [10.40-12.84] "Sab se pehle, Windows plus R press karo."
- **[12.84–30.76] — whisper produced no segments here.** The narration continues (on-screen captions fill it in): "type karo eventvwr.msc" → "Windows Logs mein Security par click karo" → "Event ID 4625 dhundo" → "4625 = Failed login" → "Same account, baar-baar failed login attempts."
- [30.76-33.72] "Ab kisi bhi 4625 event ko open karo."
- [33.92-35.72] "Details mein ye fields check karo."
- [36.00-42.12] "Account Name, Logon Type, Failure Reason, Workstation Name, Source Network Address."
- [42.44-46.92] "Source Network Address se pata chal sakta hai, ki login attempt kis IP address se aaya tha."
- [47.12-48.92] "Ab ek important cheez observe karo."
- [49.12-53.52] "Agar same source IP se, short time mein, bahut saare login attempts ho,"
- [53.68-56.24] "to ye possible brute force attack ka indicator hai."
- [56.44-58.84] "Aur agar multiple usernames par attempts ho rahe hain,"
- [59.04-60.84] "to password spraying bhi ho sakta hai."
- [61.04-64.84] "PowerShell Administrator mode mein open karo, aur ye command run karo."
- [64.84-82.84] The narrator reads the command aloud, piece by piece (whisper garbled the exact syntax — the on-screen text is authoritative): `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625;StartTime=(Get-Date).AddHours(-24)} | Select-Object -First 10 TimeCreated, Id, Message | Format-List`
- [82.84-86.84] "Ye last 24 hours ke failed login events show karega."
- [86.84-89.84] "Ek failed login attack nahi hota."
- [89.84-91.84] "Pattern identify karna important hai."
- [91.84-94.84] "Aise hi practical SOC analyst tutorials ke liye,"
- [94.84-96.84] "follow karo TechSupportWithAnish."
- [96.84-101.84] End-card CTA (whisper garbled the repeat): "Let's become Cybersecurity Ready!" (on-screen text).

## Structure

1. **0–4s HOOK** — "Koi tumhara PASSWORD guess kar raha hai?" — Windows login screen, failed-logins counter climbing (042 → 344), password attempts ("trying: P@ss", "welcome", "Admin2026"), red alert flashes.
2. **4–10s TOPIC** — "Windows mein BRUTE FORCE ATTACK kaise DETECT karein?" + "Sirf built-in Windows, bina kisi third-party tool ke!"
3. **10–20s STEP 1** — Event Viewer: Win+R, type eventvwr.msc, Enter; Windows Logs → Security.
4. **20–30s STEP 2** — Event ID 4625: filter 4625; "4625 = Failed login"; same account Administrator ×15 → ×133 → ×214; "SUSPICIOUS!" stamp (verified in the 29s frame).
5. **30–47s STEP 3** — Source IP: open a 4625 event, Details fields (Account Name: Administrator, Logon Type: 3 Network, Failure Reason: Unknown user name or bad password, Workstation Name: KALI, Source Network Address: 203.0.113.45); "Login attempt yahan se aaya" (red circle on the IP).
6. **47–61s STEP 4** — Pattern: same source IP, 2 minutes, ×41 → ×347 attempts on 1 account → "BRUTE FORCE"; multiple usernames (admin, anish, hr.user, guest, backup) → "PASSWORD SPRAYING".
7. **61–87s STEP 5** — PowerShell quick check: Run as Administrator; the Get-WinEvent command typed out line by line; output shows the last 24 hours' failed logins.
8. **87–92s REMEMBER** — "1 failed login ≠ Attack" — "Pattern identify karna important hai!" (bar chart of failed logins/minute with a spike).
9. **92–103s CTA** — Follow @TechSupportWithAnish, "Let's become Cybersecurity Ready! 🔥" (end card holds ~10s).

## Style elements

- **Dark cybersecurity theme:** black background, red accent color, monospace/code styling — the whole reel looks like a security console.
- **Simulated Windows UI:** login screen, Event Viewer, PowerShell — the product is the screen; no talking head.
- **STEP pills:** red "STEP 1"–"STEP 5" pills mark each section — the viewer always knows which step they're on.
- **Stamps:** "SUSPICIOUS!", "BRUTE FORCE", "PASSWORD SPRAYING" — verdict labels that land like a detective's conclusion.
- **Highlight boxes:** yellow/red circles and boxes on the exact field being explained (the 4625 filter, the Source Network Address).
- **Counters:** failed logins 042→344, attempts ×15→×214→×347 — numbers climbing = tension rising.
- **REMEMBER card:** the lesson distilled into one line ("1 failed login ≠ Attack") — the takeaway the viewer shares.
- **Captions:** Hindi (Devanagari) word-by-word at the bottom, key words highlighted in yellow/red.

## Motion graphics

- Counter animations; typing animations (Run dialog, filter box, PowerShell command); event list scrolling; field highlighting; bar chart spike; red alert flashes on the login screen.

## Text edits

- Devanagari captions, word-by-word; English UI labels and big titles ("BRUTE FORCE ATTACK", "SUSPICIOUS!"); the "≠" symbol in the REMEMBER card.

## Transitions

- Step pills mark section changes; screen mockups crossfade between steps; the login screen → Event Viewer → PowerShell sequence follows the real workflow order.

## Effects

- Red alert flashes; stamps; highlight circles; the "1 ≠ Attack" symbol; end-card hold.

## Background music / sound (measured, not heard)

- Single mixed AAC track. **Unlike Parts 2–4/6/7, this one has 5 brief true-quiet gaps (~0.42–0.45s each) at 3.82s, 12.76s, 35.57s, 41.99s, 71.22s** — the track drops below -40dB between phrases. That points to a **voice-forward mix with little or no music bed** (or a bed so quiet it vanishes in pauses).
- RMS steady -16.2 to -19.3 dB per 5s block across the whole 103s; mean volume -17.6 dB, max -0.5 dB.
- **No end fade-out** — the audio stays level to the end (100s: -17.8 dB), unlike the other parts.
- Muse cannot listen, so no genre/track claim is made.

## Voice-to-clip sync

- Tight: the 4625 filter types as it's explained; the IP is circled as it's named; the counter climbs during the pattern explanation; the PowerShell command types line by line as it's read aloud — slow, but it teaches the exact syntax.

## The formula

HOOK (hacker guessing your password) → TOPIC (detect brute force, no third-party tools) → 5 STEPS (each: action + screen demo + proof) → REMEMBER (pattern > single event) → FOLLOW CTA.

## How Muse can reproduce this

- Same pipeline as Parts 2–4 (ffmpeg/HTML mockups, ASS captions, whisper timestamps).
- Windows UI mockups as HTML/CSS (Event Viewer table, PowerShell window) — reusable templates across SOC episodes.
- The command-typing segment needs the exact command text (recorded above from the on-screen text, not the garbled transcript).
- The voice-forward mix is simpler to produce: narration + minimal bed, no heavy ducking.

## Status

- Analyzed + saved 22 Nov 04:59 PKT. Do NOT start producing yet — user will send more clips/parts.
- Parts 1–7 all saved under `~/workspace/rough-clip-edit/`. (Part 5's transcription arrived after Parts 6–7 were already sent; analysis completed in the same session.)
