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

1. Download **simpletube-v2.15.apk** from this repo, or from the website
2. Open the APK on your Android phone and allow installs from unknown sources when asked
3. Install it right over your current version. Your queue, favorites, and downloads carry over

Requires Android 8 or newer. It is not on the Play Store. Optimized for the Motorola Razr and Android 16.

![Download SimpleTube](simpletube-shot-download.png)

## v2.15

- Shorts toggle in search, subscriptions, and channel feeds: Shorts are hidden by default, tap SHORTS in the sort row to show them, tap again to hide them, with no re-fetch and the state kept across restarts
- Favorites gets a Shorts tab: a chip between the playlist chips and Watch Later that shows every favorited Short across all playlists, with its own empty-state illustration
- Update downloads show live progress in Settings, with percentage, bytes downloaded out of total, and speed, and the install screen opens when the download finishes, with no double download and a tappable status line to install after granting permission
- Pause and resume buttons read the right way round on every player surface
- The audio-only card sits above the logo on the home page, and a FULL PLAYER button plus taps on the card thumbnail or title take you back to the full-size player
- History rows show a Watch Later button next to the favorite heart

## Disclaimer

SimpleTube is an educational passion project, built for fun and not for profit. It is provided as is, with no warranty of any kind. Use it at your own risk.

It is not affiliated with, endorsed by, or connected to YouTube or Google in any way. YouTube is a trademark of Google LLC.

By downloading the APK, you accept full responsibility for the app, for installing it on your device, for how you use it, and for anything that follows from that. You are responsible for respecting creators and copyright, and for following the laws that apply to you. The app runs on your phone and sends nothing to my servers, and it collects no account or activity data. YouTube may observe the requests the app makes to play or fetch a video. If you do not accept that, do not install it.

## Credits

Built by Jordan Albiar. Video lookup and stream resolving use the open source NewPipeExtractor library.
