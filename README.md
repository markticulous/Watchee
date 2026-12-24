# Watchee

**A webcam security camera for Windows.** Plug in a USB webcam, paint the parts of the picture that matter, and Watchee records when something moves there, tells you, and keeps the clips in a list you can scroll by day.

<p align="center"><img src="images/live.webp" alt="The Watchee window on its Live page: a car park seen through the webcam, with three painted motion zones and the status line saying Watchee is watching" width="720"></p>

## Download

**[⬇ Download Watchee for Windows](https://github.com/markticulous/Watchee/releases/latest)**, then run **`Watchee-win-Setup.exe`**.

- Installs for your Windows account only. No administrator password needed.
- If Windows says **"Windows protected your PC"**, click **More info → Run anyway**. Watchee is new and is not code-signed yet.
- If double-clicking does nothing, Windows has blocked the download: right-click the file → **Properties** → tick **Unblock** → **OK**, then run it again.
- Needs Windows 10 or 11 and a USB webcam. If your PC does not have the .NET 10 Desktop Runtime, the installer fetches it.

Watchee updates itself in the background. You never need to download it again.

## How to use it

1. Start Watchee. It sits in the tray, next to the clock, and starts watching your webcam.
2. Open **Settings → Zones** and paint where people and cars show. Motion outside the zones is ignored.
3. When something moves in a zone, Watchee records a clip, starting 3 seconds before the motion, and can tell you.
4. Open **Events** to see the day's clips as a list with a still for each, play them, and export the ones you want to keep.

The full **User Guide** opens from **User Guide** in Watchee's window.

## What it does

- **Live view** in the main window, or a small **camera view** that can stay on top of other windows.
- **Motion zones** painted on the picture, each with its own name and a sensitivity from 1 to 15.
- **Recording** of each event with sound, encoded on your graphics card when it can. Old recordings are removed when the folder reaches the size or age you set.
- **Events** by day, with a still for each, an hour strip, a daily **timelapse** of the whole day, and **export** to H.264 or H.265.
- **Alerts** by Windows notification, [ntfy](https://ntfy.sh) (push to a phone, no account), Telegram, or email, each with its own zones, quiet time, and an optional picture. A **daily summary** if you want one.
- **Problem alerts** when the camera is lost, covered, or too dark, or when the drive fills up or a recording fails.
- **Arming schedule**: watch always, or only at the times you paint on a week grid. **Ctrl+Alt+W** pauses and resumes watching from anywhere.

## Light on your PC

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://markticulous.github.io/support/assets/modest-and-mighty-full-dark.png">
  <img src="https://markticulous.github.io/support/assets/modest-and-mighty-full-light.png" width="110" alt="Modest and Mighty, a Markticulous standard, measured">
</picture>

Watchee watches all day, so it is built to cost little while it does:

- **Small.** About 3.5 MB of program. No browser engine, no plugins, and no copy of things Windows already has: it uses Windows' own camera, video, and graphics card encoders.
- **Light while watching.** About 1.2 seconds of processor time per minute (2% of one core) and about 81 MB of memory, with the window closed.
- **Light while recording.** About 5.5 seconds of processor time per minute of recording when the graphics card does the encoding.
- **Quick.** The window opens with its content in about 30 milliseconds; a day of 500 events lists in about a tenth of a second.

## Your privacy

- Everything stays on your PC: the live picture, recordings, and events. Nothing is uploaded, and there is no Watchee account or cloud.
- Alerts go only through the channels you set up yourself, and include a picture only if you tick **Include a picture**.
- No tracking, no analytics. Apart from your alerts, the only network request is the update check to this page.

## Support Watchee

Watchee is free and always will be, with no ads and no tracking. If it gives you peace of mind, you can [buy me a coffee on Ko-fi](https://ko-fi.com/markticulous) ([why I build these](https://markticulous.com/support/?app=watchee)). Supporters are thanked in [SUPPORTERS.md](SUPPORTERS.md).

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/markticulous/Watchee/issues).

---

<sub>A Markticulous build · © Markticulous · Number plates in the screenshot are blurred.</sub>
