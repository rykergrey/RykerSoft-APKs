# Index Assistant updates

## 1.83.2 · 2026-12-21
Direct signed Relay companion support for Contacts, Threads, and New thread, plus instant timer and delegated reminder fixes.

- **Signed Relay companion access**: Approve Relay under **Plug-ins → Connections** in Relay to browse Index contacts and threads, start a conversation with a chosen contact, and follow that thread automatically across app switches. Every request verifies Relay’s package, release signature, device lock state, and your consent switch.
- **Instant countdown timers & delegated reminders**: Includes all 1.83.1 fixes so Operator starts countdown timers immediately without contact bounce-backs and delegated reminders save reliably without hitting tool step limits.

## 1.83.1 · 2026-12-21
Timers now start right away without bouncing between contacts, and delegated reminders save reliably without hitting tool step limits.

- **Instant countdown timers**: Asking Operator to set, check, or cancel a timer now runs directly on the phone without handing off to another contact or bouncing back.
- **Direct handoff execution & anti-bounce guard**: Explicit timer handoffs now run local quick commands on the target contact's turn, and handed-off contacts no longer bounce requests back to Operator.
- **Reliable delegated reminders**: Unified Calendar & Reminders guidance and capability discovery stay aligned on handed-off turns, tool argument validation gives specific field feedback and normalizes common model quirks, and repeated failing tool loops stop cleanly instead of hitting the tool step limit.

## 1.83.0 · 2026-12-19
Tap any message to play or stop cached speech, hear your own messages in your voice, and drag horizontally to scrub playback.

- **Tap any message to play or stop**: Per-message Play buttons have been replaced with universal tap-to-play across regular chats and family chats. Tap any message body to start speaking it, and tap again to stop—links, buttons, pills, and attachments keep working normally.
- **Stored speech replay**: Spoken messages are saved automatically after their initial playback so replaying them reuses the stored audio instead of regenerating speech each time.
- **Play your own messages**: Tap your own messages in regular or family chats to hear them read aloud using your configured TTS voice (or your Family radio voice).
- **Live progress fill & drag-to-scrub**: Active messages show a green outline and a subtle left-to-right background fill tracking playback position. While playing, touch and drag horizontally anywhere on the message to jump smoothly to any point in real time.

## 1.82.2 · 2026-12-19
Unified unread-first Chats, a slim customizable floating edge handle with slide-out controls, and instant push-to-talk for every contact.

- **Unread-first unified Chats**: Unread conversations now appear together at the top under **Unread**, followed by all other chats in most-recent order. Family and regular conversations share the exact same layout, search filters, pin, rename, archive and delete controls.
- **Floating edge handle & settings**: Configure the slim edge handle under **Settings → Floating button** (show over other apps, optional in-app display, left or right edge, handle size, idle visibility and quick-tap target). Drag up or down along the edge to move it, or slide inward to bloom the thread selector.
- **Minimal recording controls**: While recording from the floating handle, the handle itself shows a red outline with a live voice level meter. Tap to **Stop and send**, or slide inward for **Stop and send**, **Stop and copy** (copies the transcript to your clipboard), or **Cancel**.
- **Instant Hold push-to-talk**: Chats pairs a larger **New chat** button with a compact **Hold** button that starts immediately on touch-down, defaults to Operator, and includes all AI contacts and confirmed family members.
- **Reliability**: Improved Ring receiver reconnect logging and status reporting, plus Patch and Workshop routing refinements.

## 1.82.0 · 2026-12-16
Talk to Index from other apps, hear new family replies aloud and compare voices directly in the list.

- Enable **Floating mic** in Settings and allow Index to appear on top. Tap the flower for a new chat, hold to choose a chat or drag to move it. Use **Stop and send** to submit a request.
- Tap the speaker in a family chat to hear new messages while it’s open. Each conversation remembers its own setting on this phone.
- Search available voices and play samples without changing your selection. Tap a name to select it, then save when you’re ready.
- Swipe left twice to delete a chat, or tap **Cancel** after the first swipe.

## 1.81.2 · 2026-12-15
Swipe chats to archive or delete, browse archived threads, and jump straight from Workshop cards to Workshop or T3 Code.

- Swipe right on any chat thread to archive it, or swipe left to delete it with confirmation.
- Expand Archived at the bottom of Chats to view, open, or un-archive threads; sending a new message in an archived thread automatically un-archives it.
- Workshop build cards now include Workshop and T3 Code thread pills so you can jump straight to the Workshop item or open the exact T3 Code thread on your Android device.
- Use the movable floating microphone on Chats to record for your most recent chat, or hold and slide left to switch chats or start a new voice thread.
- Guided Patch setup walks administrators through choosing a build computer and configuring a read-only GitHub token.
- Improved Workshop builds with transfers up to 500 MiB, Markdown updates, cancellation and archival controls, multi-date calendar handling, and spoken false-start handling for local device commands.

