# Configuring Notifications

This page walks through setting up each notification service step by step, both on the
service's own side and in Compressarr. For an overview of the Notifications page itself
(desktop toast, Trigger settings, what data gets sent), see **[Notifications](Notifications)**.

Every channel below is added the same way in Compressarr once you have what it needs:

1. Go to the **Notifications** page in the sidebar.
2. Under **Notification Channels**, click **Add Channel**.
3. Pick the service from the type dropdown.
4. Fill in its fields (covered per-service below).
5. Set the **Trigger** — Always, Only on error or warning, or Never.
6. Click **Test** to send a real message right now, using whatever's currently typed in —
   it doesn't need to be saved first.
7. Click **Save**.

The services are listed alphabetically below.

## Discord

1. In Discord, open the channel you want notifications posted to.
2. Click the gear icon (**Edit Channel**), go to **Integrations → Webhooks**.
3. Click **New Webhook** (or **Create Webhook**), give it a name if you like.
4. Click **Copy Webhook URL**.
5. In Compressarr, add a **Discord** channel and paste the URL into **Webhook URL**.

That's the only field needed. Messages appear as a color-coded embed (green/yellow/red
depending on outcome) with a run summary.

## Generic Webhook

Use this for anything not listed by name below — it also fully covers **Zapier**, **Make**,
**n8n**, **Node-RED**, and **Home Assistant** automations, since all of those just need a URL
to receive a POST request with a JSON body.

1. In whatever tool you're pointing this at, create a webhook/trigger and get its URL (for
   Zapier: a "Webhooks by Zapier" trigger step; for Home Assistant: a `webhook` automation
   trigger; for n8n/Node-RED: a Webhook node).
2. In Compressarr, add a **Generic Webhook** channel.
3. **URL**: paste the destination URL.
4. **HTTP Method**: POST, PUT, or PATCH — most services expect POST, leave it as that unless
   you know otherwise.
5. **Custom Headers** (optional): one per line as `Name: Value` — e.g. an `Authorization`
   header some services require, such as `Authorization: Bearer your-token-here`.

Unlike every other channel, Generic Webhook's payload also includes the link to that run's
report (your computer's name and the run's number) — worth knowing if the destination is a
third-party service, since that address leaves your computer as plain text.

## Gotify

Gotify has no public hosted service — this always points at a server you run yourself.

1. Open your Gotify server's web UI and log in.
2. Go to the **Apps** tab and create a new Application (any name).
3. Copy the token it generates.
4. In Compressarr, add a **Gotify** channel.
5. **Server URL**: your Gotify server's base URL (e.g. `https://gotify.example.com`).
6. **Application Token**: the token from step 3.

## IFTTT

1. Go to [ifttt.com](https://ifttt.com) and create a new Applet.
2. For the trigger ("If This"), search for and choose **Webhooks → Receive a web request**.
3. Give the event a name (anything — you'll reuse this exact name in Compressarr).
4. Choose whatever action ("Then That") you want the applet to perform.
5. Go to [ifttt.com/maker_webhooks](https://ifttt.com/maker_webhooks) and click
   **Documentation** — your personal key is the string after `/use/` in the URL shown there.
6. In Compressarr, add an **IFTTT** channel.
7. **Event Name**: the exact event name from step 3.
8. **Webhooks Key**: the key from step 5.

Like Generic Webhook, IFTTT's payload includes the link to the report as one
of the `value1`/`value2`/`value3` fields IFTTT reads.

## Notifiarr

Built specifically for the Sonarr/Radarr-style ecosystem — relays into whichever Discord
channel your Notifiarr setup is configured for.

1. Log in to your Notifiarr account and go to **My Account → API Key** to find your key.
2. In Discord, enable **Developer Mode** (User Settings → Advanced → Developer Mode).
3. Right-click the Discord channel you want notified and select **Copy Channel ID**.
4. Make sure that channel is allowed in your Notifiarr Discord integration's Passthrough
   settings.
5. In Compressarr, add a **Notifiarr** channel.
6. **Notifiarr API Key**: the key from step 1.
7. **Discord Channel ID**: the ID from step 3.

## ntfy

Works immediately with the free public `ntfy.sh` server — no account needed.

1. Pick a Topic name — anything works, but make it unique and hard to guess, since anyone who
   knows your topic name can subscribe to your notifications too (e.g.
   `compressarr-yourname-a1b2c3`, not just `compressarr`).
2. (Optional) install the ntfy app on your phone and subscribe to that same topic name to get
   push notifications there.
3. In Compressarr, add an **ntfy** channel.
4. **Server URL**: leave as `https://ntfy.sh` unless you're self-hosting ntfy, in which case
   point this at your own server instead.
5. **Topic**: the name from step 1.
6. **Access Token** (optional): only needed if your topic is access-controlled; leave blank
   for a public topic on a public server.

## Pushover

1. Go to [pushover.net/apps/build](https://pushover.net/apps/build) and create a new
   Application (any name/icon).
2. Copy the **API Token/Key** it generates.
3. Find your personal **User Key** on your main Pushover dashboard.
4. In Compressarr, add a **Pushover** channel.
5. **Application API Token**: the token from step 2.
6. **User Key**: your key from step 3.

You'll also need the Pushover app installed and logged in on your phone/desktop to actually
receive the notifications.

## Slack

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App**.
2. Choose **From scratch**, give it a name (e.g. "Compressarr"), and pick your workspace.
3. In the left sidebar of your new app's settings, click **Incoming Webhooks**.
4. Toggle **Activate Incoming Webhooks** to **On**.
5. Scroll down and click **Add New Webhook to Workspace**.
6. Pick the channel you want notifications posted into, then click **Allow**.
7. Slack shows you a webhook URL (looks like
   `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`) — copy it.
   Treat it like a password; anyone with that URL can post to your channel.
8. In Compressarr, add a **Slack** channel and paste the URL into **Webhook URL**.

That's the only field needed. Messages appear as bold text with an emoji (✅/⚠️/🔴 depending
on outcome) plus a one-line summary of files processed, space saved, and duration.

## Telegram

1. Open Telegram and message **@BotFather**.
2. Send `/newbot` and follow its prompts (choose a name and a username ending in `bot`).
3. BotFather replies with a **Bot Token** — copy it.
4. Message **@userinfobot** to find your own numeric **Chat ID** (or, for a group/channel,
   add your new bot to it and check your bot's `getUpdates` API response for the chat ID).
5. Start a conversation with your new bot (send it any message) — Telegram bots can't message
   you first until you've messaged them at least once.
6. In Compressarr, add a **Telegram** channel.
7. **Bot Token**: the token from step 3.
8. **Chat ID**: the ID from step 4.

## What's next

Back to **[Notifications](Notifications)** for what data gets sent and how Triggers work, or
continue to **[History Page](History-Page)** to see your compression stats build up over time.
