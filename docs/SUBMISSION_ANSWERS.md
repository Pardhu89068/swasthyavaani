# Round 2 form — ready to paste

## ⚠️ Read this first

Your Round 1 idea was named **SwasthyaVaani**, but the impact text you pasted says **Zyncare**.

- If you choose **"An extension of my Round 1 idea"** → use the answers below with **SwasthyaVaani** (recommended, keeps continuity with your Round 1 points).
- If you really want to build **Zyncare** as a separate product → choose **"A new idea"** and replace the name everywhere.

---

## 1. This build is

**An extension of my Round 1 idea** — SwasthyaVaani.

## 2. Pain point being solved

Elderly citizens aged 60+ in India, especially in Tier-2 and Tier-3 towns, struggle to book a doctor appointment on a smartphone. Small text, tiny buttons, multiple menus and English-only flows make a simple task exhausting. Many have weak eyesight, low digital literacy or tremors, so typing is difficult. Every time they feel unwell or need a routine check-up — often weekly or monthly — they must call a child or a neighbour for help. This loses them time, privacy and confidence, and creates anxiety for families living in other cities. SwasthyaVaani removes the interface entirely: one tap, then they speak naturally in Telugu, Hindi or English.

## 3. Impact in real-world India

At scale, SwasthyaVaani moves seniors from "struggling to type" to "just speaking in my own language." A person who cannot read a small menu can still book a nearby clinic independently, hear the confirmation aloud and walk out with a token number. That restores dignity and independence, reduces dependence on family members, and gives children peace of mind. Clinics get cleaner, earlier bookings; fewer no-shows; and seniors arrive at the right time. We would measure success by the share of voice requests that end in a confirmed appointment without human help, the average booking time (target: under 30 seconds, down from several minutes of tapping or phone calls), repeat usage for the next health issue, and short voice-based satisfaction feedback from seniors and caregivers.

## 4. 3-minute screen recording

Record the app on screen showing the core flow end-to-end by voice, then upload to YouTube (public or unlisted) and paste the link here.

Suggested link placeholder: `https://www.youtube.com/watch?v=REPLACE_WITH_YOUR_VIDEO_ID`

Recording steps (Windows):

1. Install OBS Studio (free) or use **Win + G** Game Bar.
2. Open the app in Chrome at `http://localhost:8080` or the GitHub Pages URL.
3. Follow `docs/WALKTHROUGH_SCRIPT.md` — keep it under 3 minutes.
4. Export MP4, upload to YouTube, copy the share link.

## 5. GitHub project link

`https://github.com/<your-username>/swasthyavaani`

Push commands from this folder:

```powershell
git init
git add .
git commit -m "SwasthyaVaani voice-first appointment prototype"
git branch -M main
git remote add origin https://github.com/<your-username>/swasthyavaani.git
git push -u origin main
```

## 6. How you used Wispr Flow to build

I used Wispr Flow to dictate my Round 1 idea, the prototype prompt and the impact statement instead of typing them, which let me iterate on the wording quickly and keep the storytelling natural. During the build I dictated the user-facing Telugu and Hindi phrases and the demo script, then pasted them straight into the app and README. Because the whole product is voice-first, building it mostly by voice also helped me test the same speaking patterns the elderly users would use — shorter sentences, local words like "కడుపు నొప్పి" and "बुखार", and a clear confirmation spoken back at the end.
