# Release notes

## 1.7.1 · 2026-12-15
- Find similar now uses a YouTube play icon that matches the other video toolbar buttons.
- Choose 3 more or 5 more and the list scrolls to the bottom as soon as new videos appear.

## 1.7.0 · 2026-12-15
- Open Find similar on a video to get suggested YouTube searches based on its details and saved transcript, or type your own query.
- Combine searches in one list, ask for 3 or 5 more videos at a time and preview each result inside INFORMANT.
- Save a result to Home or an existing project, or create a project with the original video and its notes.
- Scroll down to make room for content. Scroll back up to bring the toolbar and tabs back into view.

## 1.6.4 · 2026-12-15
- Open App updates in Settings → General to check for a new version and review the release notes.
- On Android, the app verifies the download before asking you to confirm installation.
- You can turn off automatic startup checks and still check manually.

## v1.6.3 — Android, Windows and Linux · 2026-12-14

- Fix a black screen when opening items with saved or synced chat history. Older conversations reopen with the item.
- See what’s ready to download in Reader queue. Items still uploading and copies saved only on this device appear separately.
- Choose Queue for reader from a tab, then Menu → Sync now on a linked XTEINK X4 Pro. Direct transfer stays available for local Wi-Fi.

## v1.6.2 — Android, Windows and Linux · 2026-12-14

- Queue an article or transcript from your phone or computer and see what’s waiting on both devices.
- Link a compatible XTEINK X4 Pro by scanning its QR code on Android or entering the code on desktop. Press Sync now on the reader to download items and see the last sync time in INFORMANT.
- Paste a link on Home to import it. While reading, paste to add a separate item or start a project with both articles.
- In Wire, find feeds from website URLs, select several videos and import them together into a new or existing project.
- Open items from the list or card view, tap anywhere on a card in selection mode, and delete from the button beside the menu.

## v1.6.1 — Windows and Linux · 2026-12-12

- Windows and Linux now check for updates built for your platform. Android-only releases no longer trigger missing update file errors.
- On Windows, sign in with Google to sync your library, projects, Wire, and settings across devices.
- Share selected tabs as an independent file, a read-only view, or a shared copy with editing permissions. Discover research and polls on YouTube videos.
- Preview your clipboard from the floating + button and see how many tabs each item has on Home.
- Back and Home keep you in the library after you leave a project. Hear each claim, quote, and verdict announced and highlighted in turn.

## v1.6.0 — Android · 2026-12-12

- On Android, tap the floating + to preview and import a clipboard link or text, type a URL, or choose a file
- See each item’s tab count on Home and share an item or project from its three-dot menu
- Send an independent copy, share a read-only view, or work together on a shared copy. Choose which tabs to include and who can edit them
- Discover public research and polls on the same YouTube video. Review a summary, claims report, note, or comment before publishing it
- Hear the claim, quote, and verdict announced separately and follow the highlighted text as it plays
- Back and Home now keep you on the library screen after you leave a project with multiple items

## v1.5.5 — Android and Linux

- Add **Google Account Cloud Sync** across devices: sign in once with your Google account to automatically restore and live-sync your Library, Projects, Notes, Bookmarks, Transcripts, AI Analyses, Claims, Chats, Comments, Podcast Shows, custom AI Actions, Model assignments, and App Settings across all your devices
- Sync **the Wire** end-to-end across devices: subscribed RSS feeds, YouTube channels, playlists, auto-import rules, and imported or dismissed item states stay consistent everywhere
- Unify **RykerSoft Account, Pro & Cloud Sync** in Settings with live sync status, synced Library/Project/Wire counts, and a manual **Sync now** control
- Make **Listen / Podcast** and **TTS** speak video/audio timestamp references naturally (e.g. `"At 2 minutes and 30 seconds, he says…"` or `"from 2 minutes and 30 seconds to 3 minutes and 15 seconds"`) instead of reading bare numeric timestamps verbatim, while keeping clickable timestamps in the on-screen transcript and leaving clock times (`3:30 PM`) untouched
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 42); the Windows installer remains at v1.5.4 until packaged on Windows

## v1.5.4 — Android, Windows and Linux

