# The Scheduler Page

![The Scheduler page](images/scheduler-page.png)

The Scheduler (in the sidebar, after Lanes) is an **optional** day/night schedule - **off by default**, so
until you switch it on Compressarr behaves exactly as it always has. A "Right now" card at the top
shows the current mode, when it next changes, and whether the queue is held; the rest of the page is
the schedule itself, with a description of every setting at the bottom. All times use this PC's
local clock, so daylight saving is followed automatically.

| Setting | What it does |
|---|---|
| Enable the day/night schedule | Master switch. Off = no effect at all. |
| Only encode during off-hours | Hold the queue during the daytime window: no *new* file starts until off-hours begin. New files are still found and queued in arrival order while they wait. |
| If the daytime starts mid-encode | With the hold on: **finish the current file, then hold** (never interrupts an encode), or **suspend it until off-hours** (freezes it, resumes when off-hours return). |
| Daytime window | **Same every day**, **Weekdays and weekends**, or **Each day of the week**. A window may cross midnight (22:00-06:00). **Run Off-hours Priority All Day** on a window gives that day no daytime window. |
| Daytime / Off-hours priority | Low, Below Normal, Normal, Above Normal, High or Realtime. An encode already running when the window changes switches priority at once. By default: Below Normal by day, Normal at night - Normal is what encodes always used before this feature. |

A few things worth knowing:

- **Priority doesn't change how much CPU an encode wants** - HandBrake uses nearly every core
  regardless. Priority decides who wins when other programs want CPU time too. High and Realtime
  can make the PC sluggish or unresponsive while an encode runs, and Realtime needs administrator
  rights (without them Windows treats it as High).
- **Run anyway** (on the Scheduler page and the Monitor) releases a hold for the rest of the current
  daytime window; it is never saved. Stop Monitoring, or pressing Resume on a suspended encode, also
  releases it so neither waits on a frozen encode.
- The Monitor's **queue completion estimate counts the time the queue spends held**, and the toolbar
  shows a tag ("Daytime - low priority", "Off-hours - full speed", "Paused until 10:00 PM").

## Scheduling from Home Assistant or a script

The same settings can be read and changed through the Automation API, and the API can also **hold the queue** (no new file starts) for a while, for example while the TV is on.
See [API and Automation](API-and-Automation) and [Home Assistant Integration](Home-Assistant-Integration).
