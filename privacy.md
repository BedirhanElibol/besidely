---
lang: en
layout: default
title: Besidely Privacy Policy
permalink: /privacy/
---

[Türkçe](../gizlilik/)

# Besidely Privacy Policy

Last updated: 20 December 2026

Besidely is an app that helps you start tasks in small steps, park worries until later, and work alongside others in quiet rooms. Most of what you write in Besidely never leaves your phone. This policy explains the few things that do leave it, why, where they go, and how you control them.

## 1. Who is responsible (data controller)

Besidely (independent developer, Türkiye)  
Email: besidely.destek@gmail.com

If we appoint a data protection contact or an EU representative, their details will be listed here.

## 2. What stays on your phone

The following data is stored only on your device. We do not receive it and cannot see it:

- your name (if you enter one)
- your tasks, steps and routines
- your journal of wins
- your parked worries and anything you write about them
- your evening notes ("close the day")
- your check-ins: energy (1 to 5), worry level and feeling words
- your settings, reminders and Relax preferences
- the Sunday letter text once it is on your phone

Reminders are local notifications scheduled on your phone. The Home Screen widget and Live Activity read data on your phone only.

Voice input (optional, when you dictate a list): your phone turns speech into text on the device when it can; otherwise the phone's speech recognition service does it (Apple on iPhone, Google on Android) under that company's privacy terms. The audio is not saved, and Besidely does not send it anywhere.

You can export all of this as a file (Me → Privacy and data → "Export my data"), restore it from such a file, or delete it (see section 9). If you delete the app without exporting, this data is gone; we have no copy.

## 3. What we process, and why

### 3.1 Anonymous account

When the app first needs our server (AI helper, Together rooms, Plus check), it creates an anonymous account with Supabase. There is no email, password or phone number. The account is a random user ID and a session token, stored in your phone's secure storage (Keychain on iPhone, Keystore on Android).

Purpose: to let the AI helper count usage, let you join rooms, and link a Plus subscription to you.

**Optional Sign in with Apple (iPhone only).** If you choose "Sign in with Apple", the same anonymous account is linked to your Apple identity, so it can be found again on a new phone. We ask Apple for no name and no email; Supabase stores only Apple's account identifier for this app. Your tasks, notes and journal are still not sent.

**Backup files.** "Export my data" and the backup reminder use your phone's share sheet. Where the file goes (for example iCloud Drive) is your choice; it does not go to us.

### 3.2 AI helper (only if you turn it on)

The AI helper is off until you say yes ("Use AI helper"). The Sunday letter needs a second, separate yes. When they are on:

- **Splitting a task into steps:** we send the text you ask Nilo to split (up to 1,500 characters), your energy level (1 to 5) and the app language.
- **Sunday letter:** we send the titles of this week's wins (up to 20), up to 14 energy and worry levels, and the app language. Your name is not sent.
- **Hard message helper:** we send the text of the message you find hard to answer (up to 1,500 characters) and the app language. Before sending, names, email addresses and numbers are hidden on your phone, and you see the exact text that goes out.

Never sent: your name, any diagnosis (Besidely never asks), your parked worries, your evening notes and your check-in feeling words.

Path: your phone → our server in the EU (Supabase Edge Functions) → Anthropic (Claude models) in the USA → the answer comes back to your phone.

Our server does not store or log what you wrote. It stores only usage counters (how many requests per day or week, and how many free uses you have used) so it can apply limits. Errors are logged with an error type and status only, never content.

If your text contains words about self-harm, it is not sent to the AI at all (checked on your phone and again on our server). The app shows the help screen with crisis lines instead.

You can turn either switch off at any time in Me → Privacy and data. From then on nothing is sent; Nilo splits tasks on your phone and shows a built-in letter.

### 3.3 Together rooms

Rooms use Supabase Realtime. While you are in a room screen, other people in the same room see:

