# The ffmpeg Download Channel

> [!NOTE]
> This page describes **Compressarr 2.2** (currently in beta). ffmpeg support, and this setting,
> don't exist in Compressarr 2.1.

Compressarr 2.2 can use **ffmpeg** as an optional second encoder next to HandBrake. A lane only uses
it if you pick *ffmpeg* as that lane's encoder on the **Lanes** page - until then nothing changes.

You don't have to find and install ffmpeg yourself: on the **Encoder** page, **Check/Install** can
download a copy into Compressarr's own folder (after telling you exactly what it is, how big it is
and where it comes from - it never downloads without asking, and needs no administrator rights).

The **download channel** decides *which* ffmpeg that button gets.

## Stable and Latest

| Channel | What it is | Good for |
|---|---|---|
| **Stable** (the default) | The newest **numbered release** of ffmpeg - 9.0 today. It receives bug fixes only. When ffmpeg publishes 9.1, 10.0 and so on, Stable follows to the newest one. | Almost everyone. Encodes behave the same from one update to the next, and a problem you report is easy to reproduce, because "ffmpeg 9.0" means the same thing on every machine. |
| **Latest** | The **development build**, rebuilt every day from ffmpeg's newest code. | Trying the newest encoders and options before they reach a release. Behaviour can change without notice. |

Both come from the free, well-known **BtbN FFmpeg-Builds** project on GitHub (the GPL build, which
includes the x265, SVT-AV1 and NVENC encoders). The download is checked against the checksum GitHub
publishes for it before anything is installed, and only ffmpeg, ffprobe and the license file are
kept.

You can tell them apart in the **Detected** line on the Encoder page and on the About page: a Stable build
shows a release number (9.0), while a Latest build shows a long development id such as
`N-127252-ga25ba44c0c-20261008`.

## Updating and switching

On the **Encoder** page, **Check/Install** does one of these, always asking before it downloads anything:

- no ffmpeg yet: offers one already on your computer, or the download;
- ffmpeg Compressarr installed, with a newer build on your channel: offers to download and update;
- ffmpeg Compressarr installed from the other channel: offers to switch (see below);
- otherwise: tells you ffmpeg was found and works.

## Changing the channel

The channel setting lives under **Advanced**, so it stays out of the way unless you want it.

1. On the **Encoder** page, click **Advanced** in the top bar.
2. In the ffmpeg card, pick **Download channel**: *Stable* or *Latest*.
3. Click **Save**.
4. Click **Check/Install**.

Changing the channel does **not** touch the ffmpeg you already have. It only decides what the next
download is. If Compressarr notices that the ffmpeg it installed came from the *other* channel, it
says so and offers to download the one you've selected and switch over:

> The ffmpeg Compressarr installed came from the Latest (development) channel, but Stable 9.0 is
> selected. Download the Stable 9.0 build and switch to it?

You can say no and carry on with what you have.

If you turn Advanced back off while *Latest* is selected, the Encoder page keeps a plain line under
**Detected** - "Download channel: Latest (development build)" - so a setting that's still in effect
is never hidden from you. Stable is the default and needs no mention.

> [!TIP]
> Switching only replaces ffmpeg itself. Your lanes, profiles and settings are untouched. Don't
> switch while an ffmpeg encode is running - Windows can't replace a program that's in use.

## Checking for a newer build

The **About** page has an ffmpeg card with its own **Check for Updates** button, like the one for
HandBrakeCLI. It follows the channel you've selected:

- **You're up to date** - this is the newest build on your channel.
- **A newer build is available** - press **Check/Install** on the Encoder page and it offers to download and
  install it. There's no hurry on Stable; Latest gets a new build every day.
- **This ffmpeg came from the other channel** - you've selected one channel but installed from the
  other (see above).
- **This ffmpeg wasn't installed by Compressarr** - for example one you installed yourself. Compressarr
  can only compare builds it installed (ffmpeg's own version is a commit id, not a number), so it just
  shows you the newest build instead.

## If you were on an earlier 2.2 beta

Betas 4 and 5 always downloaded the **Latest** (development) build. After updating, your existing
ffmpeg keeps working exactly as before - nothing is replaced automatically. The Check for Updates
button will tell you it came from the Latest channel and that Stable is selected. To move to Stable,
use **Check/Install** and accept the offer; to stay on Latest, turn on **Advanced**, choose *Latest*
and **Save**.

## What's next

- **[Advanced Options](Advanced-Options)** - what else the Advanced button reveals.
- **[Understanding Lanes](Understanding-Lanes)** - choosing the encoder for a lane.
