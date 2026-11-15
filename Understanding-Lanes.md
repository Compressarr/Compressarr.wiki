# Understanding Lanes

A **Lane** is the core building block of Compressarr. In plain terms: **a Lane is one watched
folder, plus instructions for what to do with whatever shows up in it.** You can have just one
Lane, or several — for example, one for movies and a separate one for kids' shows, each with its
own settings.

This page walks through what each part of a Lane does. You manage Lanes from the **Lanes** page in
the sidebar.

![The Lanes page, showing two configured lanes](images/lanes-page.png)

## The parts of a Lane

### Name and enabled switch

Every Lane has a name you choose (shown in the queue and reports later, so pick something you'll
recognize) and a toggle switch to turn that whole Lane on or off without deleting it — handy if you
want to temporarily pause one Lane without affecting the others.

### Input

This is the folder Compressarr watches. Any video file that shows up here — dropped in by you, or
by another program like Sonarr/Radarr — is a candidate to be compressed. Compressarr looks inside
subfolders too, so it's fine if your files end up organized into their own folders (e.g. one folder
per movie).

### Output

This is a **temporary parking spot**, not the final destination. The moment HandBrake finishes
compressing a file, it's written here first. From there, Compressarr immediately moves it to its
real destination (see Content Routing below) — so in normal use, you shouldn't see files pile up
in Output.

### Content Routing (Movie / TV)

