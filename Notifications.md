# Notifications

Compressarr can let you know when a run finishes — on your desktop, your phone, in Discord or
Slack, or through almost any other service you already use. Everything here is optional and off
by default; turn on only what you actually want.

All of this is set up from the **Notifications** page in the sidebar.

![The Notifications page, showing every available service and its fields](images/notifications-all-services.png)

## Desktop Toast Notifications

The simplest option: a small Windows notification pop-up when a run finishes, which opens the
report if you click it. Turn it on with the single checkbox at the top of the page. It's off by
default because it only makes sense on a desktop machine you're sitting at — not much use if
Compressarr is running on a headless server somewhere.

## Notification Channels

Everything else works the same way, regardless of which service you pick:

1. Choose a service from the **Select Service** dropdown and click **Add Channel**.
2. Fill in its fields. Every field has a **?** bubble next to it explaining exactly what it needs
   and, where relevant, where to find it (an example is shown as faint placeholder text too).
3. Click **Test** to send a real test message using whatever you've typed in — even before saving,
   so you can confirm it works before committing to it.
4. Click **Save**.

You can add as many channels as you like, including more than one of the same type (say, two
different Discord servers). Each channel also has its own **Trigger** setting — Always, On error
or warning, or Never (kept configured but temporarily disabled) — and a **Name** field so you can
tell similar channels apart.

## Daily/Weekly Digests

Separate from Trigger above, every channel — and the desktop toast — can also send a periodic
summary instead of, or alongside, a message after every single run. It reads something like:

> *Compressed 12 files, reducing original size from 45.3 GB to 21.1 GB, saving 53.4% of original
> size.*

Right on each channel's own row, under its Trigger/Name:

- **Daily** / **Weekly** — independent checkboxes. Turn on one, both, or neither.
- **at (time)** — what local time each one fires. Daily and Weekly each have their own time.
- **on (day)** — which day of the week Weekly fires.
- **Test** — sends a real digest right now, using today's actual numbers rather than a canned
  message, once for each digest type currently checked (both, if both are checked) — this bypasses
  the schedule entirely, so you don't have to wait to see what it'll look like.
- **Save** — same as the channel's own Save button above.
- **Clear** — unchecks both Daily and Weekly without saving, if you want to back out.

Want digest-only notifications from a channel, with no per-run pings at all? Set its **Trigger**
to **Never** and turn on Daily and/or Weekly — the two are completely independent, so any
combination works.

## The services, and where to get what they need

Each service needs something different set up on its own side first (a webhook URL, a bot
token, an API key). See **[Configuring Notifications](Configuring-Notifications)** for a full
step-by-step walkthrough for every service — Discord, Generic Webhook (which also covers
Zapier, Make, n8n, Node-RED, and Home Assistant), Gotify, IFTTT, Notifiarr, ntfy, Pushover,
Slack, and Telegram.

## What information actually gets sent

Every channel receives the same small amount of information: the run number, a short summary like
*"12 file(s) processed, 4.2 GB saved,"* and whether it succeeded, had a warning, or had an error.
**No filenames, show/movie titles, or folder paths are ever included.**

The one exception is the **Generic Webhook** and **IFTTT** channels specifically, which also
include the local file path to that run's HTML report — worth knowing if you're pointing one of
those two at a third-party service, since that path leaves your computer as plain text. Every
other channel never includes it. A digest isn't tied to any single run, so it never includes a
report path either, regardless of channel type.

## What's next

Continue to **[History Page](History-Page)** to see your compression stats build up over time.
