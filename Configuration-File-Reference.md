# Configuration File Reference

Almost everything is set from the browser, and you never need to edit the settings file by hand. This page is for people who want to see what is in it, keep it in a repository, or script an install.

The settings are JSON, stored per-user at `%AppData%\Compressarr\compressarr.settings.json` rather than next to the install folder, so upgrades never overwrite them. Paths may contain `%ENVVAR%` tokens (for example `%ProgramFiles%`, plus Compressarr's own `%CompressarrAppData%`), expanded at the point of use. Setting the environment variable `COMPRESSARR_DATA_DIR` makes Compressarr use another folder for its settings and databases (a portable copy, a container, or a trial run against a copy of your data).

**What is not in this file.** Keys, tokens and webhook addresses (Sonarr, Radarr, TMDb, OMDb, notification channels) and the web login live in the state database (`compressarr.state.db`, in the same folder), so the settings file is safe to share. The `ApiKey` fields below stay empty in a file Compressarr wrote. Also in the state database: the queue, the two Automation API keys, the dates the app records for itself (last backup, digest dates, how far you have viewed History). The run history is in `compressarr.history.db`. Your own encoding profiles are in `%AppData%\Compressarr\Profiles\`.

This shows the shipped defaults. Lanes start empty; add your own from the Lanes page.

```json
{
  "HandBrake": {
    "CliPath": "%ProgramFiles%\\HandBrake\\HandBrakeCLI.exe",
    "PresetsPath": "%appdata%\\HandBrake\\presets.json",
    "Options": ""
  },
  "FFmpeg": {
    "Path": "%CompressarrAppData%\\tools\\ffmpeg\\ffmpeg.exe",
    "ProbePath": "%CompressarrAppData%\\tools\\ffmpeg\\ffprobe.exe",
    "Options": ""
  },
  "FileBot": {
    "Enabled": false,
    "CliPath": "%ProgramFiles%\\FileBot\\filebot.exe",
    "TvEnabled": true,
    "TvArgs": "",
    "MovieEnabled": true,
    "MovieArgs": ""
  },
  "TmdbRename": {
    "Enabled": false,
    "Language": "en-US",
    "Numbering": "S00E00",
    "AddMovieTmdbId": false
  },
  "HoldUnmatchedFiles": false,
  "Lanes": [],
  "Processing": {
    "VidTypes": ["mkv", "avi", "mp4", "mpg", "ts", "m4v"],
    "OutSameAsIn": false,
    "DeleteAfterConvert": "Recycle",
    "MoveFiles": true,
    "ClearTitleMetadata": true,
    "Limit": 0,
    "MinSizeBytes": 0,
    "CompanionExtensions": ["srt", "nfo", "jpg", "jpeg", "png", "tbn", "ass", "ssa", "idx", "sub", "vtt"],
    "UnmatchedCompanionAction": "Recycle",
    "OnDestinationCollision": "Overwrite"
  },
  "Logging": { "LogFilePath": "%CompressarrAppData%\\Logs", "RetentionDays": 30, "KeepSuccessfulHandBrakeLogs": false },
  "PostExec": { "Cmd": "", "Args": "" },
  "Report": { "ReportPath": "%CompressarrAppData%\\Reports", "OpenAfterRun": "OnError", "SaveCopy": false, "CopyRetentionDays": null, "UnseenErrorDays": null },
  "Repeat": { "Count": 0, "Monitor": false, "PollIntervalSeconds": 60, "QueueEtaFormat": "Duration" },
  "Startup": { "CountdownSeconds": 10, "RunAtLogin": false },
  "UpdateCheck": { "Channel": "Stable" },
  "Announcements": { "Enabled": true },
  "Posters": { "Enabled": false, "TmdbApiKey": "", "Source": "Tmdb", "OmdbApiKey": "", "FallbackToOther": false, "Size": "Medium", "SmallerImages": false },
  "Arrs": {
    "Sonarr": { "Enabled": false, "Url": "", "ApiKey": "" },
    "Radarr": { "Enabled": false, "Url": "", "ApiKey": "" }
  },
  "Web": { "Port": 1212, "AllowedHosts": "" },
  "Backup": {
    "FolderPath": "%CompressarrAppData%\\Backups",
    "IntervalDays": 7,
    "RetentionDays": 28
  },
  "Notifications": {
    "ToastEnabled": false,
    "ToastDigestDailyEnabled": false,
    "ToastDigestWeeklyEnabled": false,
    "ToastDigestDailyTime": "09:00",
    "ToastDigestWeeklyTime": "09:00",
    "ToastDigestWeeklyDay": "Monday",
    "Channels": []
  },
  "Schedule": {
    "Enabled": false,
    "Mode": "Everyday",
    "DayStart": "08:00",
    "DayEnd": "22:00",
    "WeekendDayStart": "10:00",
    "WeekendDayEnd": "20:00",
    "Days": [],
    "DayPriority": "BelowNormal",
    "NightPriority": "Normal",
    "OnlyEncodeOffHours": false,
    "WhenDayStarts": "FinishCurrentFile"
  }
}
```

- **Schedule** is written by the [Scheduler page](The-Scheduler-Page): `Mode` is `Everyday`, `WeekdaysAndWeekends` or `EachDay`; `Days` holds seven `{Start, End}` windows, Sunday first, used in `EachDay` mode; a window whose start equals its end means no daytime window; priorities are `Low`, `BelowNormal`, `Normal`, `AboveNormal`, `High` or `Realtime`; `WhenDayStarts` is `FinishCurrentFile` or `SuspendEncode`.
- **QueueEtaFormat** is `"DateTime"` or `"Duration"` (see [Settings Reference](Settings-Reference)). **UpdateCheck.Channel** is `Stable` or `Beta` (Stable and beta).
- **TmdbRename** is the built-in [TMDB renamer](Renaming-Files-with-TMDB): `Numbering` is `S00E00` (`S01E02`) or `SxE` (`1x02`). It uses the key in `Posters.TmdbApiKey`, so there is no second key. **HoldUnmatchedFiles** is the "Do not process unmatched files" switch.
- **Posters.Source** is `Tmdb` or `Omdb`; **Size** is `Small`, `Medium` or `Large`.
- Each entry in **Notifications.Channels** also carries its own `DigestDailyEnabled`, `DigestWeeklyEnabled`, `DigestDailyTime`, `DigestWeeklyTime` and `DigestWeeklyDay` (the same shape as the toast fields above), next to its `Type`, `Trigger` and `Settings`; they are added from the Notifications page, not edited by hand.
- **HandBrake.PresetsPath** is no longer used while encoding (Compressarr uses its own profiles); it stays in the file only to find your old HandBrake `presets.json` for the one-time migration and as the Import dialog's default location.
- Each lane may carry `"Engine": "HandBrake"` (the default) or `"FFmpeg"`.
- The output file extension comes from the profile that was selected.
- **Web.AllowedHosts** and the sign-in are described on the [Settings Reference](Settings-Reference) page; the sign-in itself (username, password hash, sessions) is in the state database, not in this file.
