<p align="center">
  <img src="images/logo.png" width="96" alt="Compressarr logo">
</p>

# Welcome to the Compressarr Wiki

Compressarr watches folders on your computer, automatically shrinks video files down to a much
smaller size using [HandBrake](https://handbrake.fr/), and files the result into a neatly
organized library — all on its own, with no clicking required once it's set up.

If you've ever used Sonarr or Radarr, think of Compressarr as sitting right after them in the
chain: Sonarr/Radarr grabs a show or movie for you, Compressarr compresses it and puts it where
your media server (Plex, Jellyfin, Emby, etc.) expects to find it. You get the same shows and
movies using a fraction of the disk space, with no extra effort on your part.

This wiki is written for people who are **new to Compressarr** — you don't need to know anything
about video encoding, command lines, or programming to follow it. Every page includes real
screenshots of the app so you always know what you should be looking at.

> [!NOTE]
> Compressarr contains no AI or machine learning at runtime. Movie/TV detection, file matching,
> and renaming all run on plain, inspectable regex pattern matching — the same deterministic
> logic every time, nothing generative involved.

## Where to start

If this is your first time here, read the pages in this order:

1. **[Installation](Installation)** — downloading and installing Compressarr
2. **[First-Time Setup](First-Time-Setup)** — the one-time setup every new install needs
3. **[Understanding Lanes](Understanding-Lanes)** — telling Compressarr which folders to watch
4. **[Understanding Presets](Understanding-Presets)** — what the two built-in quality presets do
5. **[The Monitor Page](The-Monitor-Page)** — starting Compressarr and watching it work

Once you're up and running, these pages are here whenever you need them:

- **[The Scheduler Page](The-Scheduler-Page)** — run encodes at a gentler priority by day, or only at night
- **[Encoders and Profiles](Encoders-and-Profiles)** — HandBrake, the optional ffmpeg encoder, and the profiles that define every encode
- **[Settings Reference](Settings-Reference)** — what every setting on the Settings page does, including the web login and API keys
- **[Renaming Files with TMDB](Renaming-Files-with-TMDB)** — tidy messy file names without buying FileBot, and fix a wrong match from the queue
- **[Notifications](Notifications)** — getting a message on your phone/Discord/Slack/etc. when a run finishes
- **[Configuration File Reference](Configuration-File-Reference)** — what is in the settings file, for people who want to look
- **[History Page](History-Page)** — your compression stats over time, and how to read a report
- **[Backups & Restore](Backups-and-Restore)** — protecting your setup, and moving it to a new PC
- **[API and Automation](API-and-Automation)** — the Automation API (`/api/v1`): every call, field and example, for scripts and dashboards
- **[Home Assistant Integration](Home-Assistant-Integration)** — a live stats card on your HA dashboard, and holding the queue while the TV is on, using Compressarr API keys
- **[Troubleshooting](Troubleshooting)** — the handful of things people actually get stuck on
- **[Updating Compressarr](Updating-Compressarr)** — keeping Compressarr up to date

More:

- **[The Preset Catalog](The-Preset-Catalog)** — extra encoding profiles you can add without a new release
- **[Advanced Options](Advanced-Options)** — the Advanced button in the top bar and what it reveals
- **[The ffmpeg Download Channel](ffmpeg-Download-Channel)** — Stable vs Latest ffmpeg, and how to switch
- **[Dolby Vision & HDR10+ with ffmpeg](Dolby-Vision-and-HDR10-Plus-with-ffmpeg)** — what happens to those files, and the three choices

## The short version, if you're in a hurry

1. Install Compressarr and point it at your `HandBrakeCLI.exe` (or let it download one for you).
2. Create a **Lane** — one Input folder to watch, and where the finished files should end up.
3. Click **Start Monitoring**.
4. Drop a video file into the Input folder. Compressarr notices it, compresses it, and moves the
   result to your library. That's the whole loop.

Everything else in this wiki is filling in the details around that simple loop.

---

*Compressarr is free, open-source software. If it's saving you disk space, consider visiting the
Donate page (the small heart icon at the bottom of the sidebar in the app) to help keep it going.*
