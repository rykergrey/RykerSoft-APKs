# Relay user guide

## Contents

- [Getting started](#getting-started)
- [Floating button and gestures](#floating-button-and-gestures)
- [Quick lists and Dial](#quick-lists-and-dial)
- [Pebble watch and Index 01 ring](#pebble-watch-and-index-01-ring)
- [Actions and safe testing](#actions-and-safe-testing)
- [Workshop: Faces, Sound, Touch, and Presets](#workshop-faces-sound-touch-and-presets)
- [Transcription and privacy](#transcription-and-privacy)
- [Saved transcripts and recovery](#saved-transcripts-and-recovery)
- [Updating Relay](#updating-relay)
- [PRO Features](#pro-features)

## Getting started

- On a fresh install, Relay opens the skippable 3-step **Playground** (reopenable anytime from the hand icon on **Dial** or from **Gestures**):
  1. **See how it works** — Watch interactive previews of **Record**, **Switch**, and **Move & Hold**.
  2. **Try your real menu** — Practice pulling inward on your pinned apps and cascading shortcuts without recording, sending, or changing your active destination.
  3. **Set up your button** — Pick **Slim edge** or **Pip**, **Left** or **Right edge**, choose **On-device** (free offline Vosk) or sign in with Google for **ScribeHouse** (RykerSoft Pro), optionally test your mic level, and turn on the floating button.
- Allow **Display over other apps** when turning on the floating button, and allow **Microphone** access on your first recording.

## Floating button and gestures

- **Tap once to record**: Wait for the red live outline, speak freely (silent pauses stay live), and tap again to transcribe and send to the armed destination.
- **Instant shortcuts**: Destinations marked as instant shortcuts (such as opening an app or launching voice chat) run on the first tap.
- **Pull inward to switch**: Slide inward from the button edge, move up or down to pick an app, and lift to arm its ★ default shortcut. Pull farther inward to open **Shortcuts**, and farther again for folders. Works mid-recording without interrupting your speech. Slide back to the button edge to cancel.
- **Move the button**: Drag vertically along the edge. For free-floating faces like Pip, hold first and then drag anywhere.
- **Hold and lift**: Browse apps by tapping, or reach **Discard** and **Stop & send** during a recording.

## Quick lists and Dial

- **Dial** mirrors your floating menu. Drag handles reorder apps across your menu, tapping an app edits its ★ default shortcut and visible folders, and the dots at the bottom organize apps across multiple pages.
- **Plug-ins** manages signed companion connections (Index Assistant, Hyperscribe Mobile, Better Tracking, SuperThinking), **Pebble Watch** (including one-tap watchapp install), **Pebble Index 01 Ring** (`127.0.0.1:18766` local webhook receiver), **T3 Code**, custom Search URLs (`https://...{text}`), and Android share/launch targets.
- **Index Assistant threads**: Starting a **New thread** from the floating button, a dedicated Pebble watch route, or the Index 01 ring automatically switches follow-up messages to that thread until you explicitly start a new one. Choose **Index Assistant · Active thread** to always route to whichever thread is currently active in Index Assistant across Relay, the Index Assistant Android app, and the Index Assistant Pebble app.

## Pebble watch and Index 01 ring

- **On the watch**: Relay opens on its menu. Up and Down arm a destination, Select records, and Select again stops and sends. Every take ends on a receipt card with the destination and the outcome.
- **The take report**: The line under a watch receipt says what the phone measured. `16K · MIC 74 · COMPLETE` is a clean take. `LOST 1.2s` is audio that never arrived, `8K LOW QUALITY` is the fallback the watch uses when the connection cannot carry full quality, `QUIET MIC` is speech too soft for good recognition, and `CUT SHORT` is a take that ended early. A take that is cut short is kept as a draft and never sent on its own.
- **Connection trouble**: Recording continues. The watch keeps each piece of audio until the phone confirms it and sends it again if needed. A popup that stops the watch microphone, or leaving the watchapp, saves what arrived as a draft.
- **Quick Launch buttons**: Point a Pebble Quick Launch gesture at Relay in the Pebble app or on the watch under **Settings → Quick Launch**. Then open **Plug-ins → Pebble Watch → Quick Launch buttons** and choose what each gesture does: arm its own destination, start recording as Relay opens, or both. A gesture you have not set opens Relay as it was. This works on Pebble Time 2, Pebble Round 2 and Pebble 2 Duo. Older Pebbles open Relay as it was.
- **Leave when done**: Off by default. Turn it on under **Plug-ins → Pebble Watch** to return to your watchface after a take you started on the watch goes through. The receipt stays for its usual reading time first, and any button keeps Relay open.
- **Ring takes on the watch**: With the watchapp open, the header says `RING TAKE IN` once the phone has a ring take, and a receipt follows with the outcome and how long the ring and Relay each took. Ring takes are delivered one at a time, in the order they arrived. **Plug-ins → Pebble Index 01 Ring** lists the last few.
- **With the watchapp closed**: The receipt is a silent phone notification that the Pebble app shows on your wrist. Turn it off under **Pebble Watch → Receipts when the watchapp is closed**.
- **After an update**: Open **Plug-ins → Pebble Watch** and tap **Install watchapp** so the watch runs the watchapp that came with the new version.

## Actions and safe testing

- **Actions** lists every available app, shortcut, and pinned item with instant search.
- Tap the microphone or play button on any row to open the **Action Test** sheet and test with voice or typed text without changing your active route, pins, or recovery drafts.

## Workshop: Faces, Sound, Touch, and Presets

- **Style → Faces** chooses between edge handles (such as Index slim), classic shapes, and animated couriers (Pip, Shutter, Sprout, Satellite, Bubble, Cassette), plus extra independent floating buttons.
- **Style → Sound** configures optional effects, instruments, and foreground music independently while staying quiet during recording.
- **Style → Touch** customizes Quick lists row labels, header icons, haptics, and shortcut reach with a live safe rehearsal pad.
- **Style → Presets** saves and restores complete local setups with one-tap Undo.

## Transcription and privacy

- **On device (Free)**: Built-in Vosk US English runs completely offline on your phone. Audio never leaves the device and no account is required.
- **Cloud transcription (RykerSoft Pro)**: When signed in with an entitled RykerSoft Google account, Relay sends audio over HTTPS to the ScribeHouse endpoint (and optional Groq Whisper fallback) configured in the RykerSoft app after you tap Stop.
- Audio is recorded strictly in memory (never written to temporary files). Discarding before Stop releases the audio without uploading; discarding while transcribing suppresses delivery. Recordings over 24 MiB or taken offline fall back automatically to on-device Vosk.

## Saved transcripts and recovery

- Missed or unconfirmed deliveries never auto-retry. Tap the **Book** icon on **Dial** to review the latest saved transcript (and one previous transcript), copy it, retry the original target, send it elsewhere, or clear saved drafts.

## Updating Relay

- Open **Dial → Settings → App updates** to check the RykerSoft catalog manually or toggle **Check automatically at startup**.
- When a newer version is available, Relay downloads the APK, verifies its SHA-256 digest and signing certificate against the installed app, and hands it to Android’s installer while preserving your pins, settings, and drafts.

## PRO Features

Items marked * require app-specific RykerSoft Pro access (`com.rykersoft.relay`) managed for your RykerSoft account. Sign in with your Google account under **Dial → Settings → RykerSoft Pro** (or in Playground Step 3). All non-API features — including on-device Vosk transcription, floating controls, Quick lists, Workshop, Presets, and local/companion routing — remain free without Pro.

* **ScribeHouse cloud transcription** — Direct HTTPS transcription with ScribeHouse (Parakeet) using the URL and optional API key configured by the RykerSoft administrator in the RykerSoft app
* **Groq Whisper fallback** — Automatic cloud fallback to Groq Whisper (`whisper-large-v3-turbo`) when configured in RykerSoft Hub, with seamless fallback to on-device Vosk when offline or over 24 MiB
* **In-memory credential delivery** — Provider keys are fetched live from Firestore with disk persistence disabled and cleared immediately on sign-out, revocation, or error
