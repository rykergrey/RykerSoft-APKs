Local workspace for researching YouTube videos, articles, and Reddit posts. Import directly as individual home items, organize them into projects when ready, and keep notes and bookmarks on each item. Run chat or analysis against the material you collected. No YouTube account login — API keys go in Settings.

## Features
- **YouTube Community posts & automatic image OCR** import YouTube posts with all uncropped carousel slides, polls, quizzes, links, and live comments—and automatically extract verbatim text (OCR) and visual descriptions from embedded images whenever you run any standard or custom AI action, Chat, Claims, or Podcast analysis, sharing one local cache with TTS image narration.
- **Google Docs & Google Sheets archival import** saves a permanent local copy of text, formatting, tables, and embedded images so documents remain intact even if edited or deleted upstream. Sign in once with Google to import private Docs and Sheets alongside private YouTube playlists.
- **Image narration in Text-to-Speech** lets you toggle **IMG** on any article or Google Doc to analyze embedded images in context—including reading and explaining screenshots of text messages—prefetched ahead of playback and cached locally.
- **Find similar** suggests YouTube searches for an open video. Combine results, preview them and save a pair of videos to a new project.
- Paste links directly on Home or while reading. Import multiple Wire entries into a new or existing project.
- **Home** shows open tab counts and a floating **+** with a clipboard preview and manual text entry.
- **Share items and projects** as independent copies, read-only links, or shared copies with per-tab permissions. Include only the material you choose.
- **Research and Polls** bring public contributions to matching YouTube videos. Review text before publishing and vote once per poll with your Google account.
- Standalone URL imports appear beside projects on the home screen and open videos full-screen on Info
- Add to project beneath the player moves the video and saved work into an existing project
- Optional projects: create, search, sort, rename, export, and delete projects
- Import YouTube videos, YouTube Community posts, articles, Google Docs, Google Sheets, and Reddit URLs (single links or mixed batches)
- Improved Android article extraction, including Daily Mail, with direct on-device retrieval and no automatic third-party scraper fallback
- Choose Direct transfer from a tab menu to review and send content over local Wi-Fi.
- Sign in to share a Reader queue across devices. Link a compatible XTEINK X4 Pro with a QR code on Android or a manual code on desktop. Signed-out queues stay local.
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
- Compact text-to-speech mode on any tab including AI action results (ElevenLabs, offline Piper TTS, or System TTS) with stable section fencing, prev/next, and long-press clip options
- Segmented TTS generation with caching — first section plays quickly; unchanged text replays from cache; status colors stay applied while TTS mode is open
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

Built-in AI actions include summary, analysis, key takeaways, tips & knowledge extractor, and lists. You can add your own. Outputs can include mind maps when relevant.

## PRO Features
Items marked * require administrator-granted RykerSoft Pro access for this package, followed by Google sign-in to the same RykerSoft account inside this app.

* **AI chat** — Ask questions about the current video, article, or selected project items
* **AI actions** — Run summary, analysis, key takeaways, custom prompts, and related tools
* **Family-and-friends Pro access** — After an administrator grants INFORMANT to a specific RykerSoft UID, the app loads its package-scoped Gemini, OpenAI, YouTube, transcript, Webshare, and ElevenLabs keys for that signed-in session

## Platforms
- **Android 1.8.10 (versionCode 59)** uses Capacitor and on-device storage. Install the signed APK from RykerSoft.
- **Windows 1.8.10 (x64)** uses the Setup installer with built-in updates.
- **Linux 1.8.10 (x64)** is available as an AppImage or a `tar.gz` bundle.

## Requirements
Notes, bookmarks, portable project exchange, and System/Piper TTS need no provider account. Public users bring their own provider keys. Family and friends receive Pro only after an administrator grants `com.rykersoft.informant` to their authenticated RykerSoft UID; INFORMANT then loads only that package's keys into memory for the signed-in session. No reusable unlock code or global family role is used. Legacy password users can link Google without changing their Firebase UID or entitlement data.
