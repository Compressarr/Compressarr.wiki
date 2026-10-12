# Troubleshooting

This page covers the handful of things people most commonly get stuck on, including how to fix a
queue that's showing something confusing or stuck.

## "The queue looks wrong" — resetting the resume file

Compressarr keeps track of every file it's seen — what's still waiting, what's finished, what
failed — in a small internal tracking file (this is what lets it pick up where it left off if it's
restarted mid-run). Very occasionally, especially after a lot of manual reordering, skipping, or
an interrupted run, this tracking can end up in a confusing state: a file that should be there
isn't showing up, something looks stuck, or the queue order doesn't match what you'd expect.

**The fix is always the same, and it's completely safe: reset the resume file.**

1. Go to the **Settings** page and scroll down to the **Maintenance** card.
2. Click **Reset Resume File**.

*(Below is the full Settings page — the Maintenance card with the Reset Resume File button is near
the bottom, so scroll down within the image to find it.)*

![The full Settings page - Maintenance is the last card, near the bottom](images/settings-page.png)

This clears out *everything* Compressarr was tracking — files marked Pending, Completed, and
Error alike. It does **not** touch your actual video files, your Lanes, or any other setting. On
Compressarr's very next pass, it does a completely fresh scan of every Lane's Input folder from
scratch, as if starting for the very first time — so anything genuinely still sitting in an Input
folder gets picked back up automatically, and anything already moved to its destination is simply
gone from the list (since it's not in Input anymore).

Use this any time the queue is confusing you and you just want a clean slate. It's one of the
safest troubleshooting steps in the whole app.

## An item shows an "Error" badge

If a file failed to compress for some reason, it shows up in the queue with a red **Error** badge
instead of the usual New/Resumed one, along with a plain **Remove** button in place of the normal
controls.

![A queue item showing an Error badge with a Remove button](images/monitor-error-state.png)

Clicking **Remove** only clears the tracked error — it does **not** touch the file itself. The
file stays exactly where it was, and Compressarr will pick it up again as a brand-new file the
next time it scans that Lane's Input folder. Check the **[History Page](History-Page)**'s reports,
or the Recent Log on the Monitor page, for the actual reason the file failed before removing it,
so you can fix the underlying cause (a bad preset name, an unreachable destination folder, etc.)
if it's likely to happen again.

## "Windows protected your PC" during install

Compressarr is signed with a real publisher certificate, but a freshly published release can still
occasionally trigger this in its first few days, before its download reputation has had time to
build. This is expected and not a sign anything is wrong. See the full explanation on the
**[Installation](Installation)** page.

## "You must install or update .NET to run this application"

This only applies if you installed the smaller, non-bundled `Compressarr-Setup-x.x.x.exe` - it
means the **ASP.NET Core Runtime** isn't installed yet. See the **[Installation](Installation)**
page's Step 1 for the direct download link. It's easy to accidentally grab the **.NET Desktop
Runtime** instead, since that sounds like the right choice for a desktop app, but Compressarr
specifically needs ASP.NET Core Runtime because it hosts its own web UI. Installing the correct
one and relaunching Compressarr (no reboot needed) clears it up. Alternatively, switch to the
bundled `Compressarr-Setup-x.x.x-Full.exe` installer instead, which needs no separate runtime at
all.

If you already have the right runtime installed and still see this error right after **upgrading**
from an older version of Compressarr, just re-download and run the current installer from the
[Releases page](https://github.com/Compressarr/Compressarr/releases) — as of v2.1.1 the installer
automatically cleans up files left behind by a previous version before installing, which is what
this specific case turned out to be.

## HandBrakeCLI or presets not found

Go to **Settings** and use the **Check/Install** and **Install/Merge Presets** buttons in the
HandBrake card — see **[First-Time Setup](First-Time-Setup)** for the full walkthrough. If
Check/Install can't find an existing HandBrake install automatically, it can download a fresh copy
for you instead.

## Nothing happens when I drop a file in

A few things to check, in order:

1. Is **monitoring actually turned on**? Check the top of the Monitor page.
2. Is the file a video type Compressarr is watching for? Check **Video extensions** in Settings
   under Processing (`mkv, avi, mp4, mpg, ts, m4v` by default).
3. Is the file **larger than Minimum size**? A tiny sample clip can be silently skipped if it's
   under that threshold.
4. Did you drop it into the right folder? Double-check the Lane's **Input** path on the Lanes page
   matches where you actually put the file.

If none of that explains it, a **Reset Resume File** (above) is a safe next step.

## FileBot shows "Unable to establish loopback connection"

If you have the optional FileBot pre-processing feature turned on (Settings > File Name
Processing) and a run's log shows this under FileBot, it means FileBot can't reach TheTVDB/TMDB
due to a network issue between FileBot and the internet on this machine - a known FileBot issue,
not a Compressarr bug. Click the **Fix Network** button right on the File Name Processing card in
Settings to apply FileBot's own recommended fix, then try again.

## A queued file shows an "Unmatched" badge

Only appears when FileBot pre-processing is on. It means FileBot ran against that file but
couldn't confidently match/rename it - the file is left exactly as it was and still gets
compressed and filed normally, just under its original name. Check that file's name against
what FileBot's TV/Movie Arguments expect, or verify it manually in FileBot itself if you're
unsure why it didn't match.

## Reset Lanes / Clear Configuration

> [!NOTE]
> In Compressarr 2.2 (beta) these, and the other red buttons (Clear Logs, Clear History, Purge Logs &
> Reports, Clear All), are hidden until you click **Advanced** in the top bar. See
> **[Advanced Options](Advanced-Options)**.

Two more buttons live in the same Maintenance card, for more drastic resets:

- **Reset Lanes** deletes every configured Lane and replaces them with one new, blank Lane. Every
  other setting is left untouched.
- **Clear Configuration** resets *everything* — every setting and every Lane — back to
  Compressarr's built-in defaults.

Both of these **can't be undone** unless you've exported a backup first (see
**[Backups & Restore](Backups-and-Restore)**) — use them only when you genuinely want to start
over, not as a general troubleshooting first step.

## Still stuck?

Open an issue on the [GitHub repository](https://github.com/Compressarr/Compressarr/issues) with a
description of what happened — a copy of the relevant part of the Recent Log or an HTML report is
often the fastest way to get help.

## What's next

See **[Updating Compressarr](Updating-Compressarr)** to keep your install current.
