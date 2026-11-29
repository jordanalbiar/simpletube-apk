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

1. Download **simpletube-v2.1.apk** from this repo, or from the website
2. Open the APK on your Android phone and allow installs from unknown sources when asked
3. Install it right over your current version. Your queue, favorites, and downloads carry over

Requires Android 8 or newer. It is not on the Play Store. Optimized for the Motorola Razr and Android 16.

![Download SimpleTube](simpletube-shot-download.png)

## v2.1

- History illustration fits its page, with a flat red arrow in place of the crayon-looking one
- Subscriptions feed no longer scrolls you up while it loads, thumbnails never flash 0%, and the feed preloads on launch
- Home SUBSCRIPTIONS badge shows the live feed count and updates as the feed builds, home FOLLOWING badge shows the full count
- Player settings: default quality, playback speed, autoplay, and loop
- Background audio picks the original-language track when a video has several languages
- Home badges and the queue badge sit on top of their buttons
- Queue then watch crash fixed with a heap headroom guard: caches clear before playback when the heap is nearly full, and the launch preload and background fetches back off while a video plays
- Search results open full window like the other panels
- Related thumbnails show a loading spinner with the percentage while paused
- Past Reports open over the log text in Logs, from a button between SAVE LOG and COPY DIAGNOSTICS LOG
- Autoplay from a full-screen video goes full screen again three seconds into the next video
- All 13 panels block taps, so nothing behind an open panel can be hit
- Home mini player with play and pause: going home keeps the video playing and shrinks it to the mini player, tap it to return to the full player
- Subscriptions badge updates live as the feed builds, and the mini screen buttons are smaller

## Disclaimer

SimpleTube is an educational passion project, built for fun and not for profit. It is provided as is, with no warranty of any kind. Use it at your own risk.

It is not affiliated with, endorsed by, or connected to YouTube or Google in any way. YouTube is a trademark of Google LLC.

By downloading the APK, you accept full responsibility for the app, for installing it on your device, for how you use it, and for anything that follows from that. You are responsible for respecting creators and copyright, and for following the laws that apply to you. The app runs on your phone and sends nothing to my servers, and it collects no account or activity data. YouTube may observe the requests the app makes to play or fetch a video. If you do not accept that, do not install it.

## Credits

Built by Jordan Albiar. Video lookup and stream resolving use the open source NewPipeExtractor library.
