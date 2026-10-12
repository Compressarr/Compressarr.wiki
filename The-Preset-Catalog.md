# The Preset Catalog

> [!NOTE]
> This page describes **Compressarr 2.2** (currently in beta). The catalog doesn't exist in Compressarr 2.1.

Compressarr ships with a few built-in encoding profiles. The **preset catalog** is how it gets more: a public list of extra profiles
that Compressarr can read and you can add from, without waiting for a new Compressarr release. It lives at
**https://github.com/Compressarr/Compressarr-Presets**.

Nothing is automatic. Compressarr never adds a profile by itself, and it never checks the catalog on a timer. You open the catalog,
tick what you want, and add it.

## Browsing the catalog

On the **Profiles** page, press **Import** and open the **From Catalog** tab (it sits between *From installed HandBrake* and
*From a presets file*). At the top it says where the profiles come from:

> Importing from: **Compressarr Presets** - https://github.com/Compressarr/Compressarr-Presets

Each profile in the list shows its description, who made it, what it needs, and a note on what changed in that version. A small label
tells you where it stands:

| Label | Meaning |
|---|---|
| *(none)* | New: you don't have it. |
| **Installed** | You have exactly this version. |
| **name already used** | A built-in, one of your own profiles, or another catalog profile already has this name (see below). |
| **newer version** | You have an earlier version of this profile. Nothing is updated - adding this one puts it next to the old one. |
| **deprecated** | The catalog's maintainer marked this version as one not to use, with a reason you can read by hovering. |
| **Needs Compressarr x.y** | This version needs a newer Compressarr than you have. |
| **damaged** | You added it, but the stored copy no longer matches what was installed (see below). |

Nothing is ticked by default. **Select all new** ticks every plain new profile. Earlier versions of a profile are folded under
"show earlier versions".

You can also check the catalog from the **About** page: the **Preset catalog** card shows the source, and **Check for Updates**
reads it and tells you how many profiles you haven't added. If there are some, the Profiles page shows a quiet note until you've looked at
the list. That is the only time the catalog is read besides opening the tab.

## Adding profiles

Tick the ones you want and press **Import**. Each file is downloaded, checked against the SHA-256 checksum the catalog lists for it, and
run through the same checks as any profile you make yourself. If anything doesn't match, that profile is skipped with the reason and
nothing half-installed is left behind.

An added profile shows a lock and the word **catalog** next to its name. It behaves like a built-in profile: you can **View** it and
**Duplicate** it to make your own copy, but you can't edit it. Unlike a built-in, you **can delete it**. Deleting is refused (naming the lane)
while a lane uses it, just like your own profiles.

## Versions never change

Every catalog profile has a version, and the version is part of its name: **Compressarr UHD HEVC (HDR) v1**. A lane refers to a profile
by name, so a profile that's already working for you can never change under you. A published version is never edited. If a profile is
improved, it is published as **v2**, and you can add it next to **v1** if you like. If a version turns out to be a mistake, the catalog marks
it *deprecated*; profiles you already added are never changed or removed.

## When a name is already taken

If the catalog's name is already used (say you made your own profile called the same thing), the row shows **name already used**. Tick it and an
**Import as** box appears, prefilled with the name plus " (copy)". Pick a name and Import: it's saved as **one of your own profiles**
(editable, deletable) with a note in its description saying where it came from.

## Backups and moving to another computer

The profiles you added from the catalog are part of your setup. They're included in the automatic backups and in **Export / Import
configuration**, and restoring brings them back with no internet needed, so lanes that use them keep working on a new machine.

If a stored catalog profile is ever changed by hand or damaged, Compressarr notices (it no longer matches what was installed), stops offering
it to lanes, and says so on the Profiles page. Delete it there and add it again from the catalog.

## What's in the first catalog

| Profile | Engine | For |
|---|---|---|
| **Compressarr UHD HEVC (HDR) v1** | HandBrake | 4K HDR and Dolby Vision movies. x265 10-bit, RF 22. Keeps HDR10, HDR10+ and Dolby Vision and every English audio track. |
| **Compressarr HD Quality v1** | HandBrake | 1080p and below, higher quality than SD-HD (RF 20). |
| **Compressarr Compatibility (H.264) v1** | HandBrake | Older TVs and players that can't play H.265: x264 8-bit in MP4 with AAC and a 30 fps cap. SDR only. |
| **Compressarr AV1 (NVENC) v1** | ffmpeg | An RTX 40-series (or newer) GPU: AV1 at GPU speed (cq 34). |

The built-in profiles (SD-HD, UHD AV1, HEVC NVENC fast) ship with Compressarr and aren't in the catalog.

## What's next

- **[Understanding Presets](Understanding-Presets)** - what the built-in profiles do.
- **[Dolby Vision & HDR10+ with ffmpeg](Dolby-Vision-and-HDR10-Plus-with-ffmpeg)** - what ffmpeg profiles do with Dolby Vision files.
