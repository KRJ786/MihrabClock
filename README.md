# Mihrab Home Clock

An adhān clock for an always-on tablet at home. It shows the time, the Hijrī date and the day's ṣalāh times, and plays the adhān and scheduled duʿās automatically.

**Open the clock:** https://krj786.github.io/MihrabClock/
**Android app:** [download MihrabClock.apk](https://github.com/KRJ786/MihrabClock/releases/latest/download/MihrabClock.apk)

## What it does

- **Ṣalāh times** for 12 GTA locations from time.masumeen.org (Brampton NW by default), or your own timetable. Imsāk, Fajr, Ẓuhr and Maghrib are shown, and Sunrise, Sunset and Midnight can be added.
- **Hijrī date and occasions** from jaffari.org: wilādāt, shahādāt, Eids and special days.
- **Adhān** at each chosen prayer, with its own volume for each one. You can use a gentle chime or your own recording.
- **Scheduled recordings** such as Duʿāʾ ʿAhd, at a set time or a number of minutes before or after a prayer, each with its own volume. Recordings can be uploaded, added from Google Drive, or played from YouTube.
- **Backgrounds and colours** that change with each Islamic month, with five photos per month that rotate.
- **Widgets** for the clock, prayer times, weather and a live security camera, which you can move, resize or remove.
- **Weather** from Open-Meteo. Tapping it opens The Weather Network app.
- **Screen control:** the clock sleeps when nobody is using it and wakes for the adhān, a scheduled recording, movement in front of the tablet, or a visitor at the camera.

## Android app

The app shows the clock full screen and adds things a browser can't do:

- turns the screen on for the adhān, even when it's switched off
- shows a live view of a Reolink camera, and opens it full screen when the camera sees someone
- wakes the clock when the tablet's front camera notices movement (experimental)
- downloads recordings from Google Drive and keeps them on the tablet

Updating the app keeps all settings, recordings and the camera setup.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole clock (one page) |
| `data.json` | Ṣalāh timetables and Hijrī dates, refreshed every day |
| `bg/` | Background photos, five for each month |
| `.github/workflows/update-data.yml` | Refreshes `data.json` daily |
| `.github/workflows/build-app.yml` | Builds the Android app and publishes it as a release |