## 1.80.0 · 2026-12-15
If a reply goes missing, you can ask Operator to help report it.

- Index maintainers can set up Patch in Settings → T3 Code. Ask Operator about a missed reply or failed action, then review the recent messages and diagnostics before starting a repair.
- Follow progress, answer questions and install a private test build from the Patch chat. Report what still needs work or approve the tested version for RykerSoft.
- Patch can flag stalled replies and recurring problems privately. You decide which reports to send.

## 1.79.0 · 2026-12-15
- Ask Index to make a flyer, image, website or video. Open Workshop to follow progress, answer questions, request changes and save finished files.
- Household owners can set permissions, limits and review requirements for each person under Settings → Administration. Automatic creation requires a paired computer for that member. Existing requests stay under manual review until setup.
- Personal projects keep their own T3 Code controls, including model selection and project alerts.

## 1.78.0 · 2026-12-14
- Operator can now alert you sooner when a new version of Index is published. If a push is delayed or unavailable, Index also checks when you open the app and periodically in the background.
- Tap Download and install in Operator’s message. If Android asks for install access, turn on Allow from this source for Index and return. On older versions, tap Download and install again.
- Follow download progress in chat. Index checks the file, version and signing certificate before Android asks you to confirm the update.

## 1.77.0 · 2026-12-14
- Give Family members private nicknames and aliases, use @mentions and start group chats with people and AI contacts. Choose who can join automatically in Assistant Defaults.
- Ask your own AI contact to write to someone who doesn’t have that contact. Review the recipients and message, then tap Send or say “confirm send” when offered. Ask for a private report or draft a follow-up from the replies.
- Schedule a one-time or daily Family reminder with separate approval. Stop future sends from the original chat or Family settings. Calendar changes no longer send a separate Family message.
- Choose a notification, spoken alert or incoming call for each contact’s calendar alerts, alarms and reminders. Control how much is read aloud, see upcoming alerts in Calendar → Alerts and request a callback without moving the appointment.
- Search chats by subject, person, filename or message text, including archived chats. Jump to a matching message, find conversations that need attention and return to a saved recording.
- Replay a group exchange from any reply. Playback continues through the remaining speakers in order and stops when you stop it.
- Ask for a timer in everyday language. Index asks for clarification when you give multiple times and recovers saved requests if immediate processing fails.
- Contacts handle Gmail lookups and Google Sheets requests more reliably, explain available actions more clearly and avoid passing a request straight back to the contact who handed it off.

## 1.76.1 · 2026-12-13
- Chat image generation & editing via T3 Code: asking Operator to generate, reimagine, or transform an image now runs on your connected T3 Code computer via Workshop (uploading any attached photo and delivering the finished image back into chat with a tappable T3 thread pill) instead of calling a direct image API
- Add email to daily briefings right in chat: saying “can you include email please”, “include email in the morning update”, or “include email in the daily briefing” updates Operator’s briefing directly instead of handing off to another contact or misreading “email” as a send-email command
- Truthful T3 verification & multi-turn image uploads: asking whether T3 Code was used on a previous turn now checks read-only instead of starting a new thread, and follow-up T3 image requests automatically include an image attached earlier in the chat
- Stops unbacked action promises (“On it”, “I’ll set that up”) from passing through or speaking aloud when no tool actually ran, prompting the contact once to carry out the action or report plainly

## 1.76.0 · 2026-12-13
- Tappable confirmation pills across chat: completed Personal Wiki edits, T3 Code threads, tracked issues, settings/voice/contact changes, schedules, connected app saves, and generated media now show compact pills you can tap to jump straight to the exact thread, page, or setting
- T3 Code model selection & image/file uploads: request specific T3 Code models by name (such as Gemini Neon), tap a T3 pill to open that exact thread in T3 Code, and attach images or files in chat to upload directly into T3 Code threads and Workshop builds
- Reference-image restyling in chat: attach a photo or image and ask Operator to reimagine, restyle, or transform it directly in chat
- More reliable first-turn follow-through & receipt-backed verification: contacts have always-on Personal Wiki, Calendar, and self-config tools with on-demand mid-turn capability loading, and replies cannot claim an action completed without a matching confirmation receipt

## 1.75.2 · 2026-12-13
- Consolidated Settings → Alerts & Notifications (and matching controls on every contact’s profile) to configure per-contact alert sounds, custom audio imports, background notifications, and automatic read-aloud rules (Always, In app only, When away only, Off, or App default)
- Attach audio or image files directly in chat, generate images on demand (and assign them as contact portraits), or ask Operator to generate custom notification sound effects with T3 Code, preview them in chat, and assign them to any contact
- Expanded natural-language Operator controls to adjust app preferences and how any contact responds, speaks, or alerts you without opening Settings
- Tightened Family radio voice recording and previews in Settings → Family → My radio voice with live 6–15s recording guidance, instant playback status, and reliable single-clip previews