- Add **Fullscreen Multi-Pane Tiling Workspace** mode on desktop: toggle edge-to-edge workspace view from any expanded item to view and arrange multiple tabs side-by-side with draggable split/swap/dock tiles, adjustable resize gutters, pane zooming, `+ Pane` picker, and layout presets (`Research Desk`, `2-Column`, `3-Column`, `2×2 Grid`)
- Allow **clicking outside** the centered expanded video/article view and pressing **Escape** to close it cleanly
- Redesign **Video Bookmarks** into larger full-width keyframe cards with overlaid timestamps, actions, and multi-line excerpts (replacing single-line truncation)
- Make timestamp references clickable inside **Listen / Podcast** transcripts (single-item, project podcast, and shows script previews) to pause podcast audio and jump straight to that moment in the video
- Refine **Claims** tab layout and iconography: move TTS + Copy MD up to the top-right row, switch the Claims tab to icon-only, use a checkbox icon for Verify, and rename the external verifier button to **Research** with a globe icon
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 41)

## v1.5.3 — Android, Windows and Linux

- Add a dedicated **Search** button next to **Verify** on every claim card in **Claims** and every topic in the **Project Claims Matrix**, opening the **External Search Verifier** pre-filled with the claim and `"please verify these claims"` preset so you can manually check claims across any single or multiple search engines
- Add one-click **TTS playback buttons** directly on every **Grounded Verdict** / **Grounded Web Evidence** box, every **Claim / Matrix Topic** card, and every **AI Chat question & answer** bubble, plus full tab-level TTS controls on both Claims tabs
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 40)

## v1.5.2 — Android, Windows and Linux

- Fix **widescreen desktop Article layout** so articles, Reddit threads, and imported documents render full-width with a centered `42rem` editorial reading column, flush action toolbar, and no empty split-pane void
- Add **dark & light Dossier Wire scrollbars** (`color-scheme` + thin styled scrollbars) across desktop Electron and browsers
- Unify read-only **YouTube OAuth (`youtube.readonly`)** into the single **RykerSoft Pro Access** Google Sign-In across Electron, Web, and Android — browse and follow **Private**, **Unlisted**, and **Public** YouTube playlists directly from **Wire → My Playlists** (or paste any `youtube.com/playlist?list=...` URL), with optional persistent desktop OAuth refresh tokens in Settings → Keys
- Clear stale Chromium **Workbox Service Worker** and HTTP caches automatically whenever the desktop app version upgrades
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 39)

## v1.5.1 — Android, Windows and Linux

- ScribeHouse is now the default speech-to-text engine for voice memos, audio imports, and local videos, with automatic fallback to Groq Whisper and VPS Whisper
- ScribeHouse credentials sync automatically through RykerSoft Pro access, with personal endpoint and key settings in Settings

## v1.5.0 — Android, Windows and Linux

- Add **Unified Full-Text Artifact Search** (`Ctrl+Shift+F` / Deep Search) across transcripts, notes, bookmarks, AI analyses, chats, and comments with exact timestamp/quote deep-links, plus zero-cost local **Semantic Retrieval** and a collapsible **Related in Archive** rail
- Add a first-class **Claims** tab for single items (extract atomic facts/stats/predictions with clickable citations and run one-click grounded verification) and a **Project Claims Matrix** comparing Consensus vs. Contradictions across sources
- Expand the **Audio & Podcast Studio** with a **Project-Wide Multi-Source Podcast** tab, **Recurring Scheduled Shows** (topic/keyword filters, rolling lookback windows, uncovered-only deduplication, cadence scheduling, and Briefing Queue continuous playback), and **One-Tap Voice Memo** recording inside the `+` Capture Sheet
- Upgrade AI Chat and AI Actions to **real-time SSE text streaming** with a **Stop** control and live **Context Token Budget** telemetry, plus progressive low-latency **ElevenLabs audio streaming**
- Capture compact medium-resolution **still-frame keyframes** (max 640px JPEG) automatically on video bookmarks with click-to-lightbox preview
- Add **Local Document & Media Ingestion** (offline PDF, EPUB, Markdown/TXT, Quick Text Clips, and Local Video files with HTTP Range playback and transcription)
- Add a zero-OAuth **RSS & YouTube Channel Wire** (paste any YouTube video, `@handle`, or RSS URL, or tap Follow on a video to review and import or auto-import new dispatches)
- Include a cross-browser **Chrome / Edge / Firefox MV3 Extension** (`browser-extension/`) for one-click rendered DOM and selection capture to local INFORMANT
- Add **Markdown Vault Export (`.zip`)** for Obsidian/Logseq inside the existing item and project export dialogs (YAML frontmatter, `?t=` timestamp deep-links, embedded bookmark keyframes, Claims tables, Mermaid mind maps, and project `_Index.md` MOC)
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 37)

