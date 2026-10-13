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
the usual `S01E02`-style pattern TV episodes use). Based on that, it picks:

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
