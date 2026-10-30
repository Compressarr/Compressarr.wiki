# Encoders and Profiles

Compressarr can encode with **HandBrake** (the default) or, optionally, **ffmpeg**, and every encoding recipe is a **profile** you can see and edit. This page covers the Encoder page, the Profiles page, ffmpeg and the built-in profiles. For what the two built-in profiles are good for, see [Understanding Presets](Understanding-Presets).

## The Encoder page

![The Encoder page](images/encoder-page.png)

Where Compressarr's encoding tools are set up. (In 2.1 and earlier the HandBrake fields lived on Settings.)

- **At a glance** - whether HandBrake and ffmpeg are found, their versions, how many profiles each
  has, and which lanes use each.
- **HandBrake** - the `HandBrakeCLI.exe` path (**Check/Install** finds an existing copy or
  downloads one into Compressarr's own folder, after checking it against the SHA-256 GitHub publishes for it - with none, or a mismatch, nothing is installed) and **Extra CLI options** added to every HandBrake
  encode. There is no presets.json path any more: HandBrake is handed Compressarr's own profiles.
- **ffmpeg (experimental)** - see [ffmpeg](#ffmpeg-experimental) below.

## The Profiles page

![The Profiles page](images/profiles-page.png)

Every encoding profile Compressarr has, for both encoders: the **built-ins** that ship inside the
app (locked - a lock icon, and they can't be edited or deleted) and **your own**. Each row shows the
encoder, container, video and audio summary, and which lanes use it.

- **View / Edit** opens the profile's editor; **Duplicate** copies any profile (a built-in becomes
  your own); **Delete** removes one of yours (refused while a lane or a queued file still uses it);
  renaming a profile updates every lane and queued file that uses it.
- **New HandBrake profile / New ffmpeg profile** start from a copy of any existing profile.
- **Import...** (HandBrake profiles) copies presets into Compressarr from **an installed HandBrake**
  (it reads its `presets.json` - only read, never written) or **any HandBrake presets file** (the
  `.json` from HandBrake's *Presets -> Export*, a shared preset, ...). You pick which ones; a name
  that's already used can be kept alongside (" (imported)"), replace yours, or be skipped.
  Built-ins are never replaced.
- **Duplicate as ffmpeg...** turns a HandBrake profile into the closest ffmpeg profile and lists
  what ffmpeg couldn't carry over (denoise/sharpen filters, resizing, burn-in, ...).

The **HandBrake editor** shows the settings that matter - container, encoder, quality (RF or
bitrate), speed, profile/level/tune, frame rate, deinterlace, crop, audio language/track rules and
pass-through list, bitrate and mixdown, subtitles and chapters - with the exact command shown
beside it. Everything the editor doesn't show (extra picture filters, per-track audio settings, ...)
is **kept exactly as stored**; a save with no changes leaves the profile byte-for-byte as it was.

More profiles can be added without a new Compressarr release from [The Preset Catalog](The-Preset-Catalog) (**Import > From Catalog**).

Where they live: built-ins inside the app; yours in `%AppData%\Compressarr\Profiles\`
(`handbrake-profiles.json`, `ffmpeg-profiles.json`) - included in backups and in Export config.
For every HandBrake encode Compressarr hands HandBrake one generated file
(`Profiles\handbrake-active.json`: built-ins plus yours), rewritten only when it is missing or
different. HandBrake's own presets file is never touched.

## ffmpeg (experimental)

ffmpeg is an **optional second encoder**: nothing changes until you pick **ffmpeg** as a lane's
**Encoder** on the Lanes page. It is labelled experimental because it will not produce
byte-identical output to HandBrake (similar codec settings give similar, not identical, size and
quality), and it has had far less real-world use.

- **Setup** - on the Encoder page, **Check/Install** first looks for an ffmpeg already on this
  computer; if there isn't one it offers a managed download (BtbN's GPL build from GitHub, a few
  hundred MB) after telling you the name, size and source. The download is verified against the
  SHA-256 GitHub publishes for it and unpacked into Compressarr's own folder - only `ffmpeg.exe`,
  `ffprobe.exe` and the license are kept. The card also shows what your build can do (x265,
  SVT-AV1, NVENC, ...), and the Profiles page flags any profile your build can't run.
- **Profiles** - three built-ins mirror the HandBrake ones (**Compressarr SD-HD**, **Compressarr
  UHD AV1**) plus **HEVC NVENC (fast)** for NVIDIA GPUs. A profile is structured data: encoder and
  speed, quality (CRF or bitrate), pixel format, deinterlace (*auto* only when the file is flagged
  interlaced), crop (*auto* samples the file for black bars), audio language order and
  first/all tracks, *pass through when the format is ticked, otherwise encode*, subtitle rules,
  chapters. Track selection works like HandBrake's: walk the language list in order; `und` matches
  an untagged track and `any` matches everything; if nothing matches, the first audio track is
  kept rather than none. MP4 can only hold text subtitles - picture subtitles (PGS, DVD) are
  dropped and the preview says so.
- **Preview decisions** (in the editor) reads a real file with ffprobe and shows, per track, what
  would be copied, encoded or dropped and why - plus deinterlace, crop, HDR, and the exact command.
- **Safety net** - after ffmpeg exits, the finished file is read back and its **length must match
  the source**. A truncated result (a corrupt source, a full disk) is reported as **ERROR 111** and
  the original is left alone.
- **Dolby Vision / HDR10+** - stock ffmpeg would silently drop that dynamic metadata, so such a
  file goes to **HandBrake** using the ffmpeg profile's *HandBrake profile for Dolby Vision /
  HDR10+ files* (the built-ins point at their HandBrake namesakes). With no fallback profile, or
  HandBrake missing, the file is **refused** (ERROR 112) and left untouched. Ordinary HDR10 is
  handled by ffmpeg itself (colour information and mastering-display data are carried over).
- **Report and Monitor** show which encoder encoded each file ("ffmpeg", or "HandBrake (Dolby
  Vision fallback)"); a lane whose encoder isn't installed is skipped with **ERROR 113** without
  stopping your other lanes.
- Scheduler priority, pause/resume and abort work for ffmpeg exactly as for HandBrake.

## Built-in profiles

Compressarr ships with two of its own HandBrake profiles, built into the app (see the
[Profiles page](#the-profiles-page)) - they're what the sample lanes above use for TV profile / Movie
profile. ffmpeg has counterparts of the same names, plus an NVENC one.

**Compressarr SD-HD** - for standard and HD sources. Encodes to H.265 (x265, 10-bit, Main10
profile) at a constant quality slider of 24, using the "veryfast" encoder preset with two-pass
encoding (turbo first pass). Audio is mixed down to E-AC3 (Dolby Digital Plus) at 512 kbps,
supporting up to 7.1 channels. Also auto-crops black bars, keeps English subtitles, and
preserves chapter markers.

**Compressarr UHD AV1** - for 4K/UHD sources. Encodes to AV1 (SVT-AV1, 10-bit, Main profile) at
a constant quality slider of 30, encoder preset 4 (tuned for PSNR), with two-pass encoding
(turbo first pass). Audio tracks are copied through as-is where possible, falling back to E-AC3
at 640 kbps otherwise. Same auto-crop, English subtitles, and chapter markers as above.

In testing, both presets have achieved size reductions of **70-80% or more**, depending heavily on
the source file's original bitrate, resolution, and codec - an already efficiently-encoded
source will see smaller savings than a large, lightly-compressed one.

See also: [Dolby Vision & HDR10+ with ffmpeg](Dolby-Vision-and-HDR10-Plus-with-ffmpeg), [The ffmpeg Download Channel](ffmpeg-Download-Channel) and [Advanced Options](Advanced-Options).
