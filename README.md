![SimpleTube cover](cover.png)

# SimpleTube

SimpleTube is a simple YouTube player for Android, built for the Motorola Razr. Paste a link or type a name, and the first result plays right away at the best quality on offer. Download it while it streams and the file stays on your phone.

Optimized for the Motorola Razr and Android 16.

Website: https://jordanalbiar.github.io/simpletube/

SimpleTube for Linux is a separate desktop version, v1.0.1 as an AppImage: https://github.com/jordanalbiar/simpletube-linux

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
- TRENDING, LIVE, and NEW MUSIC sit above the logo on the front page, not under it
- A finished update download never blocks the next one, and installing a version clears its install offer, so a stale install line is gone
- The controller widget keeps its feed list when resized small, scrollable even if only a row or two fits
- New launcher icon: a glossy red chemistry tube with a white play triangle and red fluid dripping from the open end, on black
- PLAY ALL on each Favorites playlist queues the whole playlist in order and starts the first video, replacing the current queue
- Videos already watched stay in the queue, grayed out and scrolled up out of view, scroll back to see them all, tap one to play it again
- SAVE AS PLAYLIST in the Queue panel exports the full queue in order, played plus current plus upcoming, as a new Favorites playlist
- HIDE WATCHED switch in the Subscriptions panel hides videos already in Watch History from the feed, and the badge counts only what remains
- Drag to reorder the queue: long-press a row and drag it up or down, order updates live and persists with the queue
- Downloads on Wi-Fi only toggle in Settings: when on, downloads wait on mobile data with a plain Waiting for Wi-Fi status and resume when Wi-Fi returns
- Copy link at current time at the top of the share window copies the video link with the current playback position as a timestamp
- Progress bar on thumbnails: a thin red bar along the bottom edge of the thumbnail shows how far through the video you are, from the saved resume position
- Overlay title and play bar removed for the embed, YouTube's own controls are back: tap the video to pause, its own seek bar, title card, and fullscreen button, no red pause button anywhere for the embed
- Embed error 101/150 falls back to playing the audio and says so plainly in the status
- A Load with NSFWYouTube button appears for age-restricted videos, opt-in per video, tap it again to go back to the standard embed
- No zoom while minimized: the video resets to unzoomed when you go home, and drag and pinch are ignored while the mini player is showing
- Mini player collapse toggle: tap the chevron to shrink the mini player to a mini mini player with just a tiny thumbnail, title, description, time, and a small play and pause button
- The SimpleTube logo shows below the player while minimized, bare on the black background with no gradient box, whether the video is playing or paused
- RESUME sits over the video itself when paused on the home screen, centered where the play button is, and the old paused card with the gradient box is gone
- Spacing between the video player and the TRENDING, LIVE, and NEW MUSIC row, and between the player and the SUBSCRIPTIONS and FOLLOWING row
- The video picture stays put when you pause and play, anchored to the top of the player slot instead of recentering
- Tapping the cover widget logo when everything is stopped opens the app to the home page with no video playing
- Widget text search runs in its own task, so the search window opens alone and closes back to the home screen, the app never opens
- Widget search results show thumbnails, downloaded with the search so the list shows pictures, not blank boxes
- The SimpleTube logo is bigger and sits below the TRENDING, LIVE, and NEW MUSIC buttons, filling the space down to the bottom bar
- The minimized video is full aspect ratio at full width, with nothing cut off at the bottom
- RESUME sits over YouTube's own play button when paused on the home page
- The Load with NSFWYouTube button now appears for age-restricted videos while minimized too
- Search and the home discovery feed no longer crash on Android 10, 11, and 12: the video lookup library used a method that only exists from Android 13 on, and it now uses the older method on those devices instead
- Search works on Android 10, 11, and 12: the build now backports the newer library calls those devices were missing, so a search no longer crashes partway through the results
- Search works again on Android 10, 11, and 12 and on the Razr: v2.35 backported the newer library calls but left the helper class they use out of the app, so search crashed on every device, and v2.36 puts that class back in

## New illustration art

![Radio mode banner](radio-banner.webp)

Radio Mode: when the queue runs out, it keeps playing the next video automatically.

![Audio only banner](audio-only-banner.webp)

Audio Only: plays just the sound, with no video.

![Sleep timer banner](sleep-timer-banner.webp)

Sleep Timer: stops playback after a set time.

![Downloads, empty](downloads_empty.webp)

Downloads, empty: nothing saved yet. Finished downloads land here with size and date, ready to play offline.

![Queue, empty](queue_empty.webp)

Queue, empty: tap Q on any video to line it up. When one ends, the next starts on its own.

![Favorites, empty](favorites_empty.webp)

Favorites, empty: heart anything to save it to a playlist that stays until you remove it.

![Watch history, empty](watch_history_empty.webp)

Watch history, empty: the last 50 plays land here, with how many times each one was watched.

![Subscriptions, empty](subscriptions_empty.webp)

Subscriptions, empty: follow a channel and its newest videos land in the feed, newest first.

![Favorite Shorts, empty](favorite_shorts_empty.webp)

Favorite Shorts, empty: Shorts you heart get their own tab, so they never mix into the long videos.


## The app

![The app, live on the website](simpletube-shot-app.png)

## Cover screen

![The cover screen section of the website](simpletube-shot-cover.png)

## Install

1. Download **simpletube-v2.36.apk** from this repo, or from the website
2. Open the APK on your Android phone and allow installs from unknown sources when asked
3. Install it right over your current version. Your queue, favorites, and downloads carry over

Requires Android 8 or newer. It is not on the Play Store. Optimized for the Motorola Razr and Android 16.

![Download SimpleTube](simpletube-shot-download.png)

## v2.36

- Search crash fix, third round: v2.35 backported the newer library calls that Android 10, 11, and 12 were missing, but the helper class those calls use was never put into the app, so search crashed on every device, Razr included, with a missing class error. v2.36 packages that helper class in the app, so search and the home discovery feed work again on Android 10, 11, and 12 and on the Razr. One honest limit: importing a Takeout CSV on a device below Android 13 can still crash, that one call is not covered by the backport

## Disclaimer

SimpleTube is an educational passion project, built for fun and not for profit. It is provided as is, with no warranty of any kind. Use it at your own risk.

It is not affiliated with, endorsed by, or connected to YouTube or Google in any way. YouTube is a trademark of Google LLC.

By downloading the APK, you accept full responsibility for the app, for installing it on your device, for how you use it, and for anything that follows from that. You are responsible for respecting creators and copyright, and for following the laws that apply to you. The app runs on your phone and sends nothing to my servers, and it collects no account or activity data. YouTube may observe the requests the app makes to play or fetch a video. If you do not accept that, do not install it.

## Credits

Built by Jordan Albiar. Video lookup and stream resolving use the open source NewPipeExtractor library.
