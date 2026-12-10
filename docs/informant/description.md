Local workspace for researching YouTube videos, articles, and Reddit posts. Import directly as individual home items, organize them into projects when ready, and keep notes and bookmarks on each item. Run chat or analysis against the material you collected. No YouTube account login — API keys go in Settings.

## Features
- Standalone URL imports appear beside projects on the home screen and open videos full-screen on Info
- Add to project beneath the player moves the video and saved work into an existing project
- Optional projects: create, search, sort, rename, export, and delete projects
- Import YouTube, audio, article, and Reddit URLs (single links or mixed batches), or upload local audio files with timestamped transcription and an in-app audio player
- Multi-select Library items to group into a new project, add to an existing project, or delete in bulk
- Improved Android article extraction, including Daily Mail, with direct on-device retrieval and no automatic third-party scraper fallback
- Direct Send to reader from Android, Windows and Linux via the long-press / right-click tab context menu (Send now, Queue for reader, or open Reader queue) without cluttering the tab bar; remember the reader address and verify each transfer without requiring CrossPoint Inbox or a pairing file
- Local Reader queue for exact snapshots saved offline and sent later while INFORMANT is in the foreground; optional desktop Inbox publishing remains a separate choice
- Android share-target: share a link into INFORMANT to import and open it directly
- Settings → General → URL import behavior restores the original new/existing project chooser
- Per-item tabs for notes, bookmarks, transcripts, comments, chat, and custom AI actions
- Quote bookmarks in articles/Reddit; a permanent video bookmark action uses the nearest complete transcript sentence as its editable title and keeps the exact timestamp editable
- Fetch and search YouTube captions; click a line to seek the player
- Clickable timestamp citations in chat and AI outputs (jump back into the video)
- Pull YouTube or Reddit comment threads, search/filter, and favorite comments
- Project-wide chat and AI actions across selected items, with a Texts tab for context
- One floating YouTube player (inline, expanded, or PiP) with saved playback position
- From expanded view, PiP fullscreenes the tabs so you can keep reading while the mini-player plays
- Compact text-to-speech mode on any tab including AI action results (Story Engine, ElevenLabs, offline Piper TTS, or System TTS) with stable section fencing, 3-section look-ahead buffering, prev/next, and long-press clip options
- Transcript TTS switches to a clean sentence view that omits spoken timestamps and splits by sentence, colon, and semicolon instead of raw caption lines
- Segmented TTS generation with caching — first section plays quickly; unchanged text replays from cache; status colors stay applied while TTS mode is open
- **Listen / Podcast Studio & Recurring Shows** — turn any item or multi-source project into a multi-host podcast episode using built-in presets or custom directions, schedule recurring shows filtered by topic/keywords and rolling windows (with uncovered-only deduplication and continuous Briefing Queue playback), and record one-tap Voice Memos directly from the `+` Capture Sheet
- **Unified Deep Search & Semantic Retrieval** — search across all stored transcripts, notes, bookmarks, AI analyses, chats, and comments (`Ctrl+Shift+F`) with exact timestamp/quote deep links and zero-cost local conceptual matching, plus a collapsible Related in Archive rail
- **Claims & Grounded Verification** — extract atomic claims with clickable timestamps/quotes on any item or compare Consensus vs. Contradictions across project sources with one-click web-grounded verification
- **Real-time Streaming & Keyframes** — stream Gemini/OpenAI chat and AI action tokens live with Stop controls and Context Token Budget telemetry, stream ElevenLabs TTS audio progressively, and capture compact video bookmark keyframe stills (max 640px JPEG)
- **Local Docs, RSS/YouTube Wire, Browser Extension & Markdown Vault Export** — import offline PDFs, EPUBs, Markdown/TXT, Quick Clips, and local video files; follow RSS feeds or YouTube channels (even by pasting a video link) with optional auto-import; capture rendered pages from Chrome/Edge/Firefox; and export Obsidian/Logseq Markdown Vault `.zip` archives
- **Google Account Cloud Sync** — sign in once with Google to restore and live-sync your Library, Projects, Notes, Bookmarks, Transcripts, AI Analyses, Claims, Chats, Comments, Podcast Shows, custom AI Actions, Model assignments, App Settings, and the Wire (sources plus imported/dismissed states) across all your devices
- **Live collaborative session sharing** — share any item or project as a link so collaborators signed in with Google can open and edit tabs, transcripts, chats, notes, and podcasts together in real time
- Export/import portable RykerSoft project JSON with selectable resources and tabs, normalized for cross-app use while preserving INFORMANT restoration data
- Save a single video/article as its own INFORMANT JSON (pick which tabs to include) and import it into any other project
- On Android, Save opens the system Downloads / Save As dialog; Share remains available for Drive or messaging
- External search from highlighted text (Perplexity, Google, ChatGPT, and more)
- Provider-aware AI model management: retrieve the current Gemini or OpenAI catalog, add models by ID, and assign models to chat, app functions, and every built-in/custom action

## Content & tools
Open a card for tabs that match the content type:
- **YouTube** — Info, Comments, Transcript, Notes, Bookmarks, Chat / AI actions
- **Articles** — Reader, Notes, Bookmarks, Chat / AI actions
- **Reddit** — Post reader, Comments, Notes, Bookmarks, Chat / AI actions

Built-in AI actions include summary, analysis, key takeaways, and lists. You can add your own. Outputs can include mind maps when relevant.

## PRO Features
Items marked * require administrator-granted RykerSoft Pro access for this package, followed by Google sign-in to the same RykerSoft account inside this app.

* **AI chat** — Ask questions about the current video, article, or selected project items
* **AI actions** — Run summary, analysis, key takeaways, custom prompts, and related tools
* **Family-and-friends Pro access** — After an administrator grants INFORMANT to a specific RykerSoft UID, the app loads its package-scoped Story Engine, Gemini, OpenAI, YouTube, transcript, Webshare, and ElevenLabs credentials for that signed-in session, and defaults text-to-speech to Story Engine

## Platforms
- **Android 1.5.5 (versionCode 42)** — Capacitor build; IndexedDB on device with optional Google Cloud Sync; native share & deep-link import; background Foreground Service media playback; Story Engine / ElevenLabs / Piper / Android TextToSpeech
- **Linux 1.5.5 (x64)** — AppImage or `tar.gz` bundle with persistent local storage, optional Google Cloud Sync, and the app runtime included
- **Windows 1.5.4 (x64)** — NSIS Setup installer (`INFORMANT-Setup-1.5.4.exe`) with built-in auto-updates, standard `%APPDATA%\INFORMANT` storage, automatic migration of legacy portable `Downloads` libraries, and the app runtime included; projects as JSON and artifacts in SQLite (`informant.db`)

Android and Linux downloads are available from the INFORMANT listing in RykerSoft and the public `informant-v1.5.5` release (Windows installer on `informant-v1.5.4`). Packaged desktop users do not need a separate Node.js installation.

## Requirements
Notes, bookmarks, portable project exchange, and System/Piper TTS need no provider account. Public users bring their own provider keys. Family and friends receive Pro only after an administrator grants `com.rykersoft.informant` to their authenticated RykerSoft UID; INFORMANT then loads only that package's keys into memory for the signed-in session. No reusable unlock code or global family role is used. Legacy password users can link Google without changing their Firebase UID or entitlement data.
