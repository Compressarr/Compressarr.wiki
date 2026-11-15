# API and Automation

Compressarr has a small, stable **Automation API** for scripts, dashboards and Home Assistant: read what it is doing, look at the queue and the history, and (with the right key) hold
the queue, run a pass, pause, or change the schedule. Everything lives under `/api/v1` and is protected by an **API key**, the way Sonarr's and Radarr's are.

This page is the complete reference. For a ready-made Home Assistant dashboard and a "hold the queue during movie night" automation, see
**[Home Assistant Integration](Home-Assistant-Integration)**.

> [!NOTE]
> Only `/api/v1` is the Automation API. The other addresses under `/api` are the web interface's own and can change in any release; they are not documented here and are not for
> scripts. Inside `/api/v1`, changes are **additive only** (new fields, new calls). Every field name below is fixed by Compressarr's tests, so an update cannot rename one under
> your automation; a breaking change would be a new `/api/v2`. Code that reads JSON should ignore fields it does not know.

## Keys

Open **Settings > Security**. Under **Automation API** there are two keys, each shown in full with **Copy** and **Regenerate**:

| Key | Scope | Can do |
|---|---|---|
| **API Key** | `control` | Everything: read, and also hold the queue, run, pause, change the schedule |
| **Read-only API Key** | `read` | Read only (status, queue, history, stats, reports) |

Send the key in a header on every call, either way:

```
X-Api-Key: cmpk_...
Authorization: Bearer cmpk_...
```

A key is never accepted in the address (`?key=...`), so it does not end up in logs or browser history. The keys work from any address, are **not** part of the web login, and are
included in Compressarr's backups. **Regenerate** replaces one key and the old one stops working at once.

Check a key and the version with the first call to try:

```bash
curl -H "X-Api-Key: cmpk_..." http://COMPRESSARR_HOST:1212/api/v1/whoami
```

```json
{ "name": "Read-only API Key", "scope": "read", "version": "3.0.0-rc.3" }
```

## Conventions

- **JSON** in and out. Send `Content-Type: application/json` with a body.
- **Times** carry the Compressarr computer's UTC offset, for example `2026-10-25T09:30:00-04:00`. A time you send without an offset is taken as that computer's local time.
- **Sizes** are in GB (gigabytes, rounded to three places); `seconds` are seconds.
- **Paging:** list calls take `page` (from 1) and `pageSize`, and answer with `total`, `page` and `pageSize`. A page past the end gives the last page.
- **Errors** always have a real HTTP status and one shape:

```json
{ "error": { "code": "bad_request", "message": "status must be pending, skipped or error." } }
```

| Status | `code` | Meaning |
|---|---|---|
| 400 | `bad_request` | A parameter or body field is wrong; the message says which |
| 400 | `invalid_schedule` | A schedule change would be invalid; also has `issues`: `[{ "field", "message" }]`. Nothing was saved |
| 401 | `missing_key` | No key was sent |
| 401 | `invalid_key` | The key is not valid (it may have been regenerated) |
| 403 | `insufficient_scope` | A read-only key was used on a call that needs the API Key |
| 404 | `not_found` | No such run or report |
| 409 | `not_running` | Nothing is encoding, so there is nothing to pause |
| 429 | `too_many_attempts` | Five wrong keys from one address: it is ignored for a minute (`Retry-After` says how long) |
| 503 | `history_unavailable` | The history database could not be opened |

If you set **Allowed Hosts** in Settings > Host, the address you call must use one of those names, or the answer is a plain-text `400 Invalid host`. (With the list empty, the Automation API answers to any name.)

## The calls

| Call | Scope | What it does |
|---|---|---|
| `GET /api/v1/whoami` | read | Which key this is, and the version |
| `GET /api/v1/status` | read | Everything a dashboard needs in one call |
| `GET /api/v1/queue` | read | The In Queue list, in processing order |
| `GET /api/v1/lanes` | read | The lanes, with how much waits in each |
| `GET /api/v1/schedule` | read | The schedule settings and where it is now |
| `GET /api/v1/runs` | read | The runs, newest first |
| `GET /api/v1/runs/{id}` | read | One run, with its lanes and every file |
| `GET /api/v1/stats` | read | The History Overview's figures for a period |
| `GET /api/v1/reports/{id}` | read | A run's report page (HTML) |
| `GET /api/v1/hold` | read | The hold in force, if any |
| `POST /api/v1/hold` | control | Hold the queue |
| `DELETE /api/v1/hold` | control | Release the hold |
| `POST /api/v1/run` | control | Run a pass now |
| `POST /api/v1/monitoring/start` | control | Start monitoring |
| `POST /api/v1/monitoring/stop` | control | Stop monitoring (after the file in progress) |
| `POST /api/v1/pause` | control | Pause the encode |
| `POST /api/v1/resume` | control | Resume the encode |
| `POST /api/v1/schedule/run-anyway` | control | Lift the schedule's daytime hold for this window |
| `PATCH /api/v1/schedule` | control | Change the schedule settings |

