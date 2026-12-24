# Relay

Relay is a one-handed floating voice button and action switcher for Android that stays ready over any app. Tap once to start recording, pull inward from the screen edge to pick an app or shortcut with one thumb — even mid-recording — and tap again to transcribe and send without leaving what you are doing. Instant shortcuts run on a single tap.

Built-in on-device Vosk transcription works offline and free with no account. For faster cloud accuracy, sign in with your Google account to unlock RykerSoft Pro speech APIs (ScribeHouse and optional Groq Whisper fallback), configured centrally in the RykerSoft app.

## Features

- Floating edge handle or courier button over any app (Index slim, Pip, and 16 more faces) with quick edge actions and drag-to-cancel while recording
- Quick lists cascading menu: pull inward for pinned apps, farther for shortcuts and folders, or hold and lift for tap controls
- Pebble watchapp (with one-tap install) and Pebble Index 01 Ring local webhook receiver for hands-free voice capture
- A report on every watch take (quality, mic level, anything lost), watch takes that survive connection trouble, and ring receipts shown on the watch
- Pebble Quick Launch buttons that each arm their own destination or start recording, plus an optional Leave when done switch
- Unified Microphone switcher for phone mic, Bluetooth/wired headsets, and Pebble watch mic
- Free offline English transcription built in with on-device Vosk (no account or internet required)
- Switch destinations mid-recording without interrupting your speech; silent pauses stay live
- Guided 3-step Playground with interactive visual demos, safe real-menu practice, and one-tap button setup
- Safe Action Tester in Actions to test any route with voice or typing without altering your menu or drafts
- Saved transcript recovery in Dial’s Book icon so missed sends never auto-retry or lose your words
- Multi-page Dial app organizer, drag-and-drop pin reordering, custom Search URLs and Android share/launch plug-ins
- Workshop customization with 18 button faces, optional instruments and haptics, adjustable reach, and local Presets
- Signed companion connections for Index Assistant (with Active thread live-following and automatic new-thread follow), Hyperscribe Mobile, Better Tracking, SuperThinking, and T3 Code
- Built-in verified in-app updates under Settings → App updates with a startup check switch

## PRO Features

Items marked * require app-specific RykerSoft Pro access for your signed-in Google account (`com.rykersoft.relay`). Free features above — including on-device transcription and every gesture — work without an account or Pro.

* **ScribeHouse cloud transcription** — Direct HTTPS transcription powered by ScribeHouse (Parakeet) after you stop speaking, using the URL and optional API key configured in the RykerSoft app
* **Groq Whisper fallback** — Optional automatic cloud fallback to Groq Whisper (`whisper-large-v3-turbo`) when configured in RykerSoft Hub, falling back seamlessly to on-device Vosk if offline or over 24 MiB
* **Memory-only Pro credentials** — Access is managed for your RykerSoft account via Google Sign-In; provider keys stay strictly in memory with disk caching disabled and clear immediately on sign-out or revocation
