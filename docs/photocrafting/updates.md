# Photocraft.ing Updates

## 1.0.5 · 2026-12-15
- Open App updates in Settings to check for a new version and review the release notes.
- On Windows portable and Linux AppImage, you can now download a verified update and restart to install it.
- You can turn off automatic startup checks and still check manually.

## v1.0.4

- ScribeHouse is now the default speech-to-text engine for voice prompts in chat and Action Builder, with automatic fallback to Groq and OpenAI
- ScribeHouse credentials sync automatically with RykerSoft Pro access, with personal overrides in Settings

## v1.0.3

- Now on Linux, and the Windows build is up to date
- Continue with Google on Windows and Linux opens your web browser to sign in
- Restore **Continue with Google** in Settings and remove obsolete password/create-account controls
- Bundle the canonical RykerSoft Hub Firebase configuration so release builds no longer depend on an unpublished local environment file
- Use Android Credential Manager with the Hub web client ID, preserving the existing release signing identity and Pro entitlements

## v1.0.2

- Restore a complete, source-backed release after an unreleased direct-device build advanced the Android version
- Preserve the trusted Android signer and provide a monotonic update path without removing local app data
- Rebuild synchronized Android and Windows artifacts from the current stable source

## v1.0.0

- First RykerSoft hub release (`com.rykersoft.photocrafting`)
- RykerSoft AI unlock: sign in under Settings to sync Gemini keys after unlocking in the App Manager
- Removed baked-in Gemini API key from the app; AI requires hub unlock or a manual key
- Pro image models follow AI unlock / manual keys (local passcode removed)
- Craft catalog, transformation chat, Action Builder, paint/crop, multi-image, Gemini + OpenAI image providers
- Android Capacitor package and Windows Electron portable builds

## v1.0

- Initial app (pre-hub package `ing.photocraft.www`)
