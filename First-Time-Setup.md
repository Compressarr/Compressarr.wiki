# First-Time Setup

> [!NOTE]
> This page describes **Compressarr 3.0**. If you used 2.1, the setup is shorter: there is no "install presets" step any more,
> because Compressarr's own profiles are built in.

After [installing Compressarr](Installation) and opening the Web UI for the first time, there is just **one thing** to take care
of before you can start compressing anything: telling Compressarr where HandBrake is.

## What is HandBrake, and why does Compressarr need it?

Compressarr doesn't do the actual video compression itself — it hands that job off to
[HandBrake](https://handbrake.fr/), a well-known, free, open-source video conversion program.
Specifically, it uses HandBrake's command-line tool, `HandBrakeCLI.exe`. Compressarr's job is
everything *around* that: watching folders, deciding what to compress and with which settings,
and filing the finished result away neatly. Think of HandBrake as the engine, and Compressarr as
everything else in the car.

## Point Compressarr at HandBrakeCLI

If HandBrake isn't set up yet, the **Monitor** page shows a red banner, "Finish setting up", with a link to the **Encoder** page.
You can also open **Encoder** from the sidebar at any time.

In the **HandBrakeCLI** card:

- **If you already have HandBrake installed**, click **Check/Install**. Compressarr looks in the usual install locations and fills in the
  path automatically if it finds one.
- **If you don't have HandBrake installed yet**, click **Check/Install** anyway — Compressarr can download and install a copy of
  HandBrakeCLI for you, after telling you exactly what it is and where it comes from.

You'll know it worked when the path shows a real file location and the banner on the Monitor page goes away.

## The profiles are already there

Compressarr comes with its own ready-made quality profiles (like **Compressarr SD-HD**, the everyday default), built in, so there is nothing to
install or merge. When you add a Lane, its Movie and TV profiles start out as **Compressarr SD-HD**, so you can use it as it is. You can
change a lane's profile at any time on the **Lanes** page, and the **Profiles** page lists everything available.

## That's the whole one-time setup

The only thing left is telling Compressarr *which folders* to watch and *where* the finished files should go — that's what a **Lane** is,
and it's covered next.

## What's next

Continue to **[Understanding Lanes](Understanding-Lanes)** to set up your first watched folder.
