# SwasthyaVaani · స్వస్థ్యవాణి

A voice-first web prototype that lets elderly citizens in India book a nearby doctor appointment by simply speaking in Telugu, Hindi or English. No typing, no menus, no API keys.

Built for **Wispr x Scaler Hackathon — Round 2 (Build for Bharat)**.

## What is in this repo

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — HTML + CSS + JavaScript in one file |
| `Dockerfile` | Serves the app with nginx |
| `docker-compose.yml` | Own Compose file, maps port `8080 -> 80` |
| `docs/SUBMISSION_ANSWERS.md` | Ready-to-paste answers for the Round 2 form |
| `docs/WALKTHROUGH_SCRIPT.md` | 3-minute screen-recording script |
| `docs/idea-deck.html` | 8-slide deck — open in browser, print to PDF |

## Run locally

### Option A — just open the file

Double-click `index.html` (Chrome recommended). For microphone access, open it via `localhost` or HTTPS, because the Web Speech API needs a secure context:

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

### Option B — Docker Compose

```powershell
docker compose up --build
# open http://localhost:8080
```

### Option C — GitHub Pages (recommended for the live link)

1. Push this repo to GitHub.
2. Repo → **Settings → Pages → Source: Deploy from a branch → main / root**.
3. The live link will be `https://<username>.github.io/<repo-name>/` and stays up until 2 Dec.

## What the prototype does

- **Language toggle** — Telugu, Hindi, English, with speech synthesis in the same language.
- **Location step** — asks for the area naturally, or uses `navigator.geolocation`.
- **Doctor directory** — 8 doctors across general medicine, cardiology, ENT, dentistry, dermatology, orthopaedics and paediatrics, with ratings, distance, fee and availability.
- **Clinic map** — self-contained SVG demo map with markers per specialty; tap a marker or doctor card.
- **Normal booking** — "I have stomach pain, book a doctor" → location → doctor name or specialty → spoken confirmation with token.
- **Emergency** — says `emergency` / `chest pain` / `అత్యవసరం`, picks up location, shows nearest hospital, ETA and a **Call 108** link.
- **No mic?** Five demo chips and a text input run the exact same logic.

## Try the demo (no microphone needed)

Chips under the mic run the same flow as voice input:

1. `Stomach pain + doctor` → app asks location.
2. `Hyderabad` → saves location and reveals doctors + map.
3. `Dr. Rao` → books that specific doctor.
4. `Heart specialist` → books the cardiologist.
5. `🚨 Emergency` → opens the ambulance panel with location and 108 link.

## Core flow

1. Tap the large pulsing mic and speak in your language.
2. App detects symptom / booking intent and asks for your area.
3. Nearby clinics and doctors appear on the map and in the directory.
4. Say a doctor's name or specialty (or tap a card/marker).
5. Spoken confirmation includes doctor, clinic, distance, time and token.
6. Emergency keywords open the ambulance panel with location, hospital, ETA and 108 link.

## Tech

- Plain HTML, CSS and vanilla JavaScript — zero dependencies, zero build step.
- `SpeechRecognition` (Web Speech API) for voice → text.
- `SpeechSynthesis` for text → voice in `te-IN`, `hi-IN`, `en-IN`.
- Mock appointment engine; no backend, no API keys, works offline except for web fonts.

## Notes for the demo

- Use **Chrome** on desktop; it has the best Web Speech API support.
- Allow microphone permission when prompted.
- If the mic is blocked, use the demo chips — the full logic still runs.
- Keep the recording to **3 minutes**: problem (20s), live voice flow (90s), follow-up flow (50s), impact (20s).