- a pseudonym made of random words (sent as word numbers, not text)
- a preset status (for example "focusing") and the round category
- whether you tapped "I finished something" in the current round
- cheers, which are preset reactions

There is no free text, no chat, no camera and no microphone. This live state is not stored in a database; it disappears when you leave. If you report someone, we store the report (your anonymous user ID, their anonymous user ID, the pseudonym, the room and a preset reason) so we can review abuse.

If the room service is not available, the app runs the room in solo mode and shows nobody. We never show sample people.

### 3.4 Besidely Plus (subscriptions)

Purchases are handled by Apple on iPhone and by Google Play on Android. We use RevenueCat to read whether you have an active Plus subscription. RevenueCat receives your anonymous user ID and the store's purchase data (product, dates, status, country/currency). We do not receive your card details or your Apple ID or Google account email.

Our server asks RevenueCat whether you have Plus and caches the yes/no answer for 10 minutes.

### 3.5 Anonymous usage data and crash reports

These two services are not connected in the current release, so no usage data or crash reports are sent. If they are connected later, only with your consent and within these limits, Besidely sends:

- **Usage events (PostHog, EU cloud):** a fixed list of events such as "app opened", "check-in done", "relax tool used" or "paywall viewed", with only allow-listed values (for example which relax tool, which plan). The only identifier is a random install ID, not your account. No text you wrote, no name, no energy, worry or feeling values, no screen recording, no automatic tap capture, no location lookup (GeoIP off).
- **Crash reports (Sentry):** technical error data (error type, stack trace, device and OS model, app version, screen names). Screenshots, view hierarchy, user data and typed text are switched off, and quoted text in error messages is blanked.

Both are sent only with your consent (opt-in). They are off until you say yes, either to a one-time question on Today (shown once, after your first finished step) or with "Share anonymous usage data" in Me → Privacy and data; before that, neither service is started. You can withdraw your consent any time with the same switch in Me; turning it off stops both at once.

## 4. Legal basis

**Under KVKK (Türkiye, Law No. 6698):**

- Text you send to the AI helper and the Sunday letter data can reveal information about your health (for example ADHD, anxiety, energy and worry levels). This is special-category personal data (KVKK art. 6). We process it only with your **explicit consent** (açık rıza), given separately for the AI helper and for the Sunday letter. You can withdraw it at any time with the switches in Me → Privacy and data.
- Sending this data abroad (to Anthropic in the USA) is also based on your explicit consent (KVKK art. 9).
- Anonymous account, rooms and subscription checks: necessary to perform the service you asked for (art. 5/2-c) and our legitimate interest in preventing abuse (art. 5/2-f).
- Usage data and crash reports: your explicit consent (art. 5/1 and, because app usage in an ADHD and anxiety app can reveal health information, art. 6), withdrawable any time in Me.

**Under GDPR (EU/EEA) and UK GDPR:**

- AI helper and Sunday letter: your explicit consent (Art. 6(1)(a) and Art. 9(2)(a)).
- Anonymous account, rooms and subscription checks: performance of a contract (Art. 6(1)(b)).
- Abuse reports in rooms: legitimate interest in a safe service (Art. 6(1)(f)).
- Usage data and crash reports: your explicit consent (Art. 6(1)(a) and Art. 9(2)(a); for storing and reading the install ID on your device, ePrivacy Directive Art. 5(3) and German TDDDG §25), withdrawable any time in Me.

## 5. Who processes data for us (processors)

| Service | What for | Where |
|---|---|---|
| Supabase | anonymous account, AI request routing and usage counters, rooms (Realtime), abuse reports | EU region (Frankfurt, eu-central-1) |
| Anthropic (Claude API) | writing the task steps, the Sunday letter and hard-message drafts | USA |
| RevenueCat | checking Plus subscriptions | USA |
| Apple | payments, subscriptions, App Store, push of local notifications (iPhone) | worldwide |
| Google | payments, subscriptions, Google Play (Android) | worldwide |
| PostHog (EU cloud) | anonymous usage events (only with consent; not connected now) | EU (Germany) |
| Sentry | crash reports (only with consent; not connected now) | EU or USA (to be stated if connected) |

