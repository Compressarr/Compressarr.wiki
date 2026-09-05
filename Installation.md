# Installation

Compressarr runs on Windows and installs like any normal Windows program - there's a
"real-looking" installer, it adds a Start Menu shortcut, and it can be uninstalled the normal way
through Windows Settings. It does need the .NET 10 runtime already on your machine first — see
Step 1 below. (You'll still need HandBrakeCLI for the actual video compression — the
[First-Time Setup](First-Time-Setup) page covers that, and Compressarr can even download it for
you.)

## Step 1 — Install the .NET 10 runtime (if you don't already have it)

Compressarr needs the **.NET 10 ASP.NET Core Runtime (x64)** installed first — that single
installer includes the base .NET Runtime it depends on too, so there's nothing else to grab. You
likely already have this if you run other ASP.NET Core-based apps or services on this machine.

**Direct download (recommended — no risk of picking the wrong one):**
[aspnetcore-runtime-10.0.11-win-x64.exe](https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/10.0.11/aspnetcore-runtime-10.0.11-win-x64.exe)

If a newer .NET 10.0.x patch has come out since, that link still works fine — Compressarr just
needs any 10.0.x. For the latest patch instead, you can go to
[dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet/10.0/runtime), but
**that page shows three similarly-named downloads — pick carefully:**

| Download | Do you need it? |
|---|---|
| **ASP.NET Core Runtime** (x64) | ✅ Yes — this is the one Compressarr needs |
| .NET Desktop Runtime | ❌ Not enough on its own — easy to grab by mistake since it sounds right for a desktop app |
| .NET Runtime | ❌ Not enough on its own |

If you install the wrong one, Compressarr will show a "You must install or
update .NET to run this application" popup on launch, even after a reboot
— re-running the installer and picking the **ASP.NET Core Runtime** clears
it up.

## Step 2 — Download the installer

Go to the [Releases page](https://github.com/MrWizardCT/Compressarr/releases) on GitHub and
download the newest `Compressarr-Setup-x.x.x.exe` file, under the top release's **Assets** section
(you may need to click "Assets" to expand the list).

![The Compressarr Releases page on GitHub](images/github-releases.png)

## Step 3 — Run the installer

Double-click the downloaded `.exe` file and follow the on-screen prompts (choose an install
location, whether to add a desktop icon, etc.) — there's nothing unusual about it.

### You may see a security warning — this is normal

The very first time you run a freshly-downloaded installer from a smaller, independent developer,
Windows sometimes shows a blue "Windows protected your PC" screen, or a warning that the app is
from an "Unknown Publisher." **This does not mean anything is wrong with the file.** It happens
because Windows checks how many other people have already run the exact file you downloaded —
and a brand-new release always starts at zero, no matter who made it or how carefully it was
built. Many other well-known self-hosted tools (including Sonarr and Radarr themselves) show the
exact same warning the first time a new version comes out.

If you see this screen:

1. Click **More info**.
2. Click **Run anyway**.

If you'd like extra peace of mind before doing that, every Compressarr release is automatically
scanned by [VirusTotal](https://www.virustotal.com/) — the scan results are linked at the bottom
of that release's notes on the Releases page, so you can check it yourself independently.

## Step 4 — Launch Compressarr

Find **Compressarr** in your Start Menu and open it.

Compressarr does **not** open a normal window. It runs quietly as a small icon in your Windows
system tray (the row of small icons near your clock, usually reached by clicking the little
up-arrow `^` if it's hidden). This is intentional — Compressarr is meant to run in the background,
the same way Sonarr, Radarr, or a print spooler does.

To open Compressarr's actual interface:

- Right-click the tray icon and choose **Open Web UI**, or
- Open your web browser and go to `http://localhost:1212`

Everything in Compressarr — settings, folders to watch, the live queue, history — is done from
that browser page. There's no separate "app window" to learn.

## What's next

Continue to **[First-Time Setup](First-Time-Setup)** to point Compressarr at HandBrake and get
your first folder set up.
