# Relay updates

## 2.7.0 · 2026-12-23
Pebble Index 01 Ring receiver, Index Assistant Active thread & automatic thread-following across phone, watch, and ring, plus one-tap Pebble watchapp install.

- **Pebble Index 01 Ring receiver**: Enable a phone-local webhook listener (`127.0.0.1:18766`) under **Plug-ins → Pebble Index 01 Ring** for Hold & talk and Double click & hold gestures, with Relay transcription (ScribeHouse / Groq / Vosk) or Pebble transcript options and locked-screen delivery for companion apps.
- **Index Assistant Active thread & auto-follow**: Added **Index Assistant · Active thread** to always route to whichever thread is currently active in Index Assistant—whether set from Relay, the Index Assistant Android app, or the Index Assistant Pebble app. Starting a **New thread** from Relay, a dedicated Pebble watch route, or the Index 01 ring automatically switches follow-up messages to that thread.
- **One-tap Pebble watchapp install**: Install or update the bundled Relay watchapp directly from **Plug-ins → Pebble Watch** across Pebble Time 2, Pebble 2 Duo, Pebble Time Round 2, Pebble Time, Pebble 2, and Pebble Time Round.
- **Dial & Plug-ins polish**: Selecting Contacts or Threads from Dial folders now reliably arms them, and Plug-ins hides companion catalogs for apps that aren’t installed.

## 2.6.0 · 2026-12-23
Floating button edge actions, Pebble Time 2 watchapp and companion bridge, unified Microphone switcher, and T3 Code routing.

- **Floating button quick actions**: Dragging inward on the floating button now opens dedicated action buttons above the button (**Mic** and **Relay** when idle; **Send** and **Relay** while recording) and a red **Cancel** option directly below the button during a recording so you can discard a take in one drag.
- **Pebble Time 2 companion & watchapp**: Control Relay from your Pebble Time 2 with Watch mic, Phone mic, Bluetooth headset, or Pebble voice modes, live destination switching, and automatic fallback to Phone mic with an on-watch notice whenever no Bluetooth headset is connected.
- **Microphone switcher**: Switch between your phone microphone, connected Bluetooth or wired/USB headsets, and Pebble watch mic from Dial, Settings, or directly from the floating button menu.
- **T3 Code integration**: Route voice captures directly into connected T3 Code projects and threads from Relay and your Pebble watch.

## 2.5.0 · 2026-12-21
First public RykerSoft release of Relay with RykerSoft Pro Google Sign-In for cloud transcription, redesigned 3-step visual onboarding, Quick lists, and verified in-app updates.

- **RykerSoft Pro & Google Sign-In**: Sign in with your Google account under **Settings → RykerSoft Pro** (or during onboarding) to unlock cloud transcription (**ScribeHouse** and optional **Groq Whisper** fallback) using credentials configured by the administrator in the RykerSoft app. Keys stay strictly in memory and clear on sign-out.
- **Free offline transcription**: Built-in on-device Vosk English transcription, floating controls, Quick lists, Dial pages, Workshop customization, Presets, and companion handoffs remain free with no account required.
- **Redesigned 3-step Playground**: Interactive animated canvas showing **Record**, **Switch**, and **Move & Hold**, hands-on practice with your real pinned apps and cascading shortcuts, and one-tap button setup.
- **Quick lists & multi-page Dial**: Drag-and-drop app reordering, numbered Dial pages, cascading shortcuts and folders, and a safe Action Tester in **Actions**.
- **In-app updates**: Open **Settings → App updates** to check for updates, toggle automatic startup checks, and install verified signed releases in place.