## v1.4.19 — Android, Windows and Linux

- Replace the Windows portable executable with an NSIS **Windows Setup installer** (`INFORMANT-Setup-1.4.19.exe`) with Start Menu and Desktop shortcuts, standard `%APPDATA%\INFORMANT` library storage, automatic one-time non-destructive migration of existing portable libraries from `Downloads`, and a built-in desktop **auto-updater**
- Overhaul the interface app-wide to the **Dossier Wire** design system with refined typography, contrast, and polish across tabs, cards, editors, and settings
- Fix **find-in-tab** search highlighting and navigation across transcripts, notes, comments, rich-text editors, AI actions, and project multi-video panels
- Sync Story Engine connection credentials automatically via RykerSoft Pro access (`providerKeys/com.rykersoft.informant`)
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 36)

## v1.4.18 — Android, Windows and Linux

- Add a new **Listen / Podcast** tab with multi-tab source selection (article, transcript, chat, notes, bookmarks, comments, summary, and any custom AI action tab), six built-in show presets (Science Radio, Deep Dive Duo, Roast & Satire, Roundtable, Documentary, Quick Brief), and a natural-language custom episode builder with saveable presets
- Integrate Story Engine's multi-voice actor directory, per-line expressive deliveries, inline pause tags, instant voice previews, on-demand Voice Designer, and optional Story Engine ghostwriter writing
- Stream podcast episodes progressively: playback begins as soon as the opening section is ready while buffering up to 3 sections ahead, with an interactive auto-scrolling read-along transcript and one-tap **Download MP3** export
- Add a bottom **Listener Call-In / Follow-Up Q&A** bar that answers questions in character as a caller/listener message using the same show settings and cast
- Add true Android background audio playback via a native `mediaPlayback` Foreground Service with lock-screen MediaSession controls, audio focus, wake lock, and headphone-disconnect pause, plus Web/Desktop MediaSession controls
- Move **Send to reader** off the tab bar into the long-press / right-click tab context menu (with Send to reader, Queue for reader, Reader queue, Listen / Podcast, Copy content, and Close tab) so the tab bar stays focused on tabs
- Add live collaborative session sharing via link for any standalone item or project using Google Sign-In, with real-time Firestore sync across tabs, notes, chats, transcripts, and podcasts
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 35)

## v1.4.17 — Android, Windows and Linux

- Add Story Engine text-to-speech and make it the default TTS engine for RykerSoft Pro accounts (loaded automatically in session memory via RykerSoft Hub, with personal connection code override, voice/delivery picker, and instant voice sample preview)
- Switch transcripts to a TTS-optimized sentence view when TTS mode is enabled, ignoring timestamps, merging mid-sentence caption line breaks, and splitting cleanly on sentences, colons, and semicolons
- Buffer three TTS sections ahead of playback with no added inter-clip pause
- Add first-class audio support for audio URLs and local file uploads with an in-app audio player and timestamped transcription
- Add Library multi-select, a dedicated project creation dialog, and icon-only Reader Queue and Settings header controls
- Harden YouTube transcript and article retrieval with multi-tier and direct Innertube fallbacks
- Preserve existing saved libraries, projects, and the Android signing identity (versionCode 34)

## v1.4.13 — Android, Windows and Linux

- Keep the article header word count and reading-time estimate in sync with the current body after re-scraping previously saved articles
- Retain the improved direct on-device article retrieval and preserved libraries from 1.4.12 (versionCode 30)
- Publish Windows x64 portable and Linux x64 AppImage / `tar.gz` editions from the same released 1.4.13 source; the existing signed Android APK remains unchanged
- Include the desktop runtime so packaged Windows and Linux users do not need to install Node.js separately
- Send reviewed content directly to an awake CrossPoint reader on the same Wi-Fi; remember editable reader addresses and verify transfers without requiring Inbox or a pairing file
- Keep exact snapshots in the local Reader queue for later foreground sending, with optional desktop Inbox publishing available separately
- Preserve stable IDs when opening legacy analyses and finish pending desktop saves before normal window closure

## v1.4.12 — Android