Every action a control call takes is written to Compressarr's run log with the name of the key that asked.

### GET /api/v1/status

```json
{
  "version": "3.0.0-rc.3",
  "monitoring": true,
  "stopping": false,
  "running": true,
  "paused": false,
  "runStartedAt": "2026-10-25T21:02:10-04:00",
  "current": {
    "lane": "Movies",
    "engine": "handbrake",
    "file": "Inception (2010).mkv",
    "type": "movie",
    "preset": "Compressarr SD-HD",
    "passthrough": false,
    "fileIndex": 2,
    "fileTotal": 5,
    "progressPercent": 41.7,
    "fps": 63.2,
    "eta": "00h12m31s",
    "landsInLane": "Movies"
  },
  "secondsUntilNextRun": null,
  "cpuPercent": 37,
  "schedule": { "enabled": true, "isDaytime": false, "priority": "Normal", "onlyOffHours": true, "isHeld": false, "overrideActive": false, "nextChange": "2026-10-26T09:00:00-04:00" },
  "hold": null,
  "queue": { "pending": 4, "skipped": 0, "errors": 1, "etaState": "projected", "eta": "2026-10-26T01:40:00-04:00" }
}
```

- `current` is `null` when nothing is encoding. `engine` is `handbrake` or `ffmpeg`. `type` is `tv`, `movie` or `video`: how Compressarr classified the file (a season and episode in its name means `tv`, a `(year)` means `movie`, anything else is `video`, which is handled like a movie). `eta` inside `current` is the encoder's own text for the file being converted.
- `secondsUntilNextRun` counts down to the next pass while monitoring is on and idle; `null` otherwise.
- `hold` is `null` or the hold in force (see below). `schedule.priority` is the priority that applies right now, or `null` when the schedule is off.
- `queue.etaState` tells you how to read `queue.eta`: `none` (nothing queued), `estimating` (not enough speed data yet), `projected` (`eta` is a time, with the UTC offset and possibly fractional seconds) or `held` (a hold is in
  force, so there is no projection). `eta` is `null` unless `etaState` is `projected`.

### GET /api/v1/queue

