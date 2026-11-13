# Notifications

Compressarr can let you know when a run finishes — on your desktop, your phone, in Discord or
Slack, or through almost any other service you already use. Everything here is optional and off
by default; turn on only what you actually want.

All of this is set up from the **Notifications** page in the sidebar.

![The Notifications page, showing every available service and its fields](images/notifications-all-services.png)

## Desktop Toast Notifications

The simplest option: a small Windows notification pop-up when a run finishes, which opens the
report if you click it. Turn it on with the single toggle at the top of the page. It's off by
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

- **Daily** / **Weekly** — independent toggles. Turn on one, both, or neither.
- **at (time)** — what local time each one fires. Daily and Weekly each have their own time.
- **on (day)** — which day of the week Weekly fires.
- **Test** — sends a real digest right now, using today's actual numbers rather than a canned
  message, once for each digest type currently checked (both, if both are checked) — this bypasses
  the schedule entirely, so you don't have to wait to see what it'll look like.
- **Save** — same as the channel's own Save button above.
- **Clear** — turns off both Daily and Weekly without saving, if you want to back out.

Want digest-only notifications from a channel, with no per-run pings at all? Set its **Trigger**
to **Never** and turn on Daily and/or Weekly — the two are completely independent, so any
combination works.

## Message Format

By default, every notification reads something plain like *"12 file(s) processed, 4.2 GB saved."*
The **Message Format** card lets you change that wording — it controls the Title/message text sent
to Discord, Slack, Telegram, Pushover, ntfy, Gotify, and Notifiarr (it doesn't change the desktop
toast, or the Generic Webhook's raw JSON payload — though the same rendered text does also flow
into IFTTT's `value1`/`value2` fields and the Generic Webhook's own `title`/`message` fields,
alongside their other structured data).

Pick a **Style** from the dropdown:

- **Minimal** — `12 file(s), 24.1 GB saved.`
- **Standard** (the original default wording) — `12 file(s) processed, 24.1 GB saved (53.4%) in
  42 min.`
- **Detailed** — three lines: file count and duration, before/after size, and error/warning counts.
- **Custom** — write your own Title and Body text using `{token}` placeholders (see the table
  below). A typo in a token name is left as literal text rather than breaking the message, so it's
  safe to experiment.

Whichever style you pick, a live **Preview** right on the page shows exactly what the message will
look like, filled in with your real numbers, so you don't have to wait for an actual run (or use
Test) to see it.

Every built-in style and Custom template draw from the same set of tokens:

| Token | Value |
|---|---|
| `{run_number}` | The sequential run number |
| `{files}` | Files processed this run |
| `{movie_count}` / `{video_count}` / `{tv_count}` | How many of those files were movies / videos (a Videos lane's files) / TV episodes (they add up to `{files}`) |
| `{avg_fps}` | A rough average encoding speed for the run, in frames per second (HandBrake's and ffmpeg's own running averages, combined). Left out when no file gave a reading, such as a run of passed-through files |
| `{saved_gb}` / `{saved_pct}` | Space saved, in GB / as a percent |
| `{before_gb}` / `{after_gb}` | Total size before/after, in GB |
| `{duration}` | How long the run took |
| `{outcome}` | Success / Warning / Error |
| `{error_count}` / `{warning_count}` | Counts for this run |
| `{retries_succeeded}` | Files recovered via automatic retry this run |
| `{report_path}` | The web address of this run's report (this computer's name, the web port and the run's number), which opens from any device that can reach this machine |
| `{today_files}` / `{today_saved_gb}` | Rollup for today so far |
| `{month_files}` / `{month_saved_gb}` | Rollup for this calendar month so far |
| `{year_files}` / `{year_saved_gb}` | Rollup for this calendar year so far |
| `{file_list}` | This run's filenames, one per line |
| `{machine}` | The machine name (see below), or nothing when it isn't turned on |
| `{error}` | What went wrong this run, in a few words, such as `Error 102: File move failure` (a count is added when it happened more than once, and "+N more" when there are several kinds); nothing at all on a run with no errors, and in a template of several lines the whole line it is on is left out |
| `{warning}` | The same for warnings (a file that was converted and filed, but with something to note), such as `Warn 201: Move skipped (already exists)`; nothing at all, and its line left out, when there are none |

`{file_list}` is different from every other token here: it's left out of Minimal, Standard, and
Detailed on purpose, since it's the only one that can put an actual media filename in front of
wherever the message goes. It only ever shows up if you type `{file_list}` into a **Custom**
template yourself — think of it as opt-in, not something that could ever leak in through a
built-in style.

This only affects the per-run notification — the Daily/Weekly Digest above always uses its own
fixed wording regardless of what Style is selected here.

### Telling machines apart

If you run Compressarr on more than one machine, tick **Include machine name** on the Message Format
card and give this machine a name (for example *Basement NAS*). It is off by default, and nothing is
added to a notification until you tick it and save. When you tick it, the name field is filled in with
the computer's own name as a starting point; change it to anything you like (up to 40 characters).

- **Minimal, Standard and Detailed** start the title with the name in square brackets:
  `[Basement NAS] Compressarr run #47 - Success`. The Daily/Weekly Digests and the **Test** button
  do the same, so a test shows you what a real message will look like.
- **Custom** doesn't add anything by itself: put `{machine}` wherever you want the name in the title
  or body.
- **Generic Webhook**: its JSON gets an extra `machine` field, and its `title` is left unchanged.
- The **desktop toast** is never changed - you're already at that machine.

The name is sent to whichever services you've set up, like the rest of the message. Square brackets
and control characters are removed from it.

## The services, and where to get what they need

Each service needs something different set up on its own side first (a webhook URL, a bot
token, an API key). See **[Configuring Notifications](Configuring-Notifications)** for a full
step-by-step walkthrough for every service — Discord, Generic Webhook (which also covers
Zapier, Make, n8n, Node-RED, and Home Assistant), Gotify, IFTTT, Notifiarr, ntfy, Pushover,
Slack, and Telegram.

A token, key or webhook address you save here is a secret: Compressarr never sends it back to your browser, so after saving it shows as a row of dots. Leave the dots to keep it, type to replace it, or empty the box and Save to remove it. **Test** with the dots showing uses the saved value, even if you changed the server address. (They are also left out of an exported configuration unless you ask for them; see **[Settings Reference](Settings-Reference)**.)

## What information actually gets sent

Every channel receives the same small amount of information: the run number, a short summary like
*"12 file(s) processed, 4.2 GB saved,"* and whether it succeeded, had a warning, or had an error.
**No filenames, show/movie titles, or folder paths are ever included.**

The one exception is the **Generic Webhook** and **IFTTT** channels specifically, which also
include the link to that run's report (your computer's name and the run's number, such as
`http://my-pc:1212/api/reports/412`) — worth knowing if you're pointing one of
those two at a third-party service, since that address leaves your computer as plain text. Every
other channel never includes it. A digest isn't tied to any single run, so it never includes a
report path either, regardless of channel type.

The other exception is filenames — but only if you deliberately ask for them. See **Message
Format** above: a Custom template that includes `{file_list}` will send that run's filenames to
whichever channel it's on. Nothing sends filenames unless you've typed `{file_list}` into a
Custom template yourself.

## What's next

Continue to **[History Page](History-Page)** to see your compression stats build up over time.
