# Index Assistant user guide

- [Getting started](#getting-started)
- [Chats, topics, and threads](#chats-topics-and-threads)
- [2-Way Push-to-Talk Radio](#2-way-push-to-talk-radio)
- [Personal Wiki](#personal-wiki)
- [Google services and reminders](#google-services-and-reminders)
- [Ring and watch](#ring-and-watch)
- [PRO Features](#pro-features)

## Getting started

- Open Index Assistant, then open Settings → Models & Accounts → Providers to sign in to RykerSoft Pro with Google or add your own provider keys.
- Allow microphone and notification access when asked. For reminders and callbacks, allow Alarms & reminders.
- Manage your team on the People tab: start with the default team or edit each contact's instructions, model, voice, and connected app access.

## Chats, topics, and threads

- Tap your main assistant at the top of Chats to jump straight into your ongoing thread, or tap New thread / Group chat to start a separate conversation.
- Inside any chat, tap + to add or remove colleagues, type `@` to mention someone directly, or hold/tap the mic to record with live voice metering.
- Tap **New topic** at the bottom of a chat (or in the `⋮` menu), or simply say **"new topic"** / **"New topic: ..."** to clear the model's prompt context in place while keeping earlier messages visible in scroll and in your Personal Wiki.
- Long pauses automatically insert a fresh topic break after your configured idle interval (default 2 hours; change or turn off under Settings → Assistant settings → Auto-fresh topic after idle).
- Tap **New thread** inside any chat whenever you want a separate empty thread for a distinct topic.

## 2-Way Push-to-Talk Radio

- Tap the radio icon on any contact card or chat header to open a live 1-on-1 or group 2-way radio channel.
- Press and hold **Hold to Talk** (or hardware **Volume Down**) to transmit, then release to send.
- Tap **New topic** on the radio deck to reset context mid-channel, **Patch in** to add a colleague live, or **Thread** to view the conversation while keeping the radio docked at the top.

## Personal Wiki

- Open the **Wiki** tab to browse and edit your shared Markdown knowledge base (`me.md`, `people/`, `projects/`, `facts/`, and `contacts/`).
- Every automatic Wiki update appears as a quiet Mint pill below the assistant reply with a 1-tap **Undo**.
- Review suggested merges and cleanups anytime under the Wiki **Health** tab.

## Google services and reminders

- Connect Google Calendar, Tasks, Gmail, Drive, and Sheets under Settings → Google & Calendars, and choose which contacts may use each service.
- Calendar questions check all visible calendars (including shared, family, and Birthdays calendars) automatically.
- Event cards include **Open in Calendar** and **Edit details** in place. Email drafts always wait for your tap on **Send email**.
- Connect Hyperscribe Mobile under Settings → Connected Apps to route notes and reminders directly to Hyperscribe.

## Ring and watch

- In Settings → Ring & Pebble Watch → Ring controls, choose what Hold and Tap-then-hold do.
- In the Pebble app set both hold gestures to Webhook only, using `http://127.0.0.1:18765/index/hold` and `http://127.0.0.1:18765/index/double-hold`.
- Install the watch reader from Settings → Ring & Pebble Watch to read replies on your Pebble.

## PRO Features

* Access is managed for your RykerSoft account. Sign in with the same Google account in Index Assistant (Settings → Providers → RykerSoft Pro) and Pro supplies AI answers, ScribeHouse/Groq transcription, and Story Engine / ElevenLabs voices.
* Pro keys stay in memory only and are never written to the phone.
* Your own provider keys remain free to use and take priority.
