# Renaming Files with TMDB

> Added in Compressarr 3.2.

If you don't run Sonarr or Radarr, the files that land in a Lane's Input folder are often named however they came off the internet:
`Mission.Impossible.Fallout.2018.1080p.BluRay.x264-GRP.mkv`. Compressarr can tidy those names before it scans the folder, so a movie
is filed as `Mission Impossible - Fallout (2018)` and an episode as `Breaking Bad (2008) - S01E01 - Pilot`. There are two ways to do it:

- **FileBot** (the original option, see [Settings Reference](Settings-Reference#file-name-processing-optional-filebot-integration)) hands the files to the FileBot program, which you have to buy.
- **The built-in TMDB renamer** (this page) looks the files up on [The Movie Database](https://www.themoviedb.org/) itself. There is nothing to buy or install, only a free TMDB key.

You use one or the other, never both: turning one on turns the other off. If Sonarr or Radarr already name your files, you don't need either.

> [!NOTE]
> Like the rest of Compressarr, this uses plain rules, not AI. The same file name gives the same answer every time, and a file Compressarr is not sure about is **left alone**, never guessed at.

## Turning it on

1. Get a free TMDB API key (see the steps under **Queue Posters** on the [Settings Reference](Settings-Reference#queue-posters-optional)) and enter it there. The renamer uses that same key.
2. On the Settings page, turn on **Rename with TMDB**. Use **Preview Renames** first if you like: it shows, for the first 40 files of every lane, what each would be called, and changes nothing.
3. Save. From then on, every pass renames the files in each Lane's Input folder just before Compressarr scans it.

| Setting | What it does |
|---|---|
| **Rename with TMDB** | The switch. Turning it on turns **FileBot Enabled** off. |
| **Language** | The language TMDB gives titles and episode names in, as a language tag: `en-US` (the default), `de-DE`, `fr-FR`. |
| **TV episode numbering** | `S01E02` or `1x02`. |
| **Add the TMDB id to movie names** | Adds Plex's tag, e.g. `Heat (1995) {tmdb-949}.mkv`, so Plex and Jellyfin match the film without guessing. TV episodes never get it (it belongs on a show's folder). |

A **Videos lane** is never renamed: its files are not films or shows.

## What it reads from a file name

Compressarr finds the title, the year, and for a show the season and episode, ignoring everything that only says how the file was made (`1080p`, `BluRay`, `x265`, a `[group]` tag).

- **A movie needs a year.** `Heat.1995.720p.mkv` and `Heat (1995).mkv` work; `Heat.mkv` does not, because a bare title matches the wrong film too often. If the year is missing from the file name but the file sits in a folder called `Heat (1995)`, the folder's year is used (only when the folder is the same film).
- **A show needs a season and episode** such as `S02E03` or `2x03`. A file holding two episodes (`S01E01E02`, `S03E04-E05`) is understood. A file named only `S01E01.mkv` takes its show from the folder it is in (a `Season 01` folder is looked through).
- **`US` / `UK` and similar tags** after a show's name (`The.Office.US.S02E03`) pick the show from that country, since TMDB has more than one *The Office*.

## How sure it has to be

A candidate is accepted only when it is clearly the one. Each result TMDB returns is scored on its title (an exact match beats one that only matches once a leading "The" is ignored) and its year (the same year beats a year out by one, which is allowed because release dates differ by country; two years out is not a match). The best result wins only if it stands **alone** at the top.

Anything else leaves the file exactly as it was and marks it **Unmatched** on the Monitor page: no film or show of that title, more than one that fits equally (a show called *Doctor Who* has three), no year on a movie, an episode TMDB does not have. You then decide, with **Match** (below).

## What the new name looks like

| Kind | New name |
|---|---|
| Movie | `Title (Year).ext`, e.g. `Heat (1995).mkv` |
| Episode | `Show (Year) - S01E02 - Episode Title.ext`, e.g. `Breaking Bad (2008) - S01E02 - Cat's in the Bag.mkv` |
| Two episodes in one file | `Show (Year) - S01E01-E02 - First Title + Second Title.ext` (or `1x01-02` with the other numbering) |

- The name is made safe for any file system: a colon is dropped (`Mission: Impossible - Fallout` becomes `Mission Impossible - Fallout`), a slash becomes a hyphen (`Face/Off` becomes `Face-Off`), TMDB's `·` becomes a plain hyphen (`WALL-E`), and characters no file name can hold are removed.
- A Plex edition tag already on the name (`{edition-Director's Cut}`) is kept.
- The file is renamed **in the folder it is in**. Moving it into your library is still done by the Lane, as always.
- **Subtitles and the other companion files** that go with the video (`Heat.en.srt`, `Heat.nfo`) are renamed with it, so they stay matched.
- **Nothing is ever overwritten.** If the new name is already taken, the file is left as it is. A file that already has the right name is simply left alone.

A file whose name already carries a `{tmdb-...}` tag, or that you matched by hand, is never looked up again.

## When something is wrong

- **No key**: the renamer does nothing, the lane runs as usual, and the report shows **ERROR 115** (TMDB key missing).
- **TMDB rejects the key**: nothing is renamed, and the log says so. Check the key under Queue Posters.
- **TMDB can't be reached**: the files not yet looked up are left alone and tried again on the next pass. They are **not** marked Unmatched, because nobody knows yet.
- A rename that fails (a locked file) is logged and tried again on the next pass.

Lookups are remembered for six hours while Compressarr runs, so a season of one show costs one search.

## Unmatched files: Match, Fix match, Restore, Leave as is

A file the renamer could not place shows an amber **Unmatched** badge. Open its **⋮** menu on the [Monitor page](The-Monitor-Page):

- **Match…** opens a dialog that searches TMDB for you. It starts from what the file name says (change the title, year or Movie / TV show choice and search again), lists the results with their poster, year and a short description, and renames the file to the one you pick. For a show you also confirm the **season and episode** (filled in from the file name). The file keeps its place in the queue, its skip and its profile.
- **Also match the other waiting episodes of this show**: for a show, the dialog offers to apply your choice to the other waiting episodes of it: those left Unmatched, put back by hand, renamed automatically (they may be wrong too), or already matched to the same title you are fixing. An episode you matched by hand to a *different* title is never touched. Your choice is also remembered, so later episodes of that show are renamed the same way automatically.
- **Fix match…** shows on every other waiting video, so a wrong match can be put right whether or not Compressarr renamed the file (a name that already looked right, or a file you chose to Leave as is, can still be the wrong film). On a file that was renamed (by this renamer, by a Match, or by FileBot) it opens the same dialog, starting from the file's **original** name, with the current match marked; on any other it starts from the name the file has now. Pick the right one, and if a whole show was matched wrongly in one go, tick the box to correct the rest of it too.
- **Restore original name** (in the Fix match dialog) puts the file back to the name it first had, and its subtitles with it. It becomes Unmatched again, the renamer leaves it alone from then on, and the choice that led to it is forgotten. (A file that FileBot moved into another folder can't be restored from here; put it back by hand.)
- **Leave as is** clears the Unmatched badge without renaming: this file is not something TMDB knows (a home video, say). It's also in the menu by itself, so it works without a TMDB key.

A match you make by hand is never overruled by the automatic renamer. **Match** and **Fix match** need the TMDB key, and only work on files that are waiting in the queue (not the one being encoded right now, and not one that already finished and was moved into your library). They work whichever of FileBot and the TMDB renamer is on. The pictures in the dialog come through Compressarr, so your browser never talks to TMDB directly.

> [!TIP]
> If you rely on FileBot too, remember that its next pass can rename a file again in its own style, including one you matched by hand. The TMDB renamer never does that.

## Do not process unmatched files

By default an Unmatched file is encoded under the name it has. If you would rather nothing is compressed and filed under a wrong or messy name, turn on **Do not process unmatched files** (Settings, on its own **Unmatched Files** card; it covers FileBot and TMDB alike).

An Unmatched file then stays in the queue, dimmed and marked **Held**, like a skipped one: the rest of the queue carries on around it. It is released as soon as you **Match** it or choose **Leave as is**. **Restore original name** puts it on hold again. While TMDB can't be reached, the files it could not look up also wait that one pass.

This setting only holds files the renamer flagged. If the renamer itself is switched off, or has no key, nothing is flagged and nothing is held (the report and the Settings page already warn about a missing key).

## What is sent to TMDB

Only the **title, year and season** read from a file name (and the TMDB id you picked) are sent, never a file path, folder, size or anything else. Poster pictures are fetched through Compressarr from TMDB's image server.

> This product uses the TMDB API but is not endorsed or certified by TMDB.

## What it doesn't do (yet)

- Daily shows named by date (`Show.2023.01.10`) are not looked up: they show as Unmatched.
- No special handling for anime numbering, and TMDB's alternative episode orders are not used.
- No matching by what is inside the file (FileBot can compare file hashes and run times; this only reads the name). If a name gives too little to go on, use **Match**.

For problems, see [Troubleshooting](Troubleshooting#the-tmdb-renamer-renamed-nothing).
