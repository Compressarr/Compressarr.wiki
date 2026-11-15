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

> **Where this is kept (Compressarr 3.0.0-rc.2 and later).** The tracking lives in a small database,
> `compressarr.state.db`, in Compressarr's data folder (`%AppData%\Compressarr`), not in a file you
> can open in a text editor. Every change to it is all-or-nothing, so an interrupted run or a power
> cut leaves it as it was. Earlier versions kept it in `compressarr.resume.json`; the first start of
> a newer version moves that file's contents into the database and leaves the old file beside it as
> `compressarr.resume.json.imported`. If the database (or the old file) is ever damaged,
> Compressarr sets it aside as `compressarr.state.db.damaged` (or `compressarr.resume.json.damaged`),
> says so in the log, and starts with an empty queue: your folders are scanned again, but queue edits
> (the order, skips, per-file profile choices) are lost. Backups include the database.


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
or the Live Log on the Monitor page, for the actual reason the file failed before removing it,
so you can fix the underlying cause (a bad preset name, an unreachable destination folder, etc.)
if it's likely to happen again.

## Error and warning codes

The HTML report (also shown from the History page) and the `{error}` and `{warning}` notification tokens use numbered codes. Hover over a code in the
report for its explanation; the report's row also holds the specifics (a path, the reason).

**Errors (ERROR 101 to 115)** - a file or a lane did not get done:

| Code | Short label | What it means |
|---|---|---|
| 101 | Encode failed | The encoder failed on the file; its detail log has the reason |
| 102 | File move failure | The converted file is safe, but the destination folder or drive could not be reached; retried next pass |
| 103 | Destination disk full | The destination drive is out of space; monitoring stops itself |
| 104 | File move failure (other) | The move failed for another reason (permissions, a locked file); retried next pass |
| 105 | No preset set | The lane has no preset for this kind of file (TV or Movie) |
| 106 | Lane skipped (no preset) | The lane has no TV or Movie preset at all |
| 107 | Lane skipped (no output folder) | No Output folder, and "write output to the same folder as input" is off |
| 108 | TV preset not found | The lane's TV preset is not among the profiles |
| 109 | Movie preset not found | The lane's Movie preset is not among the profiles |
| 110 | FileBot not found | FileBot is turned on but its path was not found |
| 111 | Encoded length mismatch | The encoded file's length is far from the source's; it was not kept |
| 112 | Dolby Vision needs HandBrake | ffmpeg would drop Dolby Vision / HDR10+ and there is no usable HandBrake profile |
| 113 | Encoder not found | The lane's encoder (HandBrake or ffmpeg) is not installed where Compressarr looks |
| 114 | HDR would be lost | The profile would lose the file's HDR; the file was not touched |
| 115 | TMDB key missing | The TMDB renamer is turned on but there is no TMDB API key, so nothing was renamed; the lane still ran |

**Warnings (WARN 201 to 208)** - the file was converted and filed, but something around it did not go as planned:

| Code | Short label | What it means |
|---|---|---|
| 201 | Move skipped (already exists) | The collision setting is Skip and the destination already had that file; the result stays in Output |
| 202 | Companion files not moved | Subtitles or similar could not be moved; they stay in the source folder and are retried |
| 203 | Arr unmonitor failed | Sonarr or Radarr could not be told to stop monitoring the file |
| 204 | Cleanup deferred (rescan not confirmed) | The empty source folder is removed on a later pass, once the rescan is confirmed |
| 205 | Cleanup deferred (cleanup failed) | Removing the empty source folder failed (a locked file, permissions); retried next pass |
| 206 | Source changed, kept | The file at the source's path was not the one that was converted (Sonarr/Radarr replaced it, or a new release was copied in meanwhile), or could not be confirmed to be it, so it was kept; a different file is queued as new work |
| 207 | Source outside Input, kept | The original is not inside the lane's Input folder any more (the setting was changed while the work waited); the result was filed, the original and its companions were left where they are |
| 208 | Source could not be removed, kept | The result was filed, but the original could not be removed (a locked file, permissions, antivirus). It is kept and noted as converted, so it is not converted again; delete it yourself once whatever holds it lets go |

