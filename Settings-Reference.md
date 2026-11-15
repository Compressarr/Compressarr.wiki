# Settings Reference

This page explains every card on the **Settings** page. You don't need to change most of these
from their defaults — Compressarr works well out of the box — but it's useful to know what's here
when you want to fine-tune something.

Every field in the app also has a small **?** next to it — hover over (or tap) one any time for a
quick reminder of what it does, right there in the app.

If a required field is missing or points at something that doesn't exist (a HandBrake path that's
no longer valid, a Lane with no preset selected, and similar), Compressarr outlines it in red and
shows a message in the toolbar — checked both when you open the page and whenever you save. This
is a warning, not a hard stop: saving still works, so you can fix it at your own pace.

![The full Settings page](images/settings-page.png)

## Encoder tools (HandBrake and ffmpeg)

The HandBrakeCLI and ffmpeg paths, **Check/Install**, and the **Extra CLI options** that are added to every encode live on the **Encoder** page (under Monitor in the sidebar),
not on Settings, and the encoding profiles are on the **Profiles** page. See [First-Time Setup](First-Time-Setup) for the one-time setup and
[Encoders and Profiles](Encoders-and-Profiles) for everything on those two pages. Leave **Extra CLI options** blank unless you specifically know you need it.

## File Name Processing (optional FileBot integration)

