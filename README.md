# Live Voice Interpreter

A static, mobile-friendly web app that interprets a spoken conversation between two people, both ways, in real time. It detects each speaker's language automatically (Persian, English, and any other language Gemini understands), cleans up the spoken transcript, translates it, and reads the translation aloud.

There's no build step: it's plain HTML, CSS and vanilla JavaScript.

## How it works

1. Tap **Person A** or **Person B** and speak. Tap again to stop, or let it stop on its own when you go quiet.
2. The microphone audio (`MediaRecorder`, converted to 16 kHz mono WAV) goes inline to the Gemini `generateContent` endpoint with `responseMimeType: "application/json"`. That one call:
   - detects the spoken language,
   - transcribes it and removes disfluencies ("um", false starts),
   - translates it into the other person's language.
3. The translation is read aloud with `speechSynthesis` and added to a bilingual transcript, with language badges.

**How the target language is chosen:** each person's language comes from a manual override in Settings or, if there isn't one, from the language they used on their last turn. Before the other person has spoken, the app uses a fallback pair (Persian ⇄ English by default).

**Fallback input:** if `MediaRecorder` isn't available, or you choose it in Settings, the app uses the browser's Web Speech API (`SpeechRecognition`) and sends the recognised text to Gemini instead.

**Auto-alternate mode:** after one person's translation has been spoken, the app automatically starts listening to the other person, which allows hands-free conversation.

## Setup (BYOK)

1. Get a free API key at <https://aistudio.google.com/apikey>.
2. Open the app, tap ⚙️ **Settings**, paste the key and save.

The key is stored only in your browser's `localStorage` and is sent only to `generativelanguage.googleapis.com`. It is never committed to this repo.

The default model is `gemini-3.1-flash-lite`. If Google renames it (for example to a `-preview` suffix), change the model ID in Settings.

## Run locally

The microphone needs a secure context, and `localhost` counts as one:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Every push to `main` deploys to GitHub Pages through `.github/workflows/deploy.yml`.
One-time setup: **Settings → Pages → Source: GitHub Actions**.
