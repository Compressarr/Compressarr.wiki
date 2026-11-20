# The Monitor Page

The **Monitor** page is where you start Compressarr working, and watch it happen live. It's the
page you'll probably look at the most.

![The Monitor page with a real conversion in progress](images/monitor-live-encode.png)

## Starting and stopping

At the top of the page, next to the page title, are the main controls:

- **Start Monitoring / Stop Monitoring** — one button that toggles Compressarr's watch loop on and
  off. While it's on, Compressarr checks your Lanes' Input folders on a repeating schedule (how
  often is set on the Settings page) and compresses anything new it finds.
  - Clicking **Stop Monitoring** does *not* interrupt a file that's already being compressed — it
    finishes that one file normally, and then stops before starting the next.
- **Pause / Resume** — pauses (and resumes) the file currently being compressed, without stopping
  monitoring altogether.
- **Run Now** — skips the wait and checks for new files immediately, without waiting for the next
  scheduled check. Only available while monitoring is on and nothing is currently compressing.
- **Abort** — immediately stops the file currently compressing, right where it is (unlike Stop
  Monitoring, which lets it finish). Use this if a file is genuinely stuck or you need to stop
  *right now*.

## Current Status

This card shows what's happening right now: which Lane and file Compressarr is working on, which
preset it's using, and a live progress bar with percentage, speed (fps), and an estimated time
remaining for the current file. When nothing is being compressed, it simply says "Waiting for
files." While a file is being compressed, a small **film strip** (movie), **TV** (show) or **camera** (any other
video) in the card's top right corner says which kind of file it is.

It also shows a **Queue Completion** estimate — how long until the *whole* queue finishes, not
just the current file — based on real observed encoding speed. It shows "Estimating" until enough
data exists to calculate from. Choose whether this displays as an absolute date/time or a
countdown duration like `2d 5h 36m` from the **Queue Completion display** setting on the Settings
page.

## In Queue

