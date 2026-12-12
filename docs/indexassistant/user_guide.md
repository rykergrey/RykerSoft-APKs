# Index Assistant user guide

- [Getting started](#getting-started)
- [Chats, topics, and threads](#chats-topics-and-threads)
- [Calendar & To-Do](#calendar--to-do)
- [2-Way Push-to-Talk Radio](#2-way-push-to-talk-radio)
- [Personal Wiki](#personal-wiki)
- [Google services and connected apps](#google-services-and-connected-apps)
- [Ring and watch](#ring-and-watch)
- [PRO Features](#pro-features)

## Getting started

- On your first launch, Index opens the interactive **Setup & Feature Guide**, walking through your profile, RykerSoft Pro or personal API keys, Google accounts & Calendar, AI Crew, Voices & Story Engine, Connected Apps & T3 Code, and Personal Wiki & Ring/Pebble hardware.
- You can jump to any step, skip ahead, or reopen the guide anytime under **Settings → Setup & Feature Guide** with live readiness badges.
- Allow microphone and notification access when asked. For reminders and callbacks, allow Alarms & reminders.

## Chats, topics, and threads

- Tap your main assistant at the top of Chats to jump straight into your ongoing thread, or tap New thread / Group chat to start a separate conversation.
- Inside any chat, tap + to add or remove colleagues, type `@` to mention someone directly, or hold/tap the mic to record with live voice metering.
- Tap **New topic** at the bottom of a chat (or in the `⋮` menu), or simply say **"new topic"** / **"New topic: ..."** to clear the model's prompt context in place while keeping earlier messages visible in scroll and in your Personal Wiki.
- Long pauses automatically insert a fresh topic break after your configured idle interval (default 2 hours; change or turn off under Settings → Assistant settings → Auto-fresh topic after idle).
- Tap **New thread** inside any chat whenever you want a separate empty thread for a distinct topic.

## Calendar & To-Do

- Open the **Calendar** tab for a unified Calendar meets To-Do list in List View (**No Date**, **Overdue**, chronological months, **Completed**) or 7-column Month View.
- **Calendar events** (meetings, appointments, birthdays, holidays) come and go on their upcoming schedule without requiring checkoffs or appearing in Overdue. **Reminders and tasks** stay in Overdue until you check them off.
- Connect one or more Google accounts (such as Personal and Work) under **Settings → Google & Calendars** for two-way Google Calendar and Google Tasks sync, RSVP controls, and near real-time updates.
- Use **COMPLETE ALL** on Overdue or No Date, tap the multi-select icon, or ask your assistant to bulk-complete reminders—with 1-tap **Undo** in the sliding header banner.
- Control phone alerts independently under **Settings → Calendar & Reminders** (master phone alert switch and per-calendar toggles stay local to this phone).

## 2-Way Push-to-Talk Radio

- Tap the radio icon on any contact card or chat header to open a live 1-on-1 or group 2-way radio channel.
- Press and hold **Hold to Talk** (or hardware **Volume Down**) to transmit, then release to send.
- Tap **New topic** on the radio deck to reset context mid-channel, **Patch in** to add a colleague live, or **Thread** to view the conversation while keeping the radio docked at the top.

## Personal Wiki

- Open the **Wiki** tab to browse and edit your shared Markdown knowledge base (`me.md`, `people/`, `projects/`, `facts/`, and `contacts/`).
- Every automatic Wiki update appears as a quiet Mint pill below the assistant reply with a 1-tap **Undo**.
- Review suggested merges and cleanups anytime under the Wiki **Health** tab.

## Google services and connected apps

- Connect Google Calendar, Tasks, Gmail, Drive, and Sheets under **Settings → Google & Calendars**, and choose which contacts may use each service.
- Email drafts always wait for your tap on **Send email**.
- Optionally bridge **Hyperscribe Mobile**, **SuperThinking**, and **Better Tracking** under **Settings → Connected Apps**, or link your desktop **T3 Code** environments under **Settings → T3 Code**.

## Ring and watch

- In Settings → Ring & Pebble Watch → Ring controls, choose what Hold and Tap-then-hold do.
- In the Pebble app set both hold gestures to Webhook only, using `http://127.0.0.1:18765/index/hold` and `http://127.0.0.1:18765/index/double-hold`.
- Install the watch reader from Settings → Ring & Pebble Watch to read replies on your Pebble.

## PRO Features

* Access is managed for your RykerSoft account. Sign in with the same Google account in Index Assistant (Settings → Providers → RykerSoft Pro) and Pro supplies AI answers, ScribeHouse/Groq transcription, and Story Engine / ElevenLabs voices.
* Pro keys stay in memory only and are never written to the phone.
* Your own provider keys remain free to use and take priority.