- Import complete article bodies more reliably, including Daily Mail, while rejecting navigation, consent and verification pages as false successes
- Preserve article paragraphs, captions and images while removing active page content
- Retrieve Android articles directly on the device without automatically sending failed article URLs or provider credentials to a scraping service
- Keep existing saved items and projects during the signed Android update (versionCode 29)

## v1.4.11

- Make direct Send to reader the default on Android, Windows and Linux; CrossPoint Inbox and pairing files remain optional
- Remember each app's reader connection and exact manual IP draft, with foreground readiness and verified immutable EPUB transfers
- Add a reusable Node/Electron SDK alongside the existing Android bridge, including identity checks, progress, safe retries and Library confirmation
- Retain the separately selected desktop queue for unattended delivery

## v1.4.10

- Send reviewed content directly from Android to a paired CrossPoint reader, with QR pairing, live readiness, saved reviews and verified Library receipts
- Accept bare reader IP addresses and remember exact editable drafts; offer desktop queued delivery separately
- Fix speech startup, pause/resume, cancellation and stale callbacks, and improve narrow-screen controls, popovers, selection and scrolling
- Preserve saved browser data on startup instead of running the obsolete one-time purge
- Add Linux x64 AppImage and tar.gz builds with persistent storage, including migration of existing legacy libraries; retain Windows portable and signed Android builds (versionCode 27)

## v1.4.5
- Use folder-plus icons without visible text for both Add to project buttons
- Keep descriptive tooltips, accessibility labels, and the project picker heading
- Preserve the standalone import flow, saved work, and Android app data during the signed update (versionCode 22)

## v1.4.4
- Import URLs as individual home-screen items by default, without creating or selecting a project
- Open standalone videos full-screen with Info selected on desktop and Android
- Move a video into an existing project with Add to project beneath the player, preserving its notes, bookmarks, transcript, chat, and playback position
- Choose Single video or the original Project-based import under Settings → General → URL import behavior
- Preserve Android app data during the signed update (versionCode 21)

## v1.4.3
- Stop reopening old shared links on ordinary launches and Android resume; new Android shares and manual imports remain available
- Restore the active project, expanded video, selected tab, and reading position after reopening
- Preserve the existing Android signing identity and local app data during updates

## v1.4.2
- Restore a complete, source-backed release after an unreleased direct-device build advanced the Android version
- Preserve the trusted Android signer and provide a monotonic update path without removing local app data
- Rebuild synchronized Android and Windows artifacts from the current stable source

## v1.4.0
- Add Model now opens a provider picker with authenticated Gemini/OpenAI catalog refresh, search, and manual model-ID entry
- Models can be assigned centrally to chat, app functions, and every built-in or custom action
- OpenAI BYOK and RykerSoft Pro-session keys now work across model discovery, desktop AI routes, and native Android AI calls

## v1.3.2
- Consolidate transcript configuration into a single YouTube Transcript API Key field and remove redundant Webshare Proxy Key settings
- Route mobile transcript retrieval through native Capacitor HTTP to eliminate browser CORS/preflight failures
- Enable seamless key fallbacks across desktop and mobile environments
- Optimize desktop transcript routing through the local backend proxy

## v1.3.1
- Add a permanent bookmark action beside Share, Copy, and Export beneath the video player
- Generate each bookmark's default title from the complete transcript sentence nearest the exact playback timestamp
- Let users edit bookmark titles normally or open the bookmark/timestamp control to fine-tune fractional-second timing
- Preserve AI results more reliably when saving generated content into a new or existing custom tab
- Make public access BYOK while granting family-and-friends Pro by authenticated RykerSoft UID and exact package entitlement
- Load only INFORMANT's package-scoped provider keys into memory for an entitled session; clear them on sign-out and never embed them in distributable artifacts
- Keep the Pro access path on Firebase Auth + Firestore so it works on Spark without a Cloud Functions/Blaze dependency
- Remove bundled YouTube, transcript, Webshare, and other provider credentials from distributable client/server assets
- Route packaged Windows Google sign-in through a temporary loopback helper in the system browser while retaining context isolation, sandboxing, and web security

