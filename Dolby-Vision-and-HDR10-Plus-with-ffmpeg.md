# Dolby Vision and HDR10+ with ffmpeg

> [!NOTE]
> This page describes **Compressarr 2.2** (currently in beta). ffmpeg support doesn't exist in Compressarr 2.1.

Some 4K files carry extra "dynamic" HDR information on top of ordinary HDR10: **Dolby Vision** or **HDR10+**. ffmpeg's
H.265 and AV1 encoders cannot carry that information through, so a file encoded with ffmpeg loses it. HandBrake can keep it.

Compressarr never lets that happen by surprise. What it does with such a file on an **ffmpeg lane** is a choice you make on
each ffmpeg profile.

## The three choices

Open **Profiles**, pick an ffmpeg profile (duplicate a built-in one first if you want to change it), and look at
**Dolby Vision & HDR10+**. The setting is called **When a file has Dolby Vision or HDR10+**.

| Choice | What happens to the file |
|---|---|
| **Refuse it** (the default, and what every built-in profile does) | Nothing is encoded. The file is left exactly where it is and shows up in the report as an **ERROR 112**. Your original is never replaced. |
| **Encode it with a HandBrake profile** | The file is handed to the HandBrake profile you choose, which keeps the Dolby Vision / HDR10+ information where its encoder can carry it. |
| **Encode it anyway, without Dolby Vision / HDR10+** | ffmpeg encodes the file and the dynamic information is lost. The result is plain HDR10 and **replaces your original**. |

Ordinary HDR10 (without Dolby Vision or HDR10+) is handled by ffmpeg itself and is not affected by any of this.

### Why "Refuse" is the default

Handing a file to a HandBrake profile you didn't choose could re-encode it with settings you never picked and replace the
original. Refusing leaves the decision with you: the report tells you which files were skipped, and you decide whether to
choose a HandBrake profile, encode them anyway, or process them in a HandBrake lane.

### "Encode anyway" in detail

- Choosing it asks you to confirm, because the original is replaced by a version without Dolby Vision / HDR10+.
- The output keeps the file's **HDR10 base layer**. Most Dolby Vision movies have one, so they still look right on an HDR10
  TV, just without the Dolby Vision enhancement. HDR10+ files always have an HDR10 base layer.
- **Dolby Vision profile 5 files are still refused.** That profile has no HDR10 base layer; without the Dolby Vision data the
  picture comes out with wrong colours (a purple and green cast). Compressarr checks the file and reports it as ERROR 112 with
  that reason, so it never produces a damaged picture.
- A HandBrake profile named on the same ffmpeg profile always wins. If that HandBrake profile is missing or HandBrake isn't
  installed, the file is refused, not quietly encoded without Dolby Vision.
- Every such file is marked in the report, in the encoder tag next to the profile name: *ffmpeg (Dolby Vision dropped)* or
  *ffmpeg (HDR10+ dropped)*, and the run log says so too.

## Checking before you run

On the ffmpeg profile's editor page, **Preview decisions for a file** reads a real file and tells you what the profile would do
with it, including a red note for Dolby Vision or HDR10+: refused, sent to HandBrake, encoded anyway (plain HDR10), or refused
because it is a profile 5 file.

## What the ERROR 112 message says

On the report, hovering the badge explains it. In the run log and the file's row you'll see a line like:

> Dolby Vision dynamic metadata would be lost by ffmpeg, and the profile has no HandBrake fallback preset - the file was left alone.

## Keeping Dolby Vision

If you want Dolby Vision or HDR10+ kept, use a **HandBrake lane** for those files (HandBrake's own profiles keep it where the
encoder supports it), or choose a HandBrake profile on the ffmpeg profile.

## What's next

- **[Understanding Presets](Understanding-Presets)** - what the built-in profiles do.
- **[The ffmpeg Download Channel](ffmpeg-Download-Channel)** - which ffmpeg Compressarr downloads.
