# yoink. User Guide

## Table of Contents

- [Getting started](#getting-started)
- [Downloading media](#downloading-media)
- [Watching](#watching)
- [Editing in Studio](#editing-in-studio)
- [AI connections](#ai-connections)
- [PRO Features](#pro-features)
- [Privacy and credentials](#privacy-and-credentials)

## Getting started

Install the package for your operating system. If Yoink detects missing media tools, choose **Download & set up tools**. On Windows and Linux this installs verified builds in the app folder. On Linux, open **Settings → Engine updates** to check for `yt-dlp`, `ffmpeg`, and `ffprobe`. On Arch/Omarchy and Debian/Ubuntu, **Install or repair Linux tools** opens a terminal with the distribution package manager; review and confirm its transaction. Debian packages also declare the tools and playback plugins as dependencies when installed through a package manager. The AppImage includes GStreamer playback plugins. Open yoink. and paste a supported media URL, or open Studio and import a local media file.

On portrait screens, use the filter button in the title bar to choose download status, media type, and sort order. The library starts directly below the title bar. Open a completed video to focus on it alone; its three-dot menu contains Media details, Clip history, and Close video.

## Downloading media

Choose Video or Audio, select a preset, and expand Advanced when you need an exact container, codec, resolution, frame rate, bitrate, subtitle, metadata, or transfer configuration. Video defaults to an H.264/AAC MP4 at up to 1080p without upscaling; audio defaults to a high-quality MP3. Active downloads can be stopped and retried.

## Watching

In **Settings → Appearance**, choose Original or OLED for the dark background and pick primary and secondary accents. Select **Save changes** to keep your choices. **Reset colors** restores orange and teal.

Tap a subtitle to open **Subtitles** in the sidebar. Drag the text to move it or drag a corner to resize it. **CC** still toggles captions.

Open **Audio** to drag an EQ band, adjust low cut or change the preamp. The spectrum shows measured output when audio is available. Double-click a band to reset it. **Background Audio** opens the separate mixer. On desktop, choose **Use direct stream** when available to process YouTube audio. Embedded playback bypasses audio effects.

Use **In** and **Out** to mark a clip. The tray below the player spans the full window. Scroll or swipe through the playlist, or use **+** to add hidden tabs. Drag tabs to reorder them.

## Editing in Studio

Open a completed download or import a local file. Use the timeline and exact time fields to create up to ten-second initial selections, split or add clips, then export precise or lossless versions. Metadata, track selection, joining, audio replacement, overlays, and other supported FFmpeg operations create new versions while preserving the original.

Studio autosaves independent editing sessions for each video. Back closes the editor after saving, and reopening the video restores the selected tool and timeline. Use **Proxy** in the editor header to preview a cached, easier-to-seek copy while exports continue to use the original media.

## AI connections

Open **AI connection** from Studio. You can enter personal OpenAI, Gemini, or Groq keys for the current app session. On desktop, the installed official Codex CLI can also connect an eligible ChatGPT plan for text planning and questions; transcription still needs OpenAI or Groq.

Every cloud request shows its provider, input route, uploads, warnings, and estimated cost before approval. Quotes expire and can be approved once.

## PRO Features

Items marked * require administrator-granted Yoink Pro access for your RykerSoft account.

* **Managed OpenAI access** — Assistant and supported transcription requests can use the package-scoped OpenAI credential.
* **Managed Gemini access** — Assistant, still-frame, and explicitly approved video requests can use the package-scoped Gemini credential.
* **Managed Groq transcription** — Speech transcription can use the package-scoped Groq credential.

To activate Pro access:

1. Open **AI connection → RykerSoft Pro access**.
2. Choose **Continue with Google**. Sign-in occurs in your system browser.
3. Use the same RykerSoft account that the administrator granted for `com.rykersoft.yoink`.
4. Return to yoink. and confirm that Pro is active and the needed providers show ready.
5. Use **Refresh access** after an administrator changes a grant or provider configuration.

An entitlement for another RykerSoft application does not unlock yoink. If access is revoked or cannot be verified, managed credentials are cleared and free mode remains available.

## Privacy and credentials

Personal and RykerSoft-managed provider credentials stay only in native process memory and clear when the app exits. Personal keys take priority. yoink. does not place provider credentials, Firebase refresh tokens, or entitlement state in browser storage, media history, exports, or project files.

Downloaded and imported media remains local unless you approve a provider route that uploads a transcript, sampled frames, or video. Full-video upload is Gemini-only and always requires explicit review.
