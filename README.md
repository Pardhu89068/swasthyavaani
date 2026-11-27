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

## Try the demo (no microphone needed)

Three chips under **Demo phrases** run the exact same flow as voice input:

1. `Stomach pain + book` → instant booking card + spoken confirmation.
2. `Fever (follow-up)` → app asks a voice follow-up question.
3. `Yes` → confirms the follow-up and books the appointment.

There is also a **Type instead and test** field for keyboards.

## Core flow

1. Tap the large pulsing mic.
2. Speak: *"I have a stomach ache, book a nearby doctor."*
3. Live transcript appears; app shows a 2-second "understanding" state.
4. Mock intent detection extracts the symptom and booking intent.
5. A confirmation card shows doctor, clinic, distance, time and token.
6. `SpeechSynthesis` reads the confirmation aloud in the selected language.
7. If only a symptom is spoken, the app asks a follow-up voice question before booking.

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
