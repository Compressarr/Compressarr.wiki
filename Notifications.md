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
other channel never includes it.

## What's next

Continue to **[History Page](History-Page)** to see your compression stats build up over time.
