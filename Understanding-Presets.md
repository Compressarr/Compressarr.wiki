# Understanding Presets

Compressarr ships with two ready-made HandBrake presets, installed via **Install/Merge Presets**
on the [First-Time Setup](First-Time-Setup) page and picked per Lane on the
[Understanding Lanes](Understanding-Lanes) page. This page explains what each one actually does,
so you can pick the right one for a Lane instead of just guessing from the name.

## Compressarr SD-HD

The general-purpose, everyday preset. Good for most TV shows and movies up to 1080p.

- **Video**: H.265 (HEVC), 10-bit color, encoded at a constant-quality setting tuned for a strong
  balance between file size and visual quality — noticeably smaller than the original without
  being obviously worse to look at. Uses a fairly quick encoder speed setting, so it doesn't take
  forever per file.
- **Audio**: Re-encoded to Dolby Digital Plus (E-AC3), keeping surround sound up to 5.1 channels (E-AC3 cannot carry 7.1, so a 7.1 source is mixed down to 5.1)
  if the source has it. Only keeps one audio track (the first matching one), so a source with
  multiple audio tracks — commentary, other languages — won't carry all of them over. Falls back
  to AAC automatically if E-AC3 isn't possible for that track.
- **Also does**: Automatically crops black bars, keeps English subtitle tracks, and preserves
  chapter markers. Output is MKV.

H.265 is widely supported — it plays natively on pretty much every modern TV, streaming box, and
media server app, which makes this the safe default for a general library.

## Compressarr UHD AV1

Built specifically for actual 4K/UHD source files, where the originals are enormous and squeezing
out every bit of extra compression matters more.

- **Video**: AV1, 10-bit color. AV1 is a newer codec than H.265 that can hit noticeably smaller
  files at the same visual quality — but it's slower to encode, and needs a reasonably modern
  device or media server to play back smoothly.
- **Audio**: Passthrough by default — every audio track (commentary, other languages, all of them)
  is copied as-is, untouched, instead of being re-encoded — including formats like TrueHD or
  DTS-HD. Only falls back to re-encoding a track as E-AC3 if it genuinely can't be copied.
- **Also does**: Same as SD-HD — auto-crop, English subtitles, chapter markers, MKV output.

Keeping the original audio intact matters more here because UHD sources are the ones most likely
to have a high-end surround track worth preserving exactly as the source shipped it.

## Which one should I use?

- **Compressarr SD-HD** for a normal mixed library of TV and movies, or anything you want to be
  sure will play smoothly on older or less powerful devices.
- **Compressarr UHD AV1** specifically for genuine 4K/UHD content, when you want the smallest
  possible result and your playback devices can handle AV1.

Nothing stops you from using either preset for either Content Routing category (Movie or TV) on a
Lane — these are just the two Compressarr installs for you out of the box. If you have your own
custom HandBrake presets already, they show up as options too.

## What's next

Head back to **[Understanding Lanes](Understanding-Lanes)** to assign these to a Lane's Movie/TV
routing, or see **[Settings Reference](Settings-Reference)** for everything else on the Settings
page.
