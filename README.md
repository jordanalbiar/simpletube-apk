![SimpleTube cover](cover.png)

# SimpleTube

SimpleTube is a simple YouTube player for Android, built for the Motorola Razr. Paste a link or type a name, and the first result plays right away at the best quality on offer. Download it while it streams and the file stays on your phone.

Optimized for the Motorola Razr and Android 16.

Website: https://jordanalbiar.github.io/simpletube/

![The SimpleTube website](simpletube-shot-hero.png)

## How it works

![How SimpleTube works](how-it-works.png)

## What it does

- Paste a YouTube link or search by name, the first result plays immediately
- Plays at the highest quality the video has, up to 2160p
- Downloads videos to keep on your phone, and plays them offline from its own file player
- Background audio, so the sound keeps going when you lock the screen or switch apps
- Queue with auto-advance, favorites, history, and a live terminal log
- Cover screen widget for the Razr, with the video filling the mini back screen
- Audio-only mode, sleep timer, and a Surprise Me shuffle
- Subscriptions feed from your followed channels, fetched fast over lightweight RSS, with an incremental refresh that only adds what is new since your last refresh
- Notification panel widget: what is playing or paused, with play, pause, and stop, on a custom card with the video thumbnail blurred behind it. Turn it off in Settings, App methods, like picture-in-picture
- Device performance presets: LOW, BALANCED, and HIGH, plus reset to defaults
- Widgets and picture-in-picture controls, with play, pause, next, and stop
- Player settings: default quality, playback speed, autoplay, and loop
- Background audio picks the original-language track when a video has several languages
- Home mini player: going home keeps the video playing and shrinks it to a small player with play and pause, tap it to go back to the full player
- Subscriptions badge on the home button shows the live feed count and updates as the feed builds, Following badge shows the full count
- Search results open full window, related thumbnails show a loading spinner with the percentage while paused, and Past Reports open over the log text in Logs
- Autoplay from a full-screen video goes full screen again three seconds into the next video
- Panels block taps, so nothing behind an open panel can be hit, and the mini screen buttons are smaller
- Picture-in-picture after a search reports embed errors and reloads the embed once if it has not started in 15 seconds
- Widget transport buttons show glyphs only on a narrow widget, under 340dp
- Mic search lands back on the home screen, the app does not open after a voice search
- Subscriptions, Following, Trending, Live, New Music, the mini player, the YouTube pill, and the AUD and AUTO toggles hide in the picture-in-picture window and come back on exit
- Update downloads show live progress, with percentage, bytes, and speed, and the install screen opens when the download finishes
- Pause and resume buttons read the right way round, the mini player sits above the logo on the home page, and the audio-only card has a FULL PLAYER button to go back to the full player
- History rows have a Watch Later button next to the favorite heart
- Shorts toggle in search, subscriptions, and channel feeds, with Shorts hidden by default
- Favorites has a Shorts tab, with its own empty-state illustration
- Settings has a Download button with a GitHub icon when an update is available: tap it and the download starts, with live percentage, bytes, and speed below it, and the button stays disabled while it downloads
- An Install button appears on the right of the Download button once the download finishes, with the version and file size under the row, and both buttons hide after install until a new check finds a newer download
- TRENDING, LIVE, and NEW MUSIC sit directly under the logo on the front page, with no space between
- A finished update download never blocks the next one, and installing a version clears its install offer, so a stale install line is gone
- The controller widget keeps its feed list when resized small, scrollable even if only a row or two fits
- New launcher icon: a glossy red chemistry tube with a white play triangle and red fluid dripping from the open end, on black
- PLAY ALL on each Favorites playlist queues the whole playlist in order and starts the first video, replacing the current queue
- Videos already watched stay in the queue, grayed out and scrolled up out of view, scroll back to see them all, tap one to play it again
- SAVE AS PLAYLIST in the Queue panel exports the full queue in order, played plus current plus upcoming, as a new Favorites playlist

## New illustration art

![Radio mode banner](radio-banner.webp)

Radio Mode: when the queue runs out, it keeps playing the next video automatically.

![Audio only banner](audio-only-banner.webp)

Audio Only: plays just the sound, with no video.

![Sleep timer banner](sleep-timer-banner.webp)

Sleep Timer: stops playback after a set time.


## The app

![The app, live on the website](simpletube-shot-app.png)

## Cover screen

![The cover screen section of the website](simpletube-shot-cover.png)

## Install

1. Download **simpletube-v2.29.apk** from this repo, or from the website
2. Open the APK on your Android phone and allow installs from unknown sources when asked
3. Install it right over your current version. Your queue, favorites, and downloads carry over

Requires Android 8 or newer. It is not on the Play Store. Optimized for the Motorola Razr and Android 16.

![Download SimpleTube](simpletube-shot-download.png)

## v2.29

- PLAY ALL on each Favorites playlist queues the whole playlist in order and starts the first video, replacing the current queue
- Videos already watched stay in the queue, grayed out and scrolled up out of view, scroll back to see them all, tap one to play it again
- SAVE AS PLAYLIST in the Queue panel exports the full queue in order, played plus current plus upcoming, as a new Favorites playlist, with the name asked in a dialog prefilled Queue, and a queue longer than 500 exports the first 500

## Disclaimer

SimpleTube is an educational passion project, built for fun and not for profit. It is provided as is, with no warranty of any kind. Use it at your own risk.

It is not affiliated with, endorsed by, or connected to YouTube or Google in any way. YouTube is a trademark of Google LLC.

By downloading the APK, you accept full responsibility for the app, for installing it on your device, for how you use it, and for anything that follows from that. You are responsible for respecting creators and copyright, and for following the laws that apply to you. The app runs on your phone and sends nothing to my servers, and it collects no account or activity data. YouTube may observe the requests the app makes to play or fetch a video. If you do not accept that, do not install it.

## Credits

Built by Jordan Albiar. Video lookup and stream resolving use the open source NewPipeExtractor library.
