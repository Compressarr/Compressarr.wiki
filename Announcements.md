# Announcements

Compressarr can tell you when the project has news: a new release, a beta, a new profile in the [preset catalog](The-Preset-Catalog),
or something worth knowing before it happens. It is a small **bell** in the top bar of every page.

## How it looks

- When there is a message from the last 30 days that you have not seen, the bell has a **dot**.
- Click the bell to read them. Each shows what kind of news it is (Release, Beta, Catalog or News), its date, a title and a short
  text, and sometimes a **Read more** button.
- Opening the list marks everything in it as seen, and the dot goes away.
- A message stays on the list for 30 days from its date, then it drops off.
- A newly installed Compressarr does not show a dot for news from before it was installed. The one exception is the **welcome**
  message: the project marks one message as a welcome, and a Compressarr that has not read it yet shows it as new once, however
  long ago it was posted. After you have opened it, it drops off the list like any other message.

## Where the messages come from

The messages are posted by the project to a public GitHub repository,
[Compressarr-Announcements](https://github.com/Compressarr/Compressarr-Announcements). Compressarr downloads one small file from it
when it starts and then about once a day.

- **Nothing about you is sent.** It is an ordinary download of a public file. GitHub can see your computer's IP address, as it can
  with any download (and with Compressarr's update check).
- **Messages are plain text.** At most one link, and only to the Compressarr page on GitHub or to compressarr.tv. A message cannot
  change a setting, install anything or run anything.
- **Offline or GitHub unreachable:** nothing happens and nothing is shown as an error.

## Turning it off

Open **Settings** and turn off **Show announcements from the Compressarr project** in the **Announcements** card, then Save. The bell
disappears as soon as you save, without changing page, and Compressarr stops asking GitHub altogether. Turn it on again and save
to bring it back; Compressarr looks for news straight away, so the bell returns within a few seconds.

The **About** page shows whether announcements are on and when they were last checked.

## Available in

Announcements are in Compressarr 2.1.10 and in 3.0.
