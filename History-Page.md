# History Page

The **History** page shows how much space Compressarr has actually saved you over time, and gives
you access to every individual run report.

![The History page, showing rolling totals and the Reports table](images/history-page.png)

## Overview

At the top, the **Overview** card shows a row of stat cards and, below them, a rolling breakdown — Today, Last 7
Days, Last 30 Days, Last Year, and All Time — of how many files were processed, the total size
before and after compression, how much was saved, and how long it took.

**Period.** The buttons next to the word Overview choose which period the cards describe: **All time** (the
default), **Last year**, **Last 30 days**, **Last 7 days** or **Today**. The matching row of the table is
highlighted, and clicking a row of the table chooses its period too.

**Stat cards.** The default cards are:

| Card | What it shows |
|---|---|
| Total Runs | How many runs there were in the period, and the latest run number. For Today the little chart shows the last 24 hours in eight three-hour blocks (a run counts in the block it finished in), so it can include runs from late yesterday |
| Files Compressed | The file count, with a bar splitting movies from TV episodes |
| Best Month | The month with the most space saved (Best Week for 30 days, Best Day for 7 days, Best Run for Today) |
| Time Spent Encoding | The total encoding time, and the average per file |
| Clean Runs | The share of runs with no errors or warnings, with a green / orange / red bar |

The **Stats** button on the toolbar opens a list where you can choose which cards to show. Besides the defaults it offers
**Space Saved**, **Movies vs TV**, **Average Saved / File**, **Biggest Run**, **Active Days**, **Redirected Files**,
**Busiest Lane**, **HandBrake vs ffmpeg**, **Passed Through**, **Most Used Profile** and **Average Speed**.
Your choice is remembered in this browser, and the cards always fill their rows evenly whatever the number. You can also put the cards in the order you like: hover a card, then drag it by the dots on its top edge (or Tab to the dots and press the arrow keys). A stat you add from the list goes last, and **Reset to defaults** in the list restores the original selection and order. Only these top cards move; the table and **History at a glance** below them stay put.

The last five record what each run was made of: the lane that handled each file, the tool that produced it (HandBrake or ffmpeg; a
file an ffmpeg lane hands to HandBrake for Dolby Vision counts as HandBrake), how many were passed through (copied, not re-encoded)
and the profile that encoded it (a passthrough has none). **Average Speed** is the encoders' own running frames-per-second figure,
combined into one rough number per run and weighted by how long each run took; it is a good indication, not a measurement. Runs from
before these were recorded show as "not recorded" and are left out of the percentages rather than guessed.

Runs in which every file failed and nothing was produced are not counted in any of the cards or the table.

Movies and TV episodes are counted separately from the version that added them. Older runs show as "not split",
so the split fills in as new runs are recorded.

**History at a glance.** Below the table, a second group always covers the whole history, whichever period is
chosen: a ring of the space saved, a bar chart of space saved per week, and a ribbon of the last 48 runs (green for clean,
orange for a warning, red for an error; each links to its report while the report still exists).

## Reports

Below that, the **Reports** table lists every individual run, newest first, with its own file
count, before/after size, and percent saved. Click any date link to open that run's full HTML
report in a new tab.

A run's row is highlighted **red** if it had at least one error, or **yellow** if it completed but
had a warning (like a companion subtitle file that couldn't be moved) — so a problem run is
noticeable at a glance without having to open every single report. The sidebar also shows small
count badges next to **History** for the same reason.

## Reading a report

Each report is a self-contained page you can open, save, or share on its own. It shows:

- How many files were processed, and the total space saved, for that run
- A breakdown by Lane, listing every file with its before/after size and percent saved
- Any errors or warnings for that run, with a "Full Details" link to the exact HandBrake log for a
  file if something went wrong

A close button in the upper-right corner closes the report - most useful when Compressarr is
running as an installed app (PWA), which has no browser chrome of its own to close a tab with.

![A sample Compressarr HTML report](images/sample-report.png)

*(This particular example is representational test data, not a real film — your own results will
depend on your source files, hardware, and chosen preset.)*

### Save, Share and the trash can

A report opened in the browser has **Save** (downloads it as a file) and **Share**: *Copy link* (it only works for people who can reach your Compressarr), *Share with an app* (when the
browser offers it), *Email a summary*, **Save a copy without file names** and **View without file names**. That copy replaces every file name, path and message with "Removed" and keeps the
counts, sizes, savings, error codes and profiles, which is what support or a forum post usually needs. These buttons are not part of a saved file and are hidden when you print.

The **trash can** at the end of a file's row removes that file from History: its name, path and any failure, warning or Sonarr/Radarr message become "Removed", and the HandBrake detail
log it pointed to is deleted. Its sizes, time and savings **stay in every total**, so no figure moves and no run number is lost. A run whose problem files have all been removed no longer
appears in the unseen errors list or the sidebar badges. Saved report copies, log files and notifications already sent are not changed. For files you never want recorded, use a lane's
**Track in History** (see [Understanding Lanes](Understanding-Lanes)).

### Choosing which reports to list

The **Reports** card has the same period buttons as the Overview: **All time**, **Last year**, **Last 30 days**, **Last 7 days** and
**Today**. It starts on Today and remembers your choice in the browser. The list shows 25 reports to a page, with page buttons and a
**Rows per page** box (25, 50 or 100) underneath.

**Errors and warnings you have not seen.** The red and yellow badges beside History in the sidebar count runs with errors or warnings that
you have not looked at yet. When you open the page, those runs are listed in a red-edged table above the reports, and opening the page counts
as having seen them, so the badges clear. If you missed one, **View recent errors** (at the right of the card's title bar) shows the latest 50
runs that had an error or a warning, seen or not; press it again to hide them.

### Where your history lives

From Compressarr 3.0 the history is a database (`compressarr.history.db` in Compressarr's data folder) rather than a
CSV file. It holds every run and every file in it, and keeps running totals per day so this page stays quick however
long you have used Compressarr. Reports are built from it when you open them, so a report's link never stops working
and there is no folder of report files to clean up (tick **Also save a copy of each report as a file** in Settings if
you want the files anyway).

The first start of 3.0 moves your old history over by itself and keeps the old file next to it as
`Compressarr_History.csv.imported`. **Export CSV** on this page downloads the whole history as a CSV for a spreadsheet or a
script. Backups include the database, so a restore brings the history and its reports back together.

## What's next

If you'd like to protect your setup or move it to a new machine, continue to
**[Backups & Restore](Backups-and-Restore)**.
