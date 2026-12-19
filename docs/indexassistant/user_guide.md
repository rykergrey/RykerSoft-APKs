# Index Assistant user guide

- [Getting started](#getting-started)
- [Updating Index](#updating-index)
- [Reporting problems with Patch](#reporting-problems-with-patch)
- [Chats, topics, and threads](#chats-topics-and-threads)
- [Floating mic and voice previews](#floating-mic-and-voice-previews)
- [Family contacts and messages](#family-contacts-and-messages)
- [Workshop](#workshop)
- [Alerts and callbacks](#alerts-and-callbacks)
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

## Updating Index

1. Open Operator’s message about the latest version. Allow Index notifications if you want an alert outside the app. You can still read the message in chat with notifications off.
2. Tap **Download and install**. If Android opens **Install unknown apps**, turn on **Allow from this source** for Index and return to the message. On versions before 1.78.0, tap **Download and install** again. If you leave it off, you can try again later. A managed device may block this setting.
3. Keep the message open while Index downloads and verifies the update. If verification fails, check your connection and available storage, then try again from the latest message.
4. Tap **Update** in Android’s installer. Your chats and settings stay in place. You can turn off access afterward under **Settings → Apps → Special app access → Install unknown apps → Index**. The path varies by phone.

Index checks when you open the app and periodically in the background. Starting with 1.78.0, compatible phones also receive a push when a release appears in the RykerSoft catalog. Offline phones and Android battery restrictions can delay the alert.

## Reporting problems with Patch

If a contact misses a reply or an action seems incomplete, describe what happened and ask Operator to log an Index issue. Check whether the action already happened before trying it again. If you have T3 Code access, the chat menu also offers **Troubleshoot in T3 Code**.

**Patch** helps Index administrators try fixes privately before deciding whether to publish them. Regular updates work without Patch. On the owner’s phone, go to **Settings → T3 Code → Set up Patch**.

- **Choose a computer.** Pick the Linux computer that builds Index. If it is missing, connect it under **Add a computer** with Start and steer access, then refresh its projects.
- **Get private test builds.** Your phone needs a GitHub token to download fixes. Use **Review tokens** to check an existing token or **I need a token** to create one. Select **Only select repositories → rykergrey/Index-Assistant**, **Contents → Read-only** and the required read-only Metadata. Keep write access on the computer.
- Paste the token value only in **GitHub read token**, never in chat. Choose **Check access and enable Patch**. Use **Manage access** when your token expires.

1. Ask Operator or Patch to investigate a failed action with T3, or use **Review with Patch** from the affected conversation. Inspect the messages and diagnostic events. Remove anything unrelated or private. **Investigate and fix** sends the reviewed report to T3 and its coding provider and authorizes a separate repair branch and private test build.
2. Check the private Patch conversation for progress and questions. Some computer permissions need attention in T3. Background updates can be delayed. You can reopen active reports or turn recurring failure alerts off in T3 Code settings.
3. Tap **Download and install** and approve the update in Android. Reopen Index and test the original task. Use **Still broken** or **New problem** to prepare a follow-up for the same repair. Private tests update your installed app in place. Returning to a public version can require a newer build.
4. If it works, choose **Fixed**, then **Review release**. Check the version, changes and file digest. **Merge and publish** authorizes the source merge and release of that exact tested build to RykerSoft. Patch checks publication before confirming success.

Closing a report or disconnecting stops tracking on this phone. Work or publication already authorized on the computer can continue. Regular public updates through Operator are independent of Patch.

## Chats, topics, and threads

- Unread conversations appear together at the top under **Unread**, followed by all other conversations in most-recent order. Family and regular threads share the same layout, filters, pin, rename, archive and delete controls.
- Tap **New chat** to pick one or more people, or press and hold **Hold** to start talking immediately to Operator (or slide up to any AI contact or confirmed family member).
- Tap your main assistant at the top of Chats to jump straight into your ongoing thread, or tap New thread / Group chat to start a separate conversation.
- Inside any chat, tap + to add or remove colleagues, type `@` to mention someone directly, or hold/tap the mic to record with live voice metering.
- Open any saved chat to continue after a pause. Swipe right to archive a chat. Find it under **Archived** or in search. Sending a new message restores it to your list. Swipe left twice to delete, or tap **Cancel** after the first swipe.
- Under **Settings → Assistant Defaults**, optionally auto-archive inactive chats after 7, 30 or 90 days. The default is Off. Pinned chats and chats needing attention stay visible.
- Tap **New thread** inside any chat whenever you want a separate empty thread for a distinct topic.
- Search by person, subject, filename or words from the conversation. Search includes archived chats. Open a result to jump to its matching message. Choose **Needs you** to see outstanding actions.
- Tap any message—including your own—to play its stored speech aloud, and tap again to stop (links, buttons, pills, and attachments still work normally). While playing, a green outline and subtle left-to-right fill track position; drag horizontally anywhere on the message to scrub in real time. In a multi-contact exchange, playback continues through the remaining speakers in order until you stop it.

## Floating mic and voice previews

1. Open **Settings → Voice & hardware → Floating button**. Turn on **Show over other apps** and allow Index Assistant to appear on top. You can also choose whether to show the handle inside Index, pick the right or left edge, adjust handle size and idle visibility, and choose what a quick tap records to.
2. Drag the slim edge handle up or down along the edge to position it. Tap to start recording, or slide inward to fan open recent threads or **New thread**.
3. While recording, the edge handle shows a red outline and a live voice input meter in its center bar. Tap it to **Stop and send**, or slide inward to choose **Stop and send**, **Stop and copy** (copies the transcript to your clipboard), or **Cancel**. Turn the handle off anytime in **Settings → Floating button** or from its notification.

To compare voices, open **Settings → Voices & Story Engine** or **My radio voice** in a family chat. Tap **Voice**, search by name or description and tap Play beside a voice. Listening keeps your current choice. Tap a name to select it, then save.

## Family contacts and messages

1. Sign in to your RykerSoft account. In **Settings → Family**, create a household or join with a one-time invitation. Confirm your relationship with each person. Everyone in a group must be connected to one another.
2. Edit a member’s **Nicknames / aliases**. Put your preferred name first and separate alternatives with commas. The names are saved on your phone. An assistant can receive the matching name when you refer to someone in a request.
3. To bring someone into an existing conversation, choose **+ → Add family members** or say “Add Sam to this chat.” In a Family chat, use the add-person button. Check the audience and the entire text before tapping **Share and continue**. The shared room receives a copy of that text. Files, interactive controls and future private replies remain separate. Choose **Settings → Assistant Defaults → Thread invitations** to allow people and AI contacts, AI contacts only (the default), or always ask. Save the setting.
4. Try “Ask my son what he wants for his birthday.” Check the sender, names and full question. You can edit it, ask your contact to rewrite it or choose **Don’t send**. Tap **Send** or, when offered, say **confirm send** as your next turn in the same chat within two minutes. A simple “yes” cannot send a message. Edited and rewritten drafts require a tap.
5. For a recurring message, try “Remind Sam to do homework every day at 5 PM.” Check the time zone and wording. Choose **Schedule daily** or say **confirm daily reminder** when offered. **Confirm reminder** is for a one-time reminder. Stop future occurrences from the card or **Settings → Family → Outgoing reminders**. The sending phone needs connectivity. Delivery may be late.
6. Recipients can read, play and answer a message from your AI contact without adding it to their own roster. The contact’s name and your name appear together. Recipients have no access to your private chat, credentials or tools.
7. Open your original message card to see up to four later messages from recipients in that room. These may include other topics. **Get a private report** sends your original message and those updates to the contact’s model for a summary. **Draft a follow-up** lets you review the quoted text and request a reply. Each outgoing follow-up needs approval.

Tap the speaker in a family chat to hear new replies while that conversation is open. This starts muted and is saved separately for each conversation on this phone. Open **Conversation options → My radio voice** to choose how others hear you. Story Engine playback sends the message text to the connected studio.

## Workshop

Tap the Workshop action on a completion message to expand the matching task. Use **Request changes** on the latest delivery to continue the original project. If the original run has changed unexpectedly, Index stops the revision so you can review it.

Choose **Cancel task** to request a stop. Wait for confirmation before assuming the work has stopped. Use **Close and archive** on a finished or cancelled item to hide it on this device. Find it again under **Archived** and choose **Restore task**. An unconfirmed launch must be reconciled from the original chat before it can be stopped.

In a private chat, ask a contact to make something. For example, attach a PDF and ask “Turn this into a video.” Include the details and files for this request. Open **Workshop → Needs you** to answer a question, **Working** to check progress or **Finished** to open files and request changes. Choose **Check for updates** if you miss a notification.

Household owners can select a member in **Settings → Administration** to set limits, file permissions and review requirements. Automatic starts require a paired computer. Download the [optional worker and setup guide](https://github.com/rykergrey/RykerSoft-APKs/releases/tag/indexassistant-v1.79.0) and read workshop-engine.md before enabling access. Use a separate restricted environment for each member. Personal developer connections and alerts remain in **Settings → T3 Code**.

## Alerts and callbacks

- In **Settings → Alerts & Notifications**, expand a contact and choose **As scheduled**, **Notification**, **Read aloud** or **Call me** for calendar alerts, alarms and reminders. For voice delivery, choose the title, time and title, or full message. Previews may appear on the lock screen.
- Open **Calendar → Alerts** to review upcoming alerts and scheduling warnings. On an incoming call, choose **In 5 min** or **In 10 min** to schedule a callback while keeping the original appointment. Android may show a notification instead of a full-screen call.
- Try “Can you buzz me in twenty minutes?” Give one clear duration when Index asks for clarification.

## Calendar & To-Do

- Open the **Calendar** tab for a unified Calendar meets To-Do list in List View (**No Date**, **Overdue**, chronological months, **Completed**) or 7-column Month View.
- **Calendar events** (meetings, appointments, birthdays, holidays) come and go on their upcoming schedule without requiring checkoffs or appearing in Overdue. **Reminders and tasks** stay in Overdue until you check them off.
- Connect one or more Google accounts (such as Personal and Work) under **Settings → Google & Calendars** for two-way Google Calendar and Google Tasks sync, RSVP controls, and near real-time updates.
- Use **COMPLETE ALL** on Overdue or No Date, tap the multi-select icon, or ask your assistant to bulk-complete reminders—with 1-tap **Undo** in the sliding header banner.
- Control phone alerts independently under **Settings → Calendar & Reminders** (master phone alert switch and per-calendar toggles stay local to this phone).

## 2-Way Push-to-Talk Radio

- Tap the radio icon on any contact card or chat header to open a live 1-on-1 or group 2-way radio channel.
- Press and hold **Hold to Talk** (or hardware **Volume Down**) to transmit, then release to send.
- Tap **Patch in** to add a colleague live, or **Thread** to view the conversation while keeping the radio docked at the top.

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
