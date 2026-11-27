# SwasthyaVaani · స్వస్థ్యవాణి

A complete **voice-first healthcare platform** for elderly India — doctor discovery, appointment booking with time slots, clinic map, medicine orders, health records, medication reminders, emergency SOS and a voice assistant, all in one self-contained `index.html`.

Built for **Wispr x Scaler Hackathon — Round 2 (Build for Bharat)**. No backend, no API keys, no build step.

## Run it

```powershell
# Option A: open index.html in Chrome (best Web Speech API support)
# For mic access, serve over localhost:
python -m http.server 8000     # http://localhost:8000

# Option B: Docker Compose
docker compose up --build      # http://localhost:8080

# Option C: GitHub Pages
# Repo → Settings → Pages → Deploy from a branch → main / root
# https://pardhu89068.github.io/swasthyavaani/
```

## The 10 sections

| Section | What it does |
| --- | --- |
| 🏠 **Dashboard** | KPIs, recent activity, rotating health tip, quick actions |
| 🎙️ **Voice Assistant** | Large pulsing mic, live transcript, chat, 7 demo chips, typed fallback |
| 👨‍⚕️ **Doctors** | 8 doctors across 7 specialties, search, sort by rating/distance/fee, specialty filters, details + booking modal |
| 🗺️ **Clinic Map** | Self-contained SVG map with color-coded specialty markers, zoom, clinic list |
| 📅 **Appointments** | Real booking with date + time-slot picker, token generation, cancel, persisted locally |
| 💊 **Medicines** | 6 medicines, quantity cart, totals, order history |
| 📁 **Health Records** | Add prescriptions/lab reports/scans with file name, date and notes |
| ⏰ **Reminders** | Daily medicine reminders with time and active/pause toggle |
| 🚨 **Emergency** | SOS from anywhere, device geolocation, nearest hospital + ETA, `tel:108` call link, emergency contacts, SOS log |
| ⚙️ **Settings** | Health profile, speech rate, dark theme, font size, high contrast, data reset |

## Voice flows

- **Normal booking:** "I have stomach pain, book a doctor" → app asks location → "Hyderabad" → "Dr. Rao" → booking modal with slots → confirmation read aloud with doctor, clinic, time and token.
- **Specialist booking:** "I need a heart specialist" → filters to the cardiologist → same booking flow.
- **Emergency:** say "emergency", "chest pain" or "ambulance" (or tap 🚨 SOS) → app switches to Emergency, requests device location, logs the SOS and shows the **Call 108** link.
- **Other intents:** "order medicines" opens the medicine page; "show my appointments" opens the appointments page.
- **No mic?** The 7 demo chips and the text input run the same logic.

## Preferences & persistence

Language (Telugu / Hindi / English), theme, font size, contrast, speech rate, appointments, orders, records, reminders, notifications and profile are all stored in `localStorage` — they survive a refresh.

## Tech

- Plain HTML + CSS + vanilla JS in a single file; zero dependencies.
- `SpeechRecognition` → voice to text; `SpeechSynthesis` → spoken replies in `te-IN`, `hi-IN`, `en-IN`.
- `navigator.geolocation` for location; `tel:` links for emergency calls.
- Demo data only: doctor list, clinics, hospital, ETA and prices are representative. The emergency panel is a demo, not a real ambulance dispatch service.

## Repo files

- `index.html` — the entire platform
- `Dockerfile`, `docker-compose.yml` — static nginx hosting on port 8080
- `docs/SUBMISSION_ANSWERS.md` — ready-to-paste Round 2 form answers
- `docs/WALKTHROUGH_SCRIPT.md` — 3-minute recording script
- `docs/idea-deck.html` — 8-slide deck, print to PDF
