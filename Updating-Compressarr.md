# Updating Compressarr

## The automatic indicator

Compressarr checks GitHub once a day for a newer release. If one is available, a small update icon
quietly appears in the toolbar at the top of every page — you don't need to go looking for it.
Clicking that icon takes you straight to the new release on GitHub.

## Stable or beta updates

**Settings > Updates** chooses which releases the update check offers:

- **Stable releases only**: real releases, as always. (This becomes the default again when 2.2 is released.)
- **Stable and beta releases** (the default during the 2.2 betas): the newest version of any kind. A beta counts as newer than an older stable, so someone on 2.1.x is offered a 2.2 beta, and someone on a 2.2 beta is offered 2.2.0 when it is released (and never told to go back to an older stable).

Beta builds are test versions: they have the newest features and can have bugs. Changing the setting re-checks right away.

## The About page

You can also check manually any time from the **About** page in the sidebar, which also shows
your current Compressarr version and your installed HandBrakeCLI version.

![The About page, showing version info and Check for Updates buttons](images/about-page.png)

- The top **Check for Updates** button checks for a newer version of Compressarr itself.
- The second **Check for Updates** button (under HandBrakeCLI) checks whether a newer version of
  HandBrake is available separately.
- **In Compressarr 2.2 (beta)**, a third card checks ffmpeg the same way, following your chosen
  download channel. See **[The ffmpeg Download Channel](ffmpeg-Download-Channel)**.

## How to actually update

Updating Compressarr uses the exact same steps as installing it the first time:

1. Go to **[Installation](Installation)** and download the newest installer from the
   [Releases page](https://github.com/Compressarr/Compressarr/releases).
2. Run it, the same way you did originally.

You do **not** need to uninstall the old version first, and you won't lose your Lanes, settings,
or history — all of that lives outside the installer's own folder, specifically so an update can
never overwrite it. If you'd like extra peace of mind before updating anyway, take a fresh backup
first — see **[Backups & Restore](Backups-and-Restore)**.

## What's next

That covers the whole wiki! Head back to **[Home](Home)** any time you need to find a page again.