## "The settings database could not be opened" (503)

Sign-in settings, the API keys and the queue live in one database file (`compressarr.state.db`). If something holds it (a virus scanner, a full or unplugged disk), Compressarr
tries again every 30 seconds. Meanwhile it never lets anyone in who the sign-in setting would have kept out: **this computer** still works, and every other address gets this message with a
"try again" hint. Nothing is scanned or encoded while the queue cannot be read (a pass would otherwise start on files you had skipped), and queue edits are refused with a message; once the file
opens again everything carries on from exactly where it was. If it keeps happening, check that the data folder is writable and not being locked by a backup or sync tool.

## I forgot the web password, or I am locked out of the web interface

By default Compressarr never asks for a password on your own network or on the computer it runs on: only a request from **outside** your network needs the username and password you
set in **Settings > Security**. So if you forget the password:

- **From your own network or the Compressarr computer:** just open **Settings > Security** and type a new password (no old one is asked for there). Nothing else is needed.
- **If you chose "Authentication Required: Enabled"** (everyone signs in, even this computer) and cannot get in: on the computer running Compressarr, right-click the tray icon and
  choose **Turn off web login...** and confirm. This puts the setting back to "Disabled for Local Addresses", so this computer and your network can open Settings > Security and set
  a new password. Your username and password are kept until you replace them.
- **For a container or a service** with no tray icon: start Compressarr once with the environment variable `COMPRESSARR_RESET_LOGIN=1`. It does the same, once, and writes a line to
  the log. Remove the variable afterwards.
- **Locked out for five minutes:** five wrong passwords from one address lock that address for five minutes. Wait, or sign in from a different address.
- **"Invalid host" (400):** Compressarr answers to an IP address, `localhost`, a computer name and `.local` / `.lan` / `.home` / `.ts.net` (Tailscale) names, plus anything listed in Settings > Host > Allowed Hosts. Open it by IP address (or from the Compressarr computer, where `localhost` always works)
  or add the domain name you use to the list.

## "Windows protected your PC" during install

Compressarr is signed with a real publisher certificate, but a freshly published release can still
occasionally trigger this in its first few days, before its download reputation has had time to
build. This is expected and not a sign anything is wrong. See the full explanation on the
**[Installation](Installation)** page.

## Smart App Control blocks Compressarr

Smart App Control (Windows 11) only lets a program load files that are signed by a trusted publisher. From 3.0 every
program file in the installer is signed, Compressarr's own files and the libraries it bundles, and so is the uninstaller.
Earlier builds signed only the main program and the installer, so Smart App Control refused to load the rest and Compressarr
would not start (the Windows event log showed a block on `Compressarr.Desktop.dll`). Install the current release over it.

