# Backups & Restore

Compressarr can automatically back up your entire setup — every Lane, every setting, your run
history — and restore it just as easily, whether you're recovering from a problem or moving to a
brand-new computer. Both live in the **Backups** card on the **Settings** page (near the bottom of
the page shown on the [Settings Reference](Settings-Reference) page).

## Automatic backups

By default, Compressarr periodically zips up your whole setup — Lanes, settings, run history, and
its own tracking file — to a folder you choose.

- **Folder** — where backups are saved. The default is a folder inside Compressarr's own data
  directory, but you can point this anywhere, including a network location.
- **Interval (days)** / **Retention (days)** — how often a new backup is made, and how long old
  ones are kept before being cleaned up automatically.
- **Backup Now** — makes a fresh backup immediately, without waiting for the schedule. Good idea to
  click this right before making a big change, or before decommissioning a machine.
- **Existing backups** — a table listing every backup currently in that folder, each with its own
  **Restore** button.

## Restoring a backup

You can restore on the *same* machine (to undo a mistake) or on a *brand-new* installation (to
move Compressarr somewhere else entirely) — the steps are the same either way.

1. Install and launch Compressarr on the machine you want to restore to. If it's a fresh install,
   this creates an empty default setup — that's expected, you're about to fill it in.
2. Get your backup `.zip` file onto that machine. Compressarr's Restore looks at the contents of a
   whole *folder*, so put the file somewhere Compressarr can see it — the default Backups folder
   location, any local or external drive, or a network share.
3. Open the Web UI and go to **Settings**, then find the **Backups** card.
4. In the **Folder** field, point it at wherever you placed the file (type the path, or use
   **Browse...**). This works even before you've saved anything else on a brand-new install.
5. The **Existing backups** table should now list your file.
6. Click **Restore** next to it, and confirm the warning that appears.

Once it finishes, your Lanes, settings, run history, and queue state are all back exactly as they
were when that backup was made.

The restore brings back your integrations too: the Sonarr, Radarr, TMDb and OMDb keys, your
notification channels, the web login (username and password) and the **Compressarr API keys** that
Home Assistant or your scripts use, so nothing has to be re-entered or re-pointed. (Browsers that
were signed in to the web interface have to sign in again.)

## Two things worth knowing

- **HandBrake's presets are not included** in a Compressarr backup — they belong to HandBrake
  itself, not Compressarr. If you're restoring onto a fresh HandBrake install too, just click
  **Install/Merge Presets** on the Settings page afterward (covered on the
  [First-Time Setup](First-Time-Setup) page) to add them back.
- **A backup holds your keys and your login**, so keep the backup folder as private as your
  settings. (The **Export config** button on the Settings page works differently: its file leaves
  keys and passwords out unless you tick **Include API keys and passwords**.)
- A manual backup you trigger yourself with **Backup Now** is just as valid to restore from as an
  automatic one — there's no difference between them.

## What's next

If something in the queue looks stuck or confusing and a backup isn't what you need, see
**[Troubleshooting](Troubleshooting)** instead.
