---
title: Privacy policy
permalink: /privacy/
---

# Ner privacy policy

Effective date: 20 December 2026. Last updated: 24 December 2026.

Ner is a daily Bible quiz game for Android. This policy explains what information the app collects, why, who helps us handle it, and how to delete it. We've tried to keep it short and plain.

**Who we are.** Ner is made by Moses Saruni Sampao, a sole trader based in Kenya, at South C, Nairobi 00100, Kenya. In this policy "we" and "us" mean Moses Saruni Sampao, the controller of your information. Contact: [ner@2ende.com](mailto:ner@2ende.com).

## The short version

- You can play without an account, a name or an email address.
- We collect what the game needs to run: a random player ID, your answers and how long each took, your scores, streak and progress, your time zone, and the 3-letter initials and avatar you pick.
- We don't show ads, sell your data, or track you across other apps.
- Players under 13 play in **Young Player mode**, which collects only what the game needs to run: no analytics, no server push notifications and no sign-in.
- You can delete your account and data at any time, in the app or by email.

## What we collect

### When you play

| What | Why |
| --- | --- |
| A random **player ID** created by Firebase Authentication the first time you open the app | To keep your scores, streak and progress together |
| Whether you are **under 13** (a yes/no answer worked out from the birth year you enter once) | To turn on Young Player mode. We keep only the yes/no, **never your birth year** |
| Your device's **time zone** (for example "America/Chicago") | So the daily Stage unlocks at your midnight and results are counted for the right day |
| Your **answers and how long each took**, your scores, streak, XP, streak freezes and Quest progress | To score the game fairly on our server and show your progress |
| The **3-letter initials** and **preset avatar** you choose | To show you on group boards. No real names |
| The **time** you choose for your daily reminder | To remember your setting. The reminder itself is created on your phone |
| **Groups** you create or join, and a group's name if you create one | To run group boards |
| **Question reports** (a reason picked from a list) | To fix questions |
| The app version and basic request details (time, address of your device on the internet (IP address), which screen's data was asked for) | To run the service, stop abuse and fix problems. See "How long we keep it" |

We never ask for your name, email, phone number, photo, contacts or location. Ner has no chat and no free-text messages.

### If you sign in with Google (13 and over only)

Signing in is optional and lets you keep your progress on a new phone. Google shares your **name, email address and profile picture** with Firebase Authentication, which stores them with your player ID. Our own game database does not store your name, email or picture, and other players never see them.

### If you subscribe to Ner Premium

Google Play handles the payment; we never see your card or bank details. RevenueCat, our subscription service, receives your player ID and your purchase details from Google Play (which product, when it started and renews, and whether it's active), so we can unlock Premium.

### Crash reports

When the app crashes or hits an error, it sends a report to Sentry: what went wrong, the app version, the phone model and Android version. We've turned off the sending of personal data such as IP addresses. Reports from 13+ players include their player ID so we can find related errors; **reports from young players carry no player ID**.

### Analytics (13 and over, only if you agree)

The app asks every player aged 13 and over, once, whether they're happy to share usage data. **Only if you say yes**, the app sends usage events to PostHog, such as "Stage started", "Stage finished" or "paywall shown", with your player ID, app version and phone type. This tells us which parts of Ner work and which don't. We don't use it for advertising, don't record your screen, and have turned off PostHog's location lookup, so it doesn't work out where you are. You can change your mind at any time in Settings. **Young players are never asked, and their apps never contact PostHog.**

### Push notifications (13 and over only)

If you're 13 or over and allow notifications for group and duel alerts, your phone gives the app a push token, which we store and send through the Expo push service (and Google's Firebase Cloud Messaging) to deliver those alerts. We send at most 2 a day. You can turn them off in your phone's settings. Young players never get notifications from our server; their daily reminder is created on the phone.

## Young Player mode (under 13)

If the birth year entered on first launch shows the player is under 13, Ner turns on Young Player mode. In this mode:

- The app uses only an anonymous player ID. It never links a Google or other account.
- We collect only what the game needs to run: the player ID, the under-13 flag, time zone, chosen initials and avatar, answers and how long each took, scores, streak, XP, streak freezes and Quest progress, reminder time, groups and question reports.
- No analytics (PostHog), no server push notifications, and no third-party service that collects data for its own purposes. Our subscription service, RevenueCat, starts only if a grown-up passes the grown-up check to buy Premium.
- If they join a group (only possible with an invite code), the group's members see their 3-letter initials, avatar and scores, as for every player.
- Crash reports carry no player ID.
- Subscribing, sharing and any link out of the app sit behind a grown-up check.
- We never collect a name, email, birth date, photo or location.

Until the birth year has been answered, we treat the player as a young player.

Parents and guardians can delete a young player's data at any time from the app's settings, or by emailing [ner@2ende.com](mailto:ner@2ende.com) (see [Delete your account](../delete-account/)). Parents can also ask us what we hold about their child.

## Why we use your information (legal bases)

If you're in the UK, the European Economic Area or another place with similar laws:

- **To provide the game** (scores, progress, groups, reminders, sign-in, Premium): because it's needed to provide the service you asked for (contract).
- **Crash reports, security and abuse prevention:** our legitimate interest in keeping Ner working and safe.
- **Analytics (13+):** your consent, which you can withdraw at any time in Settings.

## Who helps us run Ner

We use these service providers. They process data only to provide their service to us.

| Provider | What it does | Where |
| --- | --- | --- |
| Google Firebase Authentication | Player ID and optional Google sign-in | Google's global data centres |
| Fly.io | Runs our game server | United States (Virginia) |
| Neon | Hosts our database | United States (Amazon Web Services, Virginia) |
| Sentry | Crash and error reports | United States |
| PostHog | Usage analytics, 13+ players who agree only | United States |
| RevenueCat | Subscription status | United States |
| Expo | Push notification delivery, 13+ only | United States |
| Google Play | App delivery and subscription billing | Google's own privacy policy applies |

We don't sell your information or share it for advertising. We may disclose information if the law requires it.

**International transfers.** Our servers are in the United States. If you're outside the US, your information is transferred there. Where the law requires it, these transfers are protected by the European Commission's Standard Contractual Clauses (and, for the UK, the UK International Data Transfer Addendum) in each provider's data processing terms, or by the provider's certification under the EU-US Data Privacy Framework and its UK and Swiss extensions.

## How long we keep it

- **Your account and game data:** while you have an account. When you ask us to delete it, in the app or by email, everything is deleted within 30 days, backups included.
- **Crash reports (Sentry):** up to 90 days.
- **Server request logs:** up to 30 days.
- **Analytics events (PostHog):** up to 12 months, then deleted. Deleting your account deletes your analytics data too.
- **Anonymous totals**, such as how many players got a question right, are kept because they can't identify you.

## Your choices and rights

- **Delete your account** at any time: in the app (Settings → Delete account) or by email. See [Delete your account](../delete-account/).
- **Notifications:** turn them off in your phone's settings.
- **Access, correct, export or object:** email [ner@2ende.com](mailto:ner@2ende.com). We reply within 30 days.
- **Complain:** you can complain to your local data protection authority, for example the Office of the Data Protection Commissioner in Kenya, the ICO in the UK, or the authority in your EU country.

## Security

Everything between the app and our servers is encrypted (HTTPS). Every request is checked with a sign-in token. Our server logs never record sign-in tokens, emails or the text of your answers.

## Changes

If we change this policy in a way that matters, we'll update the date at the top and tell you in the app before the change applies.

## Contact

[ner@2ende.com](mailto:ner@2ende.com)
