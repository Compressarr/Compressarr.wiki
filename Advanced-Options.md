# Advanced Options

> [!NOTE]
> This page describes **Compressarr 2.2** (currently in beta). Compressarr 2.1 has no Advanced
> button - everything described here is simply always visible there.

Some options are rarely needed, and a few of them (the "delete my logs" kind) are easy to click by
accident. Compressarr keeps these out of sight until you ask for them, using the **Advanced**
button in the top bar.

## The Advanced button

Look for the wrench icon labelled **Advanced** at the right of the top bar, just before the
monitoring status. Click it once to show the hidden options; click it again to hide them. While it's
on, the button stays lit so you can tell.

It only appears on pages that have something to reveal - today that's **Settings** and
**Encoder**. It isn't on Monitor, Lanes, History or the others.

A few things worth knowing:

- **It's remembered, per browser.** If you turn it on, it stays on when you reload the page or come
  back tomorrow. But it only changes what *that browser* shows - it isn't a Compressarr setting, it
  isn't saved in your configuration or backups, and your phone starts with it off even if your PC
  has it on.
- **It is not a lock.** Advanced hides things so they don't get in your way; it doesn't protect
  anything. The buttons under it still ask you to confirm before they do anything.
- **A hidden option that is still in effect is not silent.** If you've chosen the *Latest* ffmpeg
  channel and then turn Advanced off, the Encoder page still tells you which channel is selected.

## What it reveals

| Page | What's under Advanced |
|---|---|
| **Settings** | The six destructive buttons in the **Maintenance** card: **Clear Logs**, **Clear History**, **Purge Logs & Reports**, **Clear All**, **Reset Lanes** and **Clear Configuration**. |
| **Encoder** | The **Download channel** for ffmpeg (Stable or Latest). See **[The ffmpeg Download Channel](ffmpeg-Download-Channel)**. |

With Advanced off, the Maintenance card shows just two buttons: **Reset Resume File** and
**Clean Up Now**. They're the everyday fix-it buttons and are safe to leave in view. What each of
them (and each of the hidden six) does is covered on the **[Troubleshooting](Troubleshooting)**
page.

## What's next

- **[The ffmpeg Download Channel](ffmpeg-Download-Channel)** - Stable vs Latest, and how to switch.
- **[Settings Reference](Settings-Reference)** - every setting on the Settings page.