## 1.74.0 · 2026-12-13
- Index self-repair & issue tracking: Operator and any designated coding agent (Crew → Coding & self-repair) can track Index Assistant bugs, issues, and feature requests (ISS-1, …), inspect Index conversations for troubleshooting, and send secret-scrubbed thread transcripts and tracked issues straight to Index-Assistant in T3 Code — in chat, from Settings → T3 Code, or via Troubleshoot in T3… in any chat menu
- Gemini 4 Neon research & multi-provider search links: dedicated Research duty directs external web research and buying comparisons to Perplexity (or your preferred search providers) with optimized links, and any contact can generate tailored multi-provider search links from Settings → Search
- Cleaner T3 Code threads: the Android context block is now sent once per thread instead of repeating on every follow-up or revision
- Voice recording time-limit protection: hitting the 2-minute limit now stops cleanly and transcribes your recording into the text box so you never lose progress
- Truthful send & action verification: strips unbacked sent/started claims when no sending or starting tool actually completed, and closes Operator settings/device receipt gaps

## 1.73.1 · 2026-12-12
- Simplified Operator's first-launch update message and separated prompt examples from quick links (Open Workshop, Open Files)
- Fixed example prompt chips so tapping them fills or replaces the message box cleanly without draft lockouts
- Removed all bottom toast and snackbar popups across the application

## 1.73.0 · 2026-12-12
- Confirmed family relationships and parental Workshop oversight: both people confirm permanent roles within a household, and a confirmed parent owner gets per-child Files tabs, pre-build approval before T3 Code tokens are spent, category and assistant-chat controls, and category-only safety check-ins
- Family Workshop: household owners can grant and review scoped project requests (websites, documents, apps, spreadsheets, automations, and silent or narrated videos) without exposing their computer or T3 credentials
- Workshop and six new specialists (Finch, Iris, Delta, Forge, Remy, and Quinn) coordinated by Operator, with shared design preferences, universal mobile-first Index context for T3 requests, 32 MiB streaming file transfers, and optional encrypted Google Drive recovery
- Operator update notifications with verified in-app downloads, automatic first-launch feature walkthroughs, location reminders, countdown timers, journals and agenda check-ins, crew debates, and private Family chats and radio

## 1.69.1 · 2026-12-11
- Contacts with Google Calendar, Tasks, Gmail, Drive, Sheets, Wiki, and reminders enabled together now handle reminder and calendar requests cleanly without hitting a tool limit error

## 1.69.0 · 2026-12-11
- New 7-step Setup & Feature Guide for new users (and reopenable anytime from Settings) with live readiness status and direct links to connect AI models, Google accounts, voices, connected apps, T3 Code, Wiki, and Ring & Pebble
- Built-in Calendar & To-Do tab combining calendar events, dated reminders, and a separate No Date to-do list with List View, Month View, tags, and saved custom views
- Multi-account two-way Google Calendar and Google Tasks sync (Personal + Work accounts) with RSVP responses, recurring series support, read-only calendars, near real-time background sync, and fast batched updates
- Clear Event vs. Reminder behavior: calendar events (including annual recurring events) come and go on their upcoming schedule without appearing in Overdue, while reminders and tasks require completion checkoffs
- Bulk-complete reminders (one-tap section clear, multi-select mode, or by voice/chat) with 1-tap Undo and a sliding header status banner showing live sync progress
- Strictly device-local calendar alert controls so this phone's notifications stay independent from your other devices

## 1.64.0 · 2026-12-10
- New Graphite Console design with work-style DMs, multi-person group chats, full-color portraits, and live People, Wiki, and Settings tabs
- 2-Way Push-to-Talk Radio mode for 1-on-1 and group chats with live Hold-to-Talk and Volume Down PTT, audio meters, and a docked thread toggle
- Personal Wiki replaces fragmented memory with editable Markdown pages for people, projects, and facts, complete with wikilinks, health checks, and 1-tap Undo
- Hybrid New topic and New thread controls: start a fresh topic in place by button, voice, or configurable idle break while keeping scroll history and Wiki intact, or spin off a separate thread anytime
- Smarter initial spoken acknowledgements that match what you asked and refresh automatically when you change a contact's voice
- ScribeHouse transcription and Story Engine voices built in with automatic fallback
- More accurate Google Calendar checks across every visible calendar (including shared, family, and Birthdays calendars) with full pagination and 1-year birthday/event search

## 1.60.0 · 2026-11-20
- Calendar events you ask for are added at once, including all-day events, a calendar you name and a location
- The reply states exactly what was saved: calendar, title, date and time, place
- Every event card has Open in Calendar and Edit details, which unfolds every field in place
- Emails and files an answer used are linked so you can open the original
- Sending an email now needs your tap on Send email; a spoken or typed yes never sends
- Reconnect Calendar once in Connections to use calendars other than your primary one
