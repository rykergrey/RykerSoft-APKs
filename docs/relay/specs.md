# Relay requirements

- Android 10 (API 29) or later (`arm64-v8a` or `x86_64`)
- Package `com.rykersoft.relay`
- Built-in offline English transcription (Vosk US English) works without an account or internet connection
- Optional Google account with RykerSoft Pro access (`com.rykersoft.relay`) for cloud transcription via ScribeHouse and/or Groq Whisper (configured in the RykerSoft app)
- Internet connection required for RykerSoft Pro cloud transcription, web search routes, and checking in-app updates
- Permissions:
  - **Display over other apps** (`SYSTEM_ALERT_WINDOW`) to show the floating button over other apps
  - **Microphone** (`RECORD_AUDIO`) to capture speech when you tap to record
  - **Notifications** (`POST_NOTIFICATIONS` on Android 13+) for foreground service controls (Apps, Hide, Discard)
  - **Install unknown apps** (`REQUEST_INSTALL_PACKAGES`) only if you choose to install verified in-app updates from Settings → App updates
- Optional companion apps & hardware: Index Assistant (update to 1.84.0+ for Active thread live-following), Hyperscribe Mobile, Better Tracking, SuperThinking, T3 Code, Pebble watches (Time 2, 2 Duo, Time Round 2, Time, 2, Time Round), and Pebble Index 01 Ring (phone-local loopback on `127.0.0.1:18766`)
