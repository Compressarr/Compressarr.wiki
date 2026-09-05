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

- **Generic Webhook** — a general-purpose option for anything not listed by name below. Also
  fully covers **Zapier**, **Make**, **n8n**, **Node-RED**, and **Home Assistant** automations,
  since all of those just need a URL to receive a POST request.
- **Discord** — in Discord, go to a channel's **Edit Channel → Integrations → Webhooks**, create
  one, and paste its URL in.
- **Slack** — create an **Incoming Webhook** for your workspace at
  [api.slack.com/apps](https://api.slack.com/apps) and paste its URL in.
- **Telegram** — message **@BotFather** on Telegram to create a bot and get a Bot Token. For the
  Chat ID, message **@userinfobot** to find your own.
- **Pushover** — create an Application at
  [pushover.net/apps/build](https://pushover.net/apps/build) for the token, and find your User Key
  on your Pushover dashboard.
- **ntfy** — works immediately with the free public `ntfy.sh` server; just make up a Topic name
  (pick something unique — anyone who knows your topic name can see your notifications too). If
  you run your own private ntfy server, change the Server URL to point at it instead.
- **Gotify** — a self-hosted push server (there's no public Gotify service, so this always points
  at a server you run yourself). Create an Application inside Gotify's own web interface to get
  the token.
- **Notifiarr** — built specifically for the Sonarr/Radarr-style ecosystem, and relays into
  whichever Discord channel your Notifiarr setup is configured for. Find your API key on your
  Notifiarr account page, and your Discord Channel ID by turning on Developer Mode in Discord and
  right-clicking the channel.
- **IFTTT** — create an applet with a "Receive a web request" trigger, then find your Webhooks Key
  at [ifttt.com/maker_webhooks](https://ifttt.com/maker_webhooks) under Documentation.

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