Anthropic does not use data sent through its commercial API to train its models. Anthropic keeps API inputs and outputs for a limited time for safety and abuse monitoring and then deletes them.

We share data only with providers that protect it to the same standard as this policy. The processors' standard data processing terms apply.

## 6. International transfers

The AI helper sends data to Anthropic in the USA, and RevenueCat (and, if used, Sentry) are based in the USA. For transfers from the EU/EEA we rely on the EU-US Data Privacy Framework where the recipient is certified, or on Standard Contractual Clauses. For transfers from Türkiye we rely on your explicit consent for the AI helper and on the safeguards in KVKK art. 9 for the other services.

## 7. How long we keep data

- **On your phone:** until you delete it in the app or delete the app.
- **Anonymous account and usage counters:** until you delete your account in the app.
- **Plus status cache:** 10 minutes per check; deleted with your account.
- **AI text:** not stored by us. Anthropic: see section 5.
- **Room presence and cheers:** only while you are in the room; not stored.
- **Abuse reports:** until reviewed and at most 12 months; deleted with your account (both reports you made and reports about you).
- **Subscription records at Apple, Google and RevenueCat:** as long as they need them for billing, tax and legal duties.
- **Usage events and crash reports:** not collected in this release; if they are turned on in a later release, kept at most 90 days.

## 8. Children

Besidely is not meant for children. You must be at least 16 to use it. If you are under 18 in Türkiye, or under the age of digital consent in your EU country, please use the AI helper only with your parent's or guardian's consent. If we learn that a child under 16 used our server features, we will delete the related server data.

## 9. Your rights and how to use them in the app

You have the right to know whether we process your data, to get a copy, to correct it, to have it deleted, to restrict or object to processing, to data portability, to withdraw consent at any time, and to complain to a supervisory authority (in Türkiye the KVKK Authority, kvkk.gov.tr; in the EU your local data protection authority). KVKK art. 11 rights apply in full.

Most of this you can do yourself, right away, in the app:

- **Copy / portability:** Me → Privacy and data → "Export my data" shares everything on your phone as one JSON file.
- **Restore:** Me → Privacy and data → "Restore from backup" reads such a file back.
- **Delete:** Me → Privacy and data → "Delete my data and account" deletes your anonymous account and its server data (usage counters, Plus cache, reports) and then everything on your phone.
- **Withdraw consent:** turn off "Use AI helper", "Let AI write the Sunday letter", or "Share anonymous usage data" in Me → Privacy and data.
- **See what the AI sees:** Me → Privacy and data → "What does Nilo see?"
- **Subscriptions:** on iPhone, cancel in your Apple ID settings (Settings → your name → Subscriptions); on Android, in Google Play (Payments & subscriptions → Subscriptions). Deleting your account does not cancel a store subscription.

For anything else, write to besidely.destek@gmail.com. We answer within 30 days at the latest. Because the account is anonymous, we may ask you a few questions so we can find your data. Most requests (copy, delete) you can do yourself in the app right away.

## 10. Not medical advice, and crisis help

Besidely is a wellness and self-help tool. It does not diagnose, treat or cure any condition and is not a replacement for professional care. Nilo's suggestions and letters are written by an AI and can be wrong.

If you are in danger or thinking about harming yourself, call your local emergency number (112 in Türkiye and the EU) now, or open the help screen in the app (Me → "I need help now") for crisis lines in your region. Besidely is not monitored by people and cannot send help.

## 11. Security

Your session token is kept in the phone's secure storage. Our server keys (Anthropic, RevenueCat) live only on the server, never in the app. Database access is limited by row-level security. Connections use TLS.

## 12. Changes

If we change this policy, we will update the date above and, for important changes, tell you in the app before they take effect.

## 13. Contact

Besidely · besidely.destek@gmail.com