**The encoders are the exception.** The programs that do the encoding are not Compressarr's and are not signed by anyone: neither
the HandBrakeCLI that Compressarr downloads on the Encoder page (or the one HandBrake's own installer puts in Program Files)
nor the ffmpeg it downloads (BtbN's build). Because of that, Smart App Control may show a notice the first time Compressarr
starts after an installation: "Part of this app has been blocked ... we can't confirm who published HandBrakeCLI.exe that the
app tried to load". In testing that notice appeared once and did not come back: Check Version, Check/Install, an encode,
running HandBrakeCLI directly and restarting Compressarr all worked afterwards (Smart App Control checks a file it has not
seen with Microsoft's reputation service, and lets it through once it knows it). ffmpeg showed no notice either. If
a block does keep coming back, Smart App Control cannot be allowed per program; the choice is to turn it off in Windows
Security > App & browser control > Smart App Control settings. Note that it is on only if it was on when Windows was
installed, and once turned off it cannot be turned back on without reinstalling Windows.

To see exactly what was blocked, run this in PowerShell and look for a Compressarr or ffmpeg file name:

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-CodeIntegrity/Operational' -MaxEvents 300 | Where-Object { $_.Id -in 3033,3034,3077 } | Select-Object TimeCreated, Message | Format-List
```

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

Only appears when a renamer is on (FileBot, or the built-in [TMDB renamer](Renaming-Files-with-TMDB)). It means the renamer ran against that file but
couldn't confidently match it - the file is left exactly as it was and, unless **Do not process unmatched files** is on (then it shows **Held** and waits),
still gets compressed and filed normally, just under its original name.

The quickest fix is the row's **⋮** menu: **Match…** (needs the TMDB key) lets you pick the right film or show yourself, and **Leave as is** clears the badge
for a file that TMDB simply doesn't know. With the TMDB renamer the usual reasons are a **movie with no year** in its name (add `(2010)`), a show whose name
fits **more than one** series (a year or a `US`/`UK` tag in the name settles it), or an **episode TMDB doesn't have**. With FileBot, check the name against what
FileBot's TV/Movie Arguments expect.

## The TMDB renamer renamed nothing

- **ERROR 115 in the report, or a Settings warning on the key**: there is no TMDB API key. Enter one under **Queue Posters** on the Settings page; the renamer uses that same key.
- **The log says "TMDB rejected the API key"**: the key is wrong or was revoked. Use **Test Key** on the Queue Posters card, or get a new one from your TMDB account (Settings > API).
- **The log says "TMDB could not be reached"**: no internet, or TMDB is having trouble. The files are tried again on the next pass and are not marked Unmatched. If **Do not process unmatched files** is on, they
  wait that pass too.
- **Nothing happens at all**: check that **Rename with TMDB** is on and **FileBot Enabled** is off (FileBot wins if both are on), and that the lane is not a **Videos lane** (those are never renamed).
- **A file keeps its old name though TMDB knows the film**: the new name was already taken by another file (nothing is overwritten), or you matched it by hand earlier (the renamer never overrules that). Use
  **Preview Renames** on the Settings page to see what it would do and why.

## A file was matched to the wrong film or show

Open its **⋮** menu and choose **Fix match…** (or **Restore original name** inside it to undo the rename completely). If a whole show was matched wrongly, tick *Also match the other waiting episodes* to
correct them together. This only works while the file is still waiting in the queue; once it has been compressed and moved into your library, rename it there. See
[Renaming Files with TMDB](Renaming-Files-with-TMDB#unmatched-files-match-fix-match-restore-leave-as-is).

## Reset Lanes / Clear Configuration

> [!NOTE]
> In Compressarr 3.0 these, and the other red buttons (Clear Logs, Clear History, Purge Logs &
> Report Copies, Clear All), are hidden until you click **Advanced** in the top bar. See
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
description of what happened — a copy of the relevant part of the Live Log or an HTML report is
often the fastest way to get help.

## What's next

See **[Updating Compressarr](Updating-Compressarr)** to keep your install current.

## If Compressarr stopped in the middle of a file

A crash, a power cut or a kill while a file is being **filed** (after its encode finished) is picked up again on the next pass: Compressarr keeps a short journal of how far it got. An encode
that was waiting in Output is routed, a video that was already filed gets its original dealt with the way **Settings > Processing** says (only if it is still the file that was converted), its
companion files moved, the Sonarr/Radarr rescan confirmed and the source folder tidied, and nothing is encoded again. The log says "Finishing '...', which was interrupted".

Two cases are not covered: with *Move converted files* turned off the result already sits in Output and nothing further is journalled, and a power cut during the encode itself loses that
encode (the source is still there and is converted again). If a pass was interrupted, it is still worth a look at the Output folder and the source folder for leftovers.
