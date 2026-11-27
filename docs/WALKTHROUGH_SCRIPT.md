# 3-minute walkthrough script

Keep the recording at 1080p, Chrome, full-screen app. Speak clearly. Total: ~2:55.

## 0:00 – 0:20 · The problem

"Namaste. This is SwasthyaVaani. Elderly citizens in India often cannot type on a small phone or navigate app menus. Booking a doctor becomes something they must ask a child for. So we removed the screen from the task — you just speak."

Show: homepage with the large pulsing mic and language toggle.

## 0:20 – 0:45 · Language choice

Click **తెలుగు / हिन्दी / English** once each so the judges see all three languages work, then return to English (or Telugu).

"One tap to choose Telugu, Hindi or English."

## 0:45 – 1:35 · Core flow by voice (main demo)

Tap the mic. Say clearly:

> "I have a stomach ache, book a nearby doctor."

Let the live transcript build. Point at the 2-second thinking state.

"See the transcript appear as I speak. The app detects the symptom and the booking intent, without any backend or API key."

Then point at the confirmation card:

"Dr. Sharma, 2 kilometres away, booked today at 5 PM, token number shown — and the same message is read aloud."

Let the speech audio play.

## 1:35 – 2:25 · Follow-up flow

Tap reset, then tap the **Fever (follow-up)** chip (or say "I have fever" by voice).

"Now I only say a symptom — no booking command."

Let the app ask: *"It sounds like you have fever. Would you like a doctor appointment? Say yes."*

Tap the mic and say **"Yes"**. Show the booked card again.

"The app asks one short voice question, hears the answer, and completes the booking."

## 2:25 – 2:55 · Impact and tech

"At scale this turns a frustrating menu into a 30-second conversation. It gives seniors independence and gives their children peace of mind. The whole prototype is a single HTML file — Web Speech API for listening and speaking, no backend, no keys, and it runs in Docker and on GitHub Pages."

End on the app screen with the confirmation card visible.

## Recording tips

- Use headphones with a mic, or your system mic; check audio before recording.
- If mic permission is denied during recording, use the demo chips — the flow is identical.
- Do not exceed 3:00; trim dead time before uploading.
- Add a short title and description on YouTube with the repo link.