If you don't run Sonarr/Radarr, filenames dropped into a watch folder often aren't clean or
consistent enough for reliable TV/Movie detection on their own. This card can optionally shell out
to the free [FileBot](https://www.filebot.net/) tool to rename and organize files — looked up
against TheTVDB (TV) and TheMovieDB (Movies) — right before Compressarr scans a Lane's Input
folder each pass.

> Since 3.2 there is a second, built-in way to do the same job with no program to buy: see **Rename with TMDB** below and [Renaming Files with TMDB](Renaming-Files-with-TMDB). Only one of the two can be on.

- **FileBot Enabled** — the master switch for this whole feature. Off by default.
- **FileBot path** — where `filebot.exe` is installed.
- **Fix Network** — if a run's log shows "Unable to establish loopback connection" under FileBot,
  it means FileBot can't reach TheTVDB/TMDB due to a network issue between FileBot and the
  internet on this machine. Click this to apply FileBot's own recommended fix and try again.
- **Process movies** / **Movie Arguments** — enable toggle and FileBot CLI arguments used for
  files detected as Movies.
- **Process TV shows** / **TV episode numbering** / **TV Arguments** — enable toggle, a picker for
  `S01E01`-style vs. `1x01`-style numbering (fills in the Arguments for you), and FileBot CLI
  arguments used for files detected as TV episodes.

TV and Movies each get their own toggle and Arguments — deliberately separate, since one shared
argument string can't safely serve both content types at once. A file FileBot couldn't confidently
rename shows an amber **Unmatched** badge in the Monitor page's queue instead of failing silently, and can be matched by hand from its menu (see [Renaming Files with TMDB](Renaming-Files-with-TMDB#unmatched-files-match-fix-match-restore-leave-as-is)).

## Rename with TMDB (built-in alternative to FileBot)

Looks each file in a Lane's Input folder up on [The Movie Database](https://www.themoviedb.org/) and renames it in place, right before Compressarr scans the folder each pass. No program to buy. It
uses the **TMDB API Key** entered on the Queue Posters card (below), so it needs that key. Everything about how it decides, what the names look like and what to do with a file it could not place is on
[Renaming Files with TMDB](Renaming-Files-with-TMDB).

- **Rename with TMDB** — the switch. Off by default. Turning it on turns **FileBot Enabled** off, and the other way round: only one renamer runs. If you save with both on, the page warns and FileBot is the one that runs.
- **Language** — the language TMDB gives titles and episode names in (`en-US`, `de-DE`, `fr-FR`...).
- **TV episode numbering** — `S01E02` or `1x02`.
- **Add the TMDB id to movie names** — adds Plex's `{tmdb-123}` tag to a movie's file name.
- **Preview Renames** — shows what the first 40 files of each Lane would be called, without renaming anything.

## Unmatched Files

- **Do not process unmatched files** — a file the renamer (FileBot or TMDB) could not place stays in the queue, marked **Held**, and is not compressed until you **Match** it or choose **Leave as is** from
  its menu on the Monitor page. Off by default: an unmatched file is compressed under the name it has. See
  [Renaming Files with TMDB](Renaming-Files-with-TMDB#do-not-process-unmatched-files).

## Processing

Controls *how* files get compressed and handled, across every Lane (a Lane can have its own copy of these instead: Lanes page > Advanced > *Processing for this lane*; this card then does not affect it, and the card says which Lanes those are):

- **Video extensions** — which file types count as "video" and get picked up (e.g. `mkv, avi,
  mp4, mpg, ts, m4v`). Add more if you use a format not listed.
- **Minimum size** — skip files smaller than this. Useful for ignoring tiny sample clips or
  accidentally-grabbed junk files. Pick KB, MB, or GB from the dropdown next to it.
- **Max files per run** — caps how many files get processed in one pass, so a folder that suddenly
  fills up with 50 files doesn't try to compress all 50 back-to-back. `0` means no limit.
- **Original file after convert** — what happens to the *original* file once compression succeeds:
  keep it, permanently delete it, or send it to the Recycle Bin (recoverable, safer default).
- **Companion file extensions** — which sibling files (subtitles, `.nfo`, artwork, etc. sharing a
  video's filename) move along with it when it's filed into your library.
- **Unmatched companion file handling** — what happens to a companion-looking file whose extension
  isn't on that list, or one left behind once every video in its folder is gone: Maintain, Delete,
  or send it to the Recycle Bin (default).
- **On destination collision** — what to do if a file already exists at the destination:
  overwrite it, skip the move, or automatically rename the new one. Companion files (subtitles,
  `.nfo`, artwork) follow this same setting and always take the video's own resulting filename, so
  a renamed video and its companions stay matched.
- **Write output to same folder as input** — turns off the "move to a Movie/TV library folder"
  step entirely; compressed files just replace the originals in place.
- **Move converted files into show/movie folders** — the normal behavior described on the
  [Understanding Lanes](Understanding-Lanes) page; turning this off leaves finished files sitting
  in each Lane's Output folder instead.
- **Clear title metadata** — removes an embedded "title" tag some files have, so your media server
  reads the filename instead of a possibly wrong/stale embedded title. On by default.

## Logs

- **Log folder** — where Compressarr writes its run logs. The run history itself is a database in
  Compressarr's own data folder, so clearing or moving the logs never touches it.
- **Delete logs after (days)** — log files (and queue posters that have not been used) older than
  this are automatically moved to the Recycle Bin. Set to `0` to keep everything forever. This
  never removes the run history or its reports.
- **Keep logs of successful encodes** — off by default. HandBrake writes its own detailed log for
  every file it converts; with this off, a successful encode's log is deleted as soon as that file
  finishes instead of sitting around until it ages out under *Delete logs after*. A failed
  encode's log is always kept, since the report links to it.

## Reports

Reports are kept in the run history database and built when you open them, so they **never
expire** - only Clear History (or restoring an older backup) removes them. Saving a copy as a file
is optional.

- **Open report after run** — whether the report pops open automatically: Always, only when there
  was an error, or Never.
- **Flag unseen errors from the last (days)** — how far back the sidebar's History badge and the
  *Unseen errors* table on the History page look for runs you have not opened. Leave it blank to
  use *Delete logs after*; `0` means no limit. The reports themselves are never removed.
- **Also save a copy of each report as a file** — off by default. When ticked, two more fields
  appear:
  - **Folder for saved report copies** — where the HTML files are written (reports from before 3.0
    are also looked for here when the history is first imported).
  - **Delete saved copies after (days)** — saved copies older than this are moved to the Recycle
    Bin automatically. Leave it blank to use *Delete logs after*; `0` keeps them forever. The
    reports in the history database are not affected.

## Monitoring

- **Enable Monitoring at Startup** — automatically starts watching your Lanes the moment
  Compressarr launches, instead of waiting for you to click Start Monitoring yourself.
- **Launch Monitor at Startup** — opens the Monitor page in your default browser as soon as
  Compressarr launches. Independent of Enable Monitoring at Startup above — monitoring and the
  browser window each start on their own, so you can have either, both, or neither.
- **Start with Windows (on login)** — launches Compressarr automatically whenever you log into
  Windows. It starts quietly in the tray; the start-up window you see when you open Compressarr
  yourself is not shown for a start at login.
- **Poll interval (seconds)** — how often Compressarr checks your Lanes' Input folders for new
  files while monitoring is on.
- **Queue Completion display** — how the Monitor page's estimated finish time is shown: an
  absolute date/time, or a countdown duration like `2d 5h 36m` (the default for new installs).

## Post-execution command

An optional program Compressarr runs after each pass finishes — for example, to trigger something
else in your setup. Most people can leave this blank.

## ...arr Integrations (Sonarr / Radarr)

If you use Sonarr and/or Radarr, Compressarr can tell them a file no longer needs to be monitored
once it's been compressed — so they don't try to re-download the original, larger version.

- **Enabled** — turns this integration on for that app.
- **URL** — the web address of your Sonarr or Radarr instance (e.g. `http://localhost:8989` for
  Sonarr).
- **API Key** — found inside Sonarr/Radarr itself, under **Settings → General → Security**. Once saved
  it shows as a row of dots: Compressarr never sends a saved key back to your browser. Leave the dots
  alone to keep the key, type to replace it, or empty the box and Save to remove it.
- **Test Connection** — checks that the URL and API key actually work, right away, instead of only
  finding out during a real run. With the dots showing it uses the saved key, so if the machine got
  a new address you can type the new URL and test without retyping the key.

This step is entirely optional — Compressarr works perfectly well without Sonarr or Radarr.

## Queue Posters (optional)

A small poster beside each file in the Monitor page's queue, and a larger one beside the file being encoded. It is **off by default**.
Posters come from one of two sources, which you choose with **Poster source**; each needs a free key of your own.

- **TMDb ([The Movie Database](https://www.themoviedb.org))** gives the best pictures, in several sizes. Sign up for a free account at <https://www.themoviedb.org/login>,
  then open your account **Settings > API** and copy the **API Key** (the shorter one - not the *Read Access Token*).
- **OMDb ([omdbapi.com](https://www.omdbapi.com))** needs no account, only an email address: enter it at <https://www.omdbapi.com/apikey.aspx> and the key is emailed to you
  (click the activation link in that email before using it). The free key allows 1,000 lookups a day, far more than Compressarr needs because each title is looked up once.
  OMDb has one picture size.

In Settings, turn on **Show Posters on Queue**, choose the source, paste its key into the matching key field and press **Test Key**, then Save.

| Setting | What it does |
|---|---|
| **Show Posters on Queue** | Turns the feature on. While it is off, Compressarr never contacts TMDB. |
| **Poster source** | TMDb or OMDb: the source that is asked first. |
| **TMDB API Key** / **OMDb API Key** | Your own key for each source. **Test Key** checks what is typed, saved or not. |
| **If _[source]_ has no picture for a title, try _[the other]_** | Appears when a key is entered for both sources. The other source is asked only when the first finds nothing, and works both ways (TMDb first with OMDb as the backup, or OMDb first with TMDb as the backup). |
| **Poster size** | Small, Medium or Large on the Monitor page. |
| **Use smaller images** | Downloads TMDB's smaller picture sizes: lighter and faster, a little less sharp on a high-resolution screen. It does nothing for OMDb, which has one size. |

To empty the saved posters by hand, use **Clear Cached Posters** under [Maintenance](#maintenance); they are downloaded again when needed.

**What is sent:** only the show name (for a TV file) or the title and year (for a movie), taken from the file name - never a folder
path, a file size or anything else. **What is stored:** each title is looked up once and each picture downloaded once, into the
`posters` folder in Compressarr's data folder (it is not part of backups, and deleting it is safe), so there are no repeated requests
and the posters still show offline. A poster picture that has not been used for the **Delete logs after** period (see Logs; 30 by default, and 0 means keep everything) is deleted automatically once a day while the feature is on; what was looked up is kept, so the picture is simply downloaded again if that title comes back.

**Which files get a poster:** a TV file is matched by its show name (the part before the season and episode, e.g. *Breaking Bad*
in *Breaking Bad - S05E14 - Ozymandias.mkv*). A movie needs a year in brackets - *Fight Club (1999).mkv* - because a title
with no year matches the wrong film too often. A file that cannot be matched, or whose title the source does not know, shows a
neutral placeholder. OMDb matches loosely, so Compressarr only uses its answer when it is plainly the same thing - the same kind (movie or series), the same title
(ignoring case, punctuation and a leading "The") and a portrait picture - and otherwise treats it as no match (and tries the other source if you allowed it). A wrong poster
is worse than none.

Your keys show as dots once saved (see the API Key note under Sonarr / Radarr above), are kept in Compressarr's state database (not in the settings file, so that file is safe to share), and are included in backups. They are left out of an exported configuration unless you tick **Include API keys and passwords** (see below).

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Backup & Restore / Backups

Two related but different things live here:

- **Export config / Import config** — a manual, one-time download/upload of your *entire*
  configuration (Lanes, settings, everything) as a single file. Good for a quick backup before
  making a big change. The file leaves out your Sonarr, Radarr, TMDb and OMDb keys and your
  notification tokens and webhook addresses, so it is safe to send to someone who is helping you;
  tick **Include API keys and passwords** before pressing Export for a full copy (keep that file
  private). Importing a file without them keeps the keys you already have.
- **Backups** (the card below it) — a fully automatic version of the same idea: Compressarr zips up
  your setup on a schedule (Folder, Interval, Retention) and lists **Existing backups** you can
  restore from with one click. A backup is a complete copy, so it **does** contain your keys
  (Sonarr, Radarr, notification tokens) and the Compressarr API keys and web login: restoring one
  brings back working integrations. Treat the backup folder like your settings. See
  **[Backups & Restore](Backups-and-Restore)** for the full, step-by-step guide, including moving
  to a brand-new PC.

## Host

- **Port** — which network port the browser interface listens on. Only change this if `1212`
  conflicts with something else on your machine; changing it requires restarting Compressarr.
- **Allowed Hosts** — an optional comma-separated list of the names and addresses Compressarr should
  answer to, for example `compressarr, compressarr.example.com, 192.168.0.100`. Leave it empty to
  answer to an IP address, `localhost`, a computer name and `.local` / `.lan` / `.home` / `.ts.net` (Tailscale) names - but not to a
  domain name such as `compressarr.example.com`, which has to be listed. It guards against a web page that
  points its own name at your network address. `localhost` and `127.0.0.1` always work, so you cannot lock
  yourself out of the computer running Compressarr. A request for a name that is not allowed gets a "400 Invalid host" answer
  (requests that arrive through a reverse proxy are not held to the empty-list rule). Takes effect when you
  save.
- **App** — Compressarr is an installable PWA, and this card shows whichever of three states
  actually applies:
  - **Install as app** button (Chrome, Edge, Android) — installs Compressarr as a standalone app
    with its own icon and no browser chrome, useful on a phone or tablet or for one-tap desktop
    access.
  - On iOS Safari, which has no installable prompt at all: instructions to tap the Share icon,
    then **Add to Home Screen**.
  - If you're already running the installed app: instructions for uninstalling it from your
    browser's own app list (`chrome://apps` or `edge://apps`) — no web page can trigger an
    uninstall directly, by design.

## Security

Compressarr works the way Sonarr and Radarr do: **on your own network, and on the computer it runs
on, it never asks for a password.** Only a request from *outside* your network needs the username
and password you set here, so nobody on the internet can reach your settings (which include the
post-execution command) just because a port was forwarded. Until you set a username and password,
requests from outside are refused with a message saying so.

- **Authentication** — **None**, **Forms (Login Page)** (a sign-in page with a **Remember me** box;
  a sign-in lasts 7 days from when you last used it) or **Basic (Browser Popup)** (the browser's own
  sign-in box, handy for scripts and reverse proxies). The default is Forms. Five wrong passwords
  from one address lock that address out for five minutes.
- **Authentication Required** — who must sign in:
  - **Enabled** — everyone, this computer included.
  - **Disabled for Local Addresses** (the default) — anyone on your own network (and this computer)
    gets in freely; only requests from outside need to sign in. This means any device on your home
    network can use Compressarr without a password, exactly as with Sonarr and Radarr.
  - **Disabled for Localhost** — only this computer is free of signing in; everyone else, your own
    network included, signs in.
- **Username**, **Password**, **Password Confirmation** — your account. The password is stored as a
  salted hash, never in the clear, and must be at least 8 characters. A saved password shows as
  dots; leave them to keep it.
- **Current Password** — shown only when you open Settings from outside your network: you must
  confirm it to change anything here. From your own network it is not asked for, so a forgotten
  password is fixed by simply typing a new one.
- **Treat Tailscale and carrier-grade NAT addresses (100.64.0.0/10) as local** — off by default,
  because that range is also used by some internet providers. Tick it if you reach Compressarr over
  Tailscale and want your own devices there treated like your LAN.
- **Sign out everywhere** — ends every browser's sign-in, this one included.
- **Automation API** — two keys for scripts and Home Assistant, each shown in full with **Copy** and
  **Regenerate** (the old key stops working at once): the **API Key** can read everything and act
  (hold the queue, run now, pause, change the schedule); the **Read-only API Key** can only read.
  They go in an `X-Api-Key` header (or `Authorization: Bearer`) on calls to addresses starting
  `/api/v1`, from any address, and they are not part of the web login. The keys are included in
  Compressarr's backups. See **[API and Automation](API-and-Automation)** for every call, and
  **[Home Assistant Integration](Home-Assistant-Integration)** for a worked example.

Locked out? See **[Troubleshooting](Troubleshooting)** ("I forgot the web password, or I am locked
out of the web interface").

## Updates

**Check for updates** chooses which releases the update check offers: **Stable releases only** (the default) or **Stable and beta releases**, which also offers beta builds and takes the newest version of either kind. See **[Updating Compressarr](Updating-Compressarr)**.

## Announcements

**Show announcements from the Compressarr project** (on by default) turns on short news items about releases, betas and the preset catalog. A bell in the top bar lights up when there is one you have not seen. Compressarr checks GitHub once a day for them, and nothing about you or your computer is sent. See **[Announcements](Announcements)**.

## Maintenance

A set of "reset" buttons for troubleshooting. Covered in full, with exactly when you'd want to use
each one, on the **[Troubleshooting](Troubleshooting)** page.

> [!NOTE]
> **In Compressarr 3.0**, only **Reset Resume File** and **Clean Up Now** are shown by default. The six
> destructive buttons - Clear Logs, Clear History, Purge Logs & Report Copies, Clear All, Reset Lanes and
> Clear Configuration - appear when you turn on **Advanced** in the top bar. See
> **[Advanced Options](Advanced-Options)**.

## What's next

If you'd like a message on your phone or in Discord/Slack when a run finishes, see
**[Notifications](Notifications)** next.