Parameters: `lane` (a lane's id or name), `status` (`pending`, `skipped` or `error`), `page`, `pageSize` (default 100, at most 500).

```json
{
  "total": 5, "page": 1, "pageSize": 100,
  "items": [
    { "position": 1, "laneId": "lane1", "lane": "Movies", "file": "Inception (2010).mkv", "type": "movie", "status": "pending", "preset": "Compressarr SD-HD",
      "engine": "handbrake", "sizeGb": 4.812, "passthrough": false, "resumed": false, "unmatched": false, "landsInLane": "Movies", "priority": "normal" }
  ]
}
```

`position` is the file's place in the whole queue, whatever the filter. `type` is `tv`, `movie` or `video` (see above). `unmatched` is true when FileBot or the TMDB renamer could not match the file. While **Do not process unmatched files** is on, such a file is waiting and not being compressed, so it counts and shows as `skipped`, not `pending`. `landsInLane` is the lane whose library it will land
in (it differs from `lane` for a file you sent to another lane).

### GET /api/v1/lanes

```json
{ "lanes": [ { "id": "lane1", "name": "Movies", "enabled": true, "engine": "handbrake", "tvPreset": "Compressarr SD-HD", "moviePreset": "Compressarr SD-HD",
               "queue": { "pending": 3, "skipped": 0, "errors": 1 } } ] }
```

### GET /api/v1/schedule

```json
{
  "settings": { "enabled": true, "mode": "Everyday", "dayStart": "09:00", "dayEnd": "23:00", "weekendDayStart": "10:00", "weekendDayEnd": "20:00",
                "days": [ { "day": "Sunday", "start": "08:00", "end": "22:00" } ],
                "dayPriority": "BelowNormal", "nightPriority": "Normal", "onlyEncodeOffHours": true, "whenDayStarts": "FinishCurrentFile" },
  "state": { "enabled": true, "isDaytime": false, "priority": "Normal", "onlyOffHours": true, "isHeld": false, "overrideActive": false, "nextChange": "2026-10-26T09:00:00-04:00" }
}
```

`days` always has seven entries, Sunday first. Allowed values: `mode` is `Everyday`, `WeekdaysAndWeekends` or `EachDay`; the priorities are `Low`, `BelowNormal`, `Normal`,
`AboveNormal`, `High` or `Realtime`; `whenDayStarts` is `FinishCurrentFile` or `SuspendEncode`. Times are `HH:mm` on the Compressarr computer's clock.

### GET /api/v1/runs and GET /api/v1/runs/{id}

`/runs` parameters: `period` (`today`, `d7`, `d30`, `year` or `all`, the History page's windows), or your own `from` and `to` days (`yyyy-MM-dd`, either may be left out), which win over
`period`; plus `page` and `pageSize` (default 25, at most 200).

```json
{
  "total": 142, "page": 1, "pageSize": 25,
  "runs": [
    { "id": 412, "number": 412, "endedAt": "2026-10-25T03:12:44-04:00", "durationSeconds": 4310, "files": 6, "beforeGb": 31.4, "afterGb": 12.8, "savedGb": 18.6,
      "errors": 0, "warnings": 1, "redirects": 0, "movies": 4, "tvEpisodes": 2, "avgFps": 58.3,
      "engines": { "handbrake": 5, "ffmpeg": 1, "passthrough": 0 }, "counted": true, "hasReport": true, "reportUrl": "/api/v1/reports/412" }
  ]
}
```

`/runs/{id}` answers `{ "run": { ...as above }, "lanes": [ ... ] }`, where each lane is `{ "name", "problems": [ ... ], "files": [ ... ] }` and each file has:
`name`, `contentType` (`Movie`, `TV Show` or `Video`, the same kinds the queue shows with an icon; a `Video` is counted with the movies; runs recorded before the Video label say `Movie`), `preset`, `encoder`, `engine`, `passthrough`, `beforeGb`, `afterGb`, `seconds`, `startedAt`, `endedAt`, `success`, `counted`, `avgFps`, `errorCode`,
`failureReason`, `warning`, `arrStatus`, `redirectedToLane`, `homeLane`, `diskFull`. Fields that do not apply are `null`. `engines` is `null` for a run recorded before Compressarr
noted which tool made each file. Use `id` with `/runs/{id}` and `/reports/{id}`; `number` is the run number the History page shows.

### GET /api/v1/stats

Parameter: `period` as above (`all` when left out).

```json
{
  "period": "d30", "from": "2026-09-27", "to": null,
  "runs": 29, "files": 212, "beforeGb": 1043.2, "afterGb": 402.7, "savedGb": 640.5, "seconds": 301220,
  "movies": 88, "tvEpisodes": 120, "splitUnknown": 4, "errors": 3, "warnings": 7, "redirects": 1, "avgFps": 61.4,
  "engines": { "handbrake": 190, "ffmpeg": 20, "passthrough": 2 },
  "lanes": [ { "name": "Movies", "files": 120 } ],
  "profiles": [ { "name": "Compressarr SD-HD", "files": 150 } ]
}
```

These are the same figures as the History page's Overview for that period. `splitUnknown` counts files from runs recorded before movies and episodes were counted separately.

### GET /api/v1/reports/{id}

The run's report page, the same HTML the web interface shows (`?download=1` hands it over as a file). Use the `id` from `/runs`.

### The hold

A **hold** stops any new file from starting. The file being encoded finishes, unless you ask for it to be frozen too. It is saved, so it survives a restart of Compressarr; it lapses by
itself at an end time if you give one; it works whether or not the Scheduler is switched on; "Run anyway" does not lift it. It shows on the Monitor ("Held", with your reason and a
**Release hold** button), in the top bar and in the run log.

`GET /api/v1/hold` answers `{ "hold": null }` or `{ "hold": { "reason", "since", "until", "suspendCurrent", "setBy" } }`. `setBy` is the name of the key that placed it.

`POST /api/v1/hold` (all fields optional):

```json
{ "reason": "Movie night", "until": "2026-10-25T23:30:00-04:00", "suspendCurrent": false }
```

`reason` is at most 200 characters. `until` must be in the future and less than a year ahead; leave it out to hold until released. Placing a hold again just changes the one in force and
keeps its start time, so an automation can assert it as often as it likes. The answer is `{ "hold": { ... } }`.

`DELETE /api/v1/hold` answers `{ "released": true, "hold": null }` (`released` is `false` when there was none). Releasing also thaws a file the hold froze, and with monitoring on it
starts the next pass at once.

### Running and pausing

| Call | Answer |
|---|---|
| `POST /api/v1/run` | `202 { "started": true, "mode": "countdown", "held": false }`. With monitoring on and idle it skips the countdown (`mode` `countdown`); with monitoring off it runs one pass without starting monitoring (`single-pass`); `busy` means a pass is already running (`started` false). `held` says whether a hold is in force, which still blocks new files |
| `POST /api/v1/monitoring/start` | `{ "monitoring": true }` |
| `POST /api/v1/monitoring/stop` | `202 { "monitoring": true, "stopping": true }`: it waits for the file in progress to finish, which can take long, so the call answers at once and `status` shows `stopping`. `{ "monitoring": false, "stopping": false }` when it was already stopped |
| `POST /api/v1/pause` | `{ "paused": true }`; `409 not_running` when nothing is encoding |
| `POST /api/v1/resume` | `{ "paused": false }` (resuming while a hold has the file frozen counts as letting that file finish) |
| `POST /api/v1/schedule/run-anyway` | `{ "state": { ... } }`: lifts the Scheduler's off-hours hold for the rest of this daytime window (it does not lift a hold placed through the API: release that) |

### PATCH /api/v1/schedule

Changes the same schedule settings the Scheduler page edits, so you see the change there. Send only the fields to change: `enabled`, `mode`, `dayStart`, `dayEnd`, `weekendDayStart`,
`weekendDayEnd`, `days` (seven `{ "start", "end" }` entries, Sunday first), `dayPriority`, `nightPriority`, `onlyEncodeOffHours`, `whenDayStarts`.

```bash
curl -X PATCH -H "X-Api-Key: cmpk_..." -H "Content-Type: application/json" \
     -d '{"enabled": true, "onlyEncodeOffHours": true, "dayStart": "09:00", "dayEnd": "23:00"}' \
     http://COMPRESSARR_HOST:1212/api/v1/schedule
```

The answer is the new schedule, as `GET /api/v1/schedule` gives it. An unknown field, a value of the wrong kind, or a schedule that would be invalid (a bad time, say) is refused with 400 and
**nothing is saved**.

## Examples

A one-line "is it busy?" check:

```bash
curl -s -H "X-Api-Key: cmpk_..." http://COMPRESSARR_HOST:1212/api/v1/status | jq '{running, file: .current.file, percent: .current.progressPercent, waiting: .queue.pending}'
```

Hold the queue for two hours, then release it (PowerShell):

```powershell
$h = @{ 'X-Api-Key' = 'cmpk_...' }
$until = (Get-Date).AddHours(2).ToString('yyyy-MM-ddTHH:mm:sszzz')
Invoke-RestMethod -Method Post -Uri http://COMPRESSARR_HOST:1212/api/v1/hold -Headers $h -ContentType 'application/json' -Body (@{ reason = 'Backups running'; until = $until } | ConvertTo-Json)
Invoke-RestMethod -Method Delete -Uri http://COMPRESSARR_HOST:1212/api/v1/hold -Headers $h
```

Last month's space saved:

```bash
curl -s -H "X-Api-Key: cmpk_..." "http://COMPRESSARR_HOST:1212/api/v1/stats?period=d30" | jq .savedGb
```

## Good to know

- **Reaching it from outside your network.** The key works from anywhere the address can be reached, but Compressarr is not built to sit open on the internet. Use a VPN such as
  Tailscale or WireGuard instead of forwarding the port. See **[Settings Reference](Settings-Reference)** (Security) for how the web login treats Tailscale addresses.
- **Plain HTTP.** Compressarr serves HTTP, so a key sent across an untrusted network can be read on the way. On your own network that is the usual trade-off; across anything else use a
  VPN or a reverse proxy that adds HTTPS (and, behind a proxy, set **Authentication Required: Enabled** for the web interface).
- **Polling.** The Monitor page polls every second or two, but a script or a dashboard card needs far less: 15 to 30 seconds is plenty for `status`.
- The web interface's own endpoints (everything else under `/api`) need the web login from outside your network, not a key, and are not covered by the promise above.

## What's next

Back to **[Settings Reference](Settings-Reference)**, or see **[Home Assistant Integration](Home-Assistant-Integration)** for a dashboard and a hold automation built on this API.
