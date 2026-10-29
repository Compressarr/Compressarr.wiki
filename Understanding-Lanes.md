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
folders, renamed if you use FileBot, its source is deleted, recycled or kept according to your Settings, companion files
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

### Home videos and other files that aren't movies or shows

Compressarr only has two places to put a finished file: your **TV Show** folder (for a file with a season and episode in its name) and your **Movie** folder (for
everything else). A home video, a clip or a recording therefore goes to the Movie folder too, with the lane's movie preset. On the [Monitor](The-Monitor-Page) page
such a file shows a **camera** icon instead of the film strip, and the report calls it **Video**: it says "no season and episode and no (year) in the name", it does not
change where the file goes. History counts it with your movies.

Because a movie gets its own folder named after the file up to its "(Year)", and a home video has no year, the folder takes the whole name:
`<Movie destination>\Beach Day\Beach Day.mkv`. Left in your movie library, those folders will show up in Plex or Jellyfin as movies, or not at all if the library is
strict about names.

To keep home videos apart, give them a Lane of their own:

1. Make a folder where the videos arrive, for example `D:\Home Videos\To Compress`, separate from where your movies arrive.
2. On the Lanes page add a Lane (for example **Home Videos**), set **Input** to that folder, and set its **Movie** destination to your home-video library (a folder
   that Plex or Jellyfin reads as "Other videos" or "Home videos", not your Movies library). Pick the preset you want for it.
3. Leave the TV Show destination empty, or point it anywhere: only a file with a season and episode would use it.

Everything that arrives in that Lane's Input folder is filed in its own Movie destination, whatever its name looks like.

- **Compressarr can't separate them by name.** If home videos and real movies arrive in the same Input folder, they go to the same Movie destination. Keep them in
  different Input folders (and so different Lanes).
- **One stray file:** every row on the Monitor page's queue has a **Lands in** dropdown. Choosing the Home Videos Lane there files that one file in the Home Videos
  Lane's library; the file keeps using its own Lane's preset and settings, and nothing is moved until it has been compressed.
- **Folders per file:** each file still gets a folder named after it inside the destination. If you want a year in those folder names, put `(YYYY)` in the file name
  (a renaming tool can do it).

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