## v1.3.0
- Export full projects as RykerSoft Portable Project JSON with normalized resources, typed tabs, resumable chat history, analyses, and INFORMANT restoration extensions
- Import the portable format back into INFORMANT while preserving notes, bookmarks, transcripts, comments, chats, analyses, playback, and tab layout
- Standardize RykerSoft pro access on Google sign-in across Android, Electron, and web
- Add UID-preserving Google linking and password reset for migration-only legacy RykerSoft accounts; new password accounts can no longer be created in INFORMANT
- Add accessible in-field show/hide controls to the legacy password and every stored API-key field
- Register the release-signed Android client and certificate fingerprints in hub Firebase for native Google authentication
- Improve mobile action optimization, transcript fallback handling, article fetching, and project artifact round-tripping

## 1.2.6
- Save any single video or article as its own INFORMANT JSON (pick which tabs to include) from the card download button
- Import that item JSON into any other project via Workspace → Add content
- Exported JSON is tagged with `app: INFORMANT` / package id so files are recognizable offline
- Android Save uses the system Save As dialog (Downloads / other folders) instead of only the share sheet; Share remains a separate option
- Project save/export uses the same Android Save As flow

## 1.2.5
- Fixed TTS mode on AI action tabs (Summary, Key Takeaways, Analysis, custom actions)
- Timestamp seek chips no longer steal taps in TTS mode — paragraphs stay selectable for playback
- AI action content marks fenceable blocks and disables seek chips while TTS is open

## 1.2.4
- Fixed TTS mode race that flashed section fencing then snapped back to the default text UI
- TTS ownership + React-owned `data-tts-root` keep section colors, tap/long-press, and no-highlight mode stuck while the toolbar is open
- Notes tab switches to markdown preview in TTS mode so paragraphs can be fenced

## 1.2.3
- Fixed TTS section fencing so taps, long-press, and status colors work after React re-renders
- Word highlighting fully disabled in TTS mode (document-level); seekbar removed from TTS toolbar
- Transcript/button rows can be selected for TTS without triggering seek-on-tap

## 1.2.2
- Compact TTS toolbar: provider dropdown, generated/total counter, prev/next controls
- Tap a section to select the start point; Play continues from that section onward
- Word highlighting disabled in TTS mode — taps select text blocks, not word ranges
- Section text color reflects TTS status (pending, generated, selected, playing)
- Exit TTS mode with the tab speaker toggle (Exit button removed)

## 1.2.1
- TTS mode toolbar with section fencing: tap paragraphs to play, long-press for generate / regenerate / download clip
- Segmented Piper & ElevenLabs generation — plays the first section ASAP and queues the next; Stop cancels without freezing the UI
- Cached TTS audio is reused when text and voice settings are unchanged (no regenerate)
- Piper synthesis runs off the UI thread (Web Worker) so the app stays responsive
- Preview buttons for each TTS provider in Settings → TTS

## 1.2.0
- Text-to-speech on every content tab: tap the speaker button and choose **ElevenLabs**, **Piper TTS**, or **System TTS**
- Reads the current tab script, or only your highlighted selection when text is selected
- Smart scripts for comments (“Username said…”) and bookmarks (“bookmark at N minutes titled…”)
- New **Settings → TTS** section for voices, models, rates, Piper downloads, and ElevenLabs controls
- ElevenLabs API key can sync from RykerSoft hub unlock or be entered under Settings → Keys / TTS

## 1.1.0
- RykerSoft AI unlock: sign in with your RykerSoft account in **Settings → RykerSoft AI unlock** to sync Gemini and Groq keys after unlocking INFORMANT in the RykerSoft App Manager
- Gemini AI features (chat, AI actions, analyses) are now unlock-gated; transcripts, metadata, and comments remain free
- Manually entered keys in Settings → Keys still work and take priority

## 1.0.4
- Picture-in-Picture from an expanded video keeps the card open and fullscreenes the tabs, so you can watch in the mini-player while reading or running AI tools
- Closing the expanded card leaves PiP playing on the project workspace
- Chat and AI actions cite bare transcript timestamps that jump the player when tapped
- Video chat prefers transcript context when available so citations can seek
- Read-only chat/action text uses native selection on Android (long-press copy works more reliably)

## 1.0.3
- Package ID changed to `com.rykersoft.informant` (clean install may be required if you had `com.informant.app`)
- Hub screenshots added for the RykerSoft listing

## 1.0.2
- Installable release-signed APK for the RykerSoft hub

## 1.0.1
- Initial INFORMANT release for the RykerSoft hub