> **Passthrough:** a file whose profile is *Passthrough (no re-encode)* shows a teal **Passthrough** badge, and while it runs the
> status reads *Copying File in Lane ...*. See [Understanding Lanes](Understanding-Lanes#passthrough-everything-except-the-re-encode).

> **Posters:** with **Show Posters on Queue** turned on in Settings (see [Settings Reference](Settings-Reference#queue-posters-optional)),
> each row also shows a small poster, and the file being encoded gets a larger one in Current Status.

Below Current Status is the list of files waiting to be compressed, across every Lane, in the
order Compressarr will actually process them. The heading itself always shows a live count, e.g.
**"4 Files In Queue."**

**A file's place in line is locked in the moment Compressarr first sees it.** A new file always
joins at the *end* of the queue — never ahead of files already waiting, even if its name would sort
earlier — and from then on only *you* can move it (by dragging it, or with Move to top / Move to
bottom). Changing a file's preset, skipping it, or other files arriving later never reshuffles
anything. A file that's dropped back into a Lane's folder after it was already compressed once is
treated as a new arrival too, so it also goes to the end.

Each row shows:

- A small **⠿** grip handle on the left — **click and drag it up or down to change that file's
  place in line.** You can drag a file from one Lane ahead of files in a completely different
  Lane — the order shown here is exactly the order things will be processed in, regardless of
  which Lane each file belongs to.
- A colored badge: **New** (never seen before), **Resumed** (Compressarr is picking back up after
  being interrupted), **Skipped** (see below), **Error** (the last attempt failed), or **Unmatched**
  (only if FileBot or the TMDB renamer is on — it couldn't confidently rename this file, so it was
  left as-is), or **Held** (an Unmatched file while **Do not process unmatched files** is on: it waits, dimmed, until you
  match it or leave it as is). See [Renaming Files with TMDB](Renaming-Files-with-TMDB).
- The Lane name, filename, and file size. A small icon sits just left of the filename showing how Compressarr
  classified the file: a **TV** when the name has a season and episode (`S02E07` or `2x07`), a **film strip** when it
  has a `(year)` like `Inception (2010)`, and a **camera** for any other video (a home video, a clip). Such a file
  still gets the Lane's movie preset and is filed as a movie; the report and the run log call it **Video**, and History counts it with the movies. A TV file named without a
  season and episode shows the camera for the same reason. See [Home videos](Understanding-Lanes#home-videos-and-other-files-that-arent-movies-or-shows)
  for where such a file is filed and how to keep home videos in a library of their own.
- A dropdown showing which preset will be used for that file. You can click it and pick a
  different preset just for that one file, without changing the Lane's overall default.
- A **⋮** (three-dot) button opening a small menu with:
  - **Match…** — on an Unmatched file, and only with a TMDB key saved (Settings > Queue Posters). Opens a dialog that searches TMDB, so you can pick the right film or show and rename the file to it.
  - **Fix match…** — on every other waiting video (not a Videos-lane file), with the same TMDB key. For a file that was renamed (by the TMDB renamer, a Match, or FileBot) the dialog starts from the file's original name and can also **Restore original name**; for a file that was never renamed, or that you chose to Leave as is, it starts from the name it has now. Use it when a name looks right but is the wrong film or show.
  - **Leave as is** — only on an Unmatched file. Clears the badge without renaming (and releases a Held file). Works without a TMDB key.
  - **Skip** — leaves the file in the queue (dimmed, so you can still see it) but Compressarr will
    never actually compress it until you un-skip it from the same menu.
  - **Move to top** / **Move to bottom** — jumps the file to the very front or back of the whole
    combined queue (across every Lane), a faster alternative to dragging it a long distance by hand.
  - **Use Lane Preset** — only shown if you've picked a custom preset for that file; resets it back
    to the Lane's normal default.
  - **Remove from queue** — takes the file off the list entirely. The file itself is left alone on
    disk; it just won't be picked up again unless it changes or you remove-and-rescan.

An **Error** row (a file that failed) shows a plain **Remove** button instead — clicking it clears
the error so Compressarr can pick the file up again fresh on its next scan, without touching the
file itself. (If your queue is showing something confusing or stuck and none of this fixes it, see
[Troubleshooting](Troubleshooting) for how to reset it completely.)

### Change all

The **Change all...** button above the queue changes the **profile** and/or where the finished files **land** for every waiting file at once, or only for one lane's files. Pick a
profile (or *Use each lane's own profile*), a lane (or *Each file's own lane*), or leave either as it is. Files being encoded, files with an error and files whose lane's encoder
does not have the chosen profile keep what they have, and nothing changes position.

### Priority

A show that arrives with 30 episodes can keep newer content waiting. **Queue priority** rules (Lanes page, at the bottom) place a show **higher** or **lower** when its files first
arrive: a rule matches when the show or movie title contains your text, or when the file or its folder carries a TMDb id such as `{tmdb-1396}` (nothing is looked up online). Files of the
same level keep their arrival order, a file you moved by hand stays where you put it, and the file being encoded always finishes first. The 3-dot menu on a row has **Raise / Lower
priority for this show**, which makes the rule for you; a **Raised** or **Lowered** badge shows on its rows. **Apply to waiting files** (on the Lanes page) re-sorts what is already
queued, once. The first matching rule wins.

## Live Log

The black panel at the bottom shows a live, scrolling log of what Compressarr's doing —
scan results, progress updates, and any errors — useful if you want to see exactly what happened
during a run without waiting for the full report. It keeps the last 200 lines.

Because the panel refreshes every second or so, text you select in it is cleared. Press **View Log**
under it to open the same lines in a **Log Snapshot** window that does not refresh by itself, with
**Copy all** and **Refresh** buttons, and select or copy from there.

## What's next

Once you're comfortable with the queue, take a look at **[Settings Reference](Settings-Reference)**
to fine-tune how Compressarr behaves, or **[Notifications](Notifications)** to get a message when
a run finishes.
