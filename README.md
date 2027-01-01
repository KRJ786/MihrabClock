# Mihrab Home Clock

An adhān clock for an always-on tablet at home. It shows the time, the Hijrī date and the day's ṣalāh times, plays the adhān and scheduled duʿās automatically, and changes its look with each Islamic month.

**Open the clock:** https://krj786.github.io/MihrabClock/
**Android app:** [download MihrabClock.apk](https://github.com/KRJ786/MihrabClock/releases/latest/download/MihrabClock.apk)

Clock version 1.40 · App version 1.0.10 or later

## Ṣalāh times

- **12 GTA locations from time.masumeen.org**, Brampton NW by default. The timetables update automatically every day.
- **Cities around the world**, worked out with the Jaʿfarī method, or any spot by latitude and longitude (using the tablet's own time zone).
- **Your own timetable:** paste one day per line with just Fajr, Ẓuhr and Maghrib. Imsāk (5 minutes before Fajr), sunrise, sunset and midnight are worked out for you. A full year copied from time.masumeen.org works too.
- Imsāk, Fajr, Ẓuhr and Maghrib are shown by default. Sunrise, Sunset and Midnight can be added. Midnight is halfway between sunset and Fajr, the same as time.masumeen.org.
- The next prayer is highlighted, and after Maghrib the clock shows tomorrow's times.
- **Refresh clock data** at the bottom of Settings fetches the latest ṣalāh times, Hijrī dates, occasions and weather straight away.

## Hijrī date and occasions

- **Hijrī dates and occasions from jaffari.org:** wilādāt, shahādāt, wafāts, Eids and special nights. Each is named Wilādah, Shahādah or Wafāt. Dates for later months stay provisional until each month's moon sighting.
- Because programmes are held the evening before, the clock shows an occasion as **"Tomorrow night"** two days before, **"Tonight"** the day before, and **"Today"** on the day. All three are highlighted in the Occasions list.
- The Occasions list shows what's coming up, with simple countdowns ("in 5 days", "next week", "in about 2 months").

## Adhān and schedule

- **Adhān** at each chosen prayer, with its own volume and a test button for each. An Imsāk reminder plays a gentle chime.
- **Scheduled recordings** such as Duʿāʾ ʿAhd. Each plays at a set time or a number of minutes before or after a prayer, on chosen days of the week, with its own volume.
- **My recordings:** upload MP3 or WAV files, download from a Google Drive link (kept on the tablet), or play from YouTube (needs the internet).

## Backgrounds and colours

- **10 photos for every Islamic month** (120 in all): shrines, masājid and calligraphy, plus nature photos shared across the year.
- **Photo mix:** choose how this month's photos and nature photos alternate, from "Only this month's photos" to "More nature (1 month, 3 nature)". Muḥarram and Ṣafar only use calm nature photos. Photos rotate on a timer you choose and don't repeat until all of them have been shown.
- **Painted scenes** for each month, or a plain colour, as alternatives to photos.
- **Manage backgrounds** (Settings › Look):
  - open any month or the nature photos to see all of them
  - add your own photos to any month or to nature (cropped to 16:9 automatically)
  - hide a built-in photo you don't like, or remove one you added
  - tap a photo to preview it on the clock, set it to light or dark, choose its colours with a colour picker (with a reset), or mark a nature photo as calm or bright
  - photo credits for the Wikimedia Commons photos
- **Next photo** (Settings › Look) skips to the next background straight away. The photo on the clock now is outlined in Manage backgrounds.
- **Boxes on the clock** (Settings › Look): transparency, corner roundness, blur, and how much shading sits over the photo. While you drag a slider, the menu steps aside so you can see the clock change.
- **Mode:** Follow device (switches with the tablet's own light and dark setting, for example at sunset), Match the background (each photo has its own light or dark mode), Light, or Dark.
- **Colours:** match the background photo, or choose one of six themes.

## Widgets

- The clock and dates, prayer times, weather and a live camera can each be moved, resized, shown or hidden. The text resizes to fit.
- Landscape and portrait keep their own layouts.

## Weather

- **Weather from Open-Meteo:** the temperature, conditions and feels-like temperature, plus 0 to 7 hours and 0 to 7 days ahead.
- **Weather alert icon from Environment Canada:** appears in the corner of the weather box when a warning, watch, advisory or statement is in effect. The icon matches the alert (rain, snow, ice, wind, storm, fog or smoke, heat or cold). It's red for warnings and amber for watches. Tap it to read the full alert; close it with the X or by tapping outside.
- °C or °F. Tapping the weather opens The Weather Network app.
- All weather settings are under Settings › Location & weather.

## Screen

- The clock sleeps (screen off) when nobody is using it. It wakes for the adhān, a scheduled recording, movement in front of the tablet, or a visitor at the camera.
- Keep the screen on from sunrise to sunset, or between set times.
- The buttons at the bottom stay hidden until you tap the bottom of the screen.
- Menus open as a box in the middle of the screen, one section at a time, with smooth animations.
- Bottom buttons can show icons and words, or icons only.
- The audio player matches the other boxes and shows the time played and total length, like 2:44 / 8:23.

## Android app

The app shows the clock full screen and adds things a browser can't do:

- **Turns the screen on for the adhān**, even when it's switched off. The "tap to open" notification clears itself after 3 seconds.
- **Follows the tablet's light and dark mode** as it changes during the day.
- **Live Reolink camera view** in a widget, from a stream that runs continuously so it opens instantly.
- **Opens the camera full screen** when the camera sees a person, a car or any movement. It uses the camera's own smart detection and the detection areas set in the Reolink app. It goes back to the clock 10 to 60 seconds after they leave. The clock shows blurred and darkened behind the picture, with adjustable blur and darkness. Wide 32:9 cameras are supported.
- **Motion sensing:** wakes the clock when the tablet's front camera notices movement, all the time, from sunset to sunrise, or between set times. Nothing is recorded or sent anywhere.
- **Downloads recordings from Google Drive** and keeps them on the tablet.
- **App shortcuts:** open any app on the tablet from a button at the bottom or from an App shortcuts widget, each with the app's own icon.
- **Starts by itself** after the tablet restarts.

Updating the app keeps all settings, recordings, photos and the camera setup. Settings, recordings and added photos are stored only on the device.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole clock (one page) |
| `data.json` | Ṣalāh timetables and Hijrī dates, refreshed every day |
| `bg/` | Background photos, 10 for each month |
| `bg/thumbs/` | Small copies of the photos for the Manage backgrounds menu |
| `.github/workflows/update-data.yml` | Refreshes `data.json` daily |
| `.github/workflows/build-app.yml` | Builds the Android app and publishes it as a release |

## Sources

Ṣalāh timings from [time.masumeen.org](https://time.masumeen.org/) · Hijrī dates and occasions from [jaffari.org](https://jaffari.org/) · Weather from [Open-Meteo](https://open-meteo.com/) · Weather alerts from [Environment Canada](https://weather.gc.ca/) · Some photos from [Wikimedia Commons](https://commons.wikimedia.org/) (credits in the clock)