Compressarr looks at each filename and decides whether it's a TV episode or a movie (it looks for
the usual `S01E02`-style pattern TV episodes use; anything without one is treated as a movie, see
[Home videos](#home-videos-and-other-files-that-arent-movies-or-shows) below). Based on that, it picks:

- **Preset** — which HandBrake quality preset to compress it with. TV and Movies can use different
  presets, since a fast-moving cartoon and a big-budget film often compress best with different
  settings. See **[Understanding Presets](Understanding-Presets)** for what Compressarr's two
  built-in presets actually do.
- **Destination path** — the folder the finished file gets moved into once it's done, e.g. your
  media server's actual TV Shows or Movies library folder.

Both **Input**, **Output**, and every destination path field have a **Browse...** button next to
them, which opens a folder picker so you don't have to type paths out by hand.

### Passthrough: everything except the re-encode

Each **Profile** dropdown (Movie and TV) has one extra choice at the top, **Passthrough (no re-encode)**. A file given it is
**copied** instead of being compressed, and everything else Compressarr does still happens: it's filed into your Movie/TV
folders, renamed if you use FileBot or the [TMDB renamer](Renaming-Files-with-TMDB), its source is deleted, recycled or kept according to your Settings, companion files
(subtitles, artwork) move with it, Sonarr/Radarr are told, and the title tag is cleared if you've turned that on. It's for
libraries where you want Compressarr's organising without changing the video itself.

- **Per type:** a lane can re-encode movies and pass TV through, or the other way round.
- **One file only:** on the Monitor page's queue, a single file's profile dropdown also offers it, to pass just that file through.
- **No encoder needed:** a lane that only uses Passthrough runs even if HandBrake or ffmpeg isn't installed, and HDR / Dolby Vision
  files are never refused (nothing is re-encoded, so nothing can be lost).
- **On the Monitor:** the row shows a teal **Passthrough** badge; while it runs the status says *Copying File in Lane ...* with a
  percentage. **Pause** isn't available during a copy (there is no encoder to pause); **Abort** works and leaves no partial file.
- **Reports and History:** a teal Passthrough badge replaces the profile name in the report. In History the file is counted, but its
  sizes are not, so your savings figures stay the real ones.
- **Disk space:** it's a copy, so the Output step needs room for the copy until the original is removed, and with "keep the
  source" you end up with two copies of the file.

### Processing for this lane (Advanced)

By default every lane handles its files the way **Settings > Processing** says. With **Advanced** on, each lane has a section *Processing for this lane*: untick **Use the global
settings** and the lane gets **its own copy** of the global values at that moment (delete mode, move, collision, minimum size, video types, title tag, companion extensions
and unmatched action). From then on later changes on the Settings page do not reach that lane. Tick the box again to go back to the global settings (the lane's own values are
discarded).

- The per-run file limit and *Write output to same folder as input* always stay global.
- The lane that **owns** a file decides what happens to it, including a file that "lands in" another lane's library.
- A lane with its own settings shows a **Custom processing** chip even with Advanced off, and Settings > Processing says which lanes ignore it.
- Be careful with **Maintain** versus **Recycle/Delete**: one lane can keep its sources while the others recycle theirs. Rolling back to an older Compressarr drops the lane's own
  settings, so a lane set to Maintain would start recycling its sources.

### Track in History (Advanced)

Each lane has **Track in History** (always visible on a Videos lane):

| Choice | What is recorded |
|---|---|
| **Full tracking** | Everything, as always. |
| **Errors and warnings only** | Only files that fail or finish with a warning. A file that converts cleanly leaves no row in History or the report, no savings, no count, no notification and no file name in the log. |
| **None** | Nothing: no run (a run number is not used up), no History, no report section, no notification, no file names in the log. |

The live log on the [Monitor page](The-Monitor-Page) still shows everything while it happens; only the log **file** leaves the names out, and an error keeps its lines so a failure can
still be troubleshot. A successful encode's HandBrake detail log is never kept for such a lane. A failed file stays in the Monitor queue as an error until you remove it, and the queue
still remembers a source that was kept (Maintain) so it is not converted twice.

## How a file actually moves through a Lane

```
1. A video file appears in Input
      ↓
2. Compressarr picks it up and compresses it with HandBrake
      ↓
3. The compressed result is written to Output (briefly)
      ↓
4. Compressarr moves it into the right Movie/TV destination folder
      ↓
5. Done - the file is now in your library, at a fraction of its original size
```

If you'd rather Compressarr leave the finished file sitting in Output instead of automatically
filing it away, that's a Settings-page option ("Move converted files into show/movie folders") —
see the [Settings Reference](Settings-Reference) page.

### Where files are filed, and Plex editions

Compressarr files a finished episode as `<TV destination>\<Show name>\Season <n>\<file>` and a movie as `<Movie destination>\<Title (Year)>\<file>`. The show name is the
text in the file name before the season and episode; the movie folder is the file name up to its "(Year)". The file keeps its name.

**Plex editions** (`{edition-Name}`, Plex Pass) work with that layout:

- **Movies:** every edition of a movie shares the one `Title (Year)` folder; the tag stays in the file name, e.g. `Blade Runner (1982) {edition-Final Cut}.mkv`.
- **TV shows:** Plex puts an edition on the show's top-level folder (it has no per-season or per-episode edition). A file named
  `Babylon 5 (1994) {edition-Bluray Remaster} - S01E01 - Title.mkv` is filed in `Babylon 5 (1994) {edition-Bluray Remaster}\Season 01\`, next to the ordinary
  `Babylon 5 (1994)` folder. A tag placed after the episode name stays in the file name only.
- **A tag on the source show folder works too.** A file in `Input\Babylon 5 (1994) {edition-Bluray Remaster}\Season 01\Babylon 5 (1994) - S01E01 - Midnight.mkv` is filed in
  `Babylon 5 (1994) {edition-Bluray Remaster}\Season 01\` even though its own name has no tag. Compressarr looks at the file's folder or, when that is a season folder
  ("Season 01", "Specials"), the one above it; the folder has to be inside the lane's Input folder and be the same show as the file name (so a folder that merely
  holds several shows is ignored). A tag in the file name itself always wins.
- The tag has to be exactly Plex's form: `{edition-` then up to 32 characters, then `}`, after the show name and year. Anything else (a missing hyphen,
  square brackets, a tag before the year) is treated as ordinary text in the name and filed as before.

Compressarr keeps the tag as you wrote it, so name your files the way you want Plex to see them (a renaming tool such as FileBot can add the tag).

### Landing a file in a different lane

Say Sesame Street was dropped in your SD-HD lane's folder but belongs in your Kids library. On the
Monitor page, use the **Lands in** dropdown on that file's row and choose Kids. When the file
finishes it is filed into **Kids' TV or Movie library** instead - and nothing else changes: the file
is **never moved** (so Sonarr/Radarr never see it go missing and can't re-grab it), it still uses
its own lane's preset (use the per-file preset override to change that), it is staged in its own
lane's Output folder, keeps its place in the queue, and its source folder is cleaned up against its
own lane's Input folder. A "↪ Kids" marker beside the lane name shows it is redirected; choosing the
file's own lane again clears it.

- **If the destination can't be reached** (offline share, full disk) the finished file waits safely
  in Output and is retried every pass, like any failed move - it is **never** filed in the library you
  were avoiding.
- **If you delete the destination lane**, the Lanes page tells you how many queued files point at it.
  Those files wait in Output (the row shows "Deleted lane - held in Output") until you pick a new
  destination. A disabled destination lane works fine.
- **Reports show it**: the HTML report tags each redirected file ("Landed in Kids - redirected from
  SD-HD") and lists them in a banner, and the History page highlights a run containing redirects in
  a distinct violet colour - deliberately not red or yellow, since a redirect is your choice, not a
  problem.

### Home videos and other files that aren't movies or shows: the Videos lane

A home video, a clip or a recording is not a movie or a show, so give it a **Videos lane**: on the Lanes page click **Add videos lane**.

1. Make a folder where the videos arrive, for example `D:\Home Videos\To Compress`, separate from where your movies arrive.
2. Set the lane's **Input** to it, pick its one **Profile**, and set its **Destination path** to your home-video library (a folder that Plex or Jellyfin reads as "Other
   videos" or "Home videos", not your Movies library).

What a Videos lane does differently:

- **Everything in it is a video**, whatever its name looks like (even `Holiday S01E02.mkv` or `Cake (2024).mkv`). The Monitor page shows the camera icon and the report says
  **Video**. There is no TV column.
- **Flat filing.** A finished clip goes straight into the destination path under its own name: `<Destination>\Beach Day.mkv`, no folder per file. If a clip with that name is
  already there it becomes `Beach Day (2).mkv` (the lane starts with its own processing set to Rename, so nothing is ever overwritten).
- **Never sent anywhere.** Not to FileBot or the TMDB renamer (they would rename your home videos as movies), not to Sonarr or Radarr, and its file names are never sent to TMDb for a poster.
- **Counted on its own.** History, the report, notifications (`{video_count}`) and the API count videos separately from movies and TV.
- **One stray file:** every row on the queue has a **Lands in** dropdown. Choosing a Videos lane there files that file flat in the Videos lane's destination.

A Videos lane can use everything else a lane can: its own processing settings and **Track in History** (below), which is the usual way to keep private clips out of History.

## Creating your first Lane

1. On the Lanes page, click **+ Add Lane**.
2. Give it a name.
3. Set **Input** to the folder you want Compressarr to watch (use **Browse...** to pick it).
4. Set **Output** to a folder for the in-progress/temporary compressed files.
5. Under **Content Routing**, pick a **Preset** for Movie and/or TV, and set a **Destination path**
   for each.
6. Click **Save**.

You can add as many Lanes as you want. Click **Save All Lanes** at the top of the page to save
every Lane on the page at once.

## What's next

Continue to **[The Monitor Page](The-Monitor-Page)** to start Compressarr watching your new Lane.
