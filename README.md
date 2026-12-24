# Revived Watch Together

Watch Loklok together with friends — live rooms, synced playback, episodes, subtitles and chat. Works on 32-bit and 64-bit Android phones.

## What's new in v2.8

- Made for mobile data: large room replies are split into MTU-safe chunks so joins and state updates stop fragmenting and timing out on 4G.
- The phone reassembles chunks cleanly and retries missing pieces safely; ACK/NACK deduplication prevents repeated room actions.
- More patient UDP timeouts on slower cellular links, while old servers and older app builds stay compatible.

## What's new in v2.7

- Cleaner player icons: padlock, 10-second skip arrows, and a proper volume icon.
- Subtitle lists now load completely for viewers, matching the host's full language list.
- Automatic centered notices in chat when playback is paused or resumed.
- Members can now see each other's profile pictures in the room and chat.

## What's new in v2.6

- Network retries no longer repeat chat messages or other room actions; duplicate packets are acknowledged and safely ignored.
- More reliable room updates on unstable mobile connections.

## What's new in v2.5

- Hosts can now remove a specific viewer from the room.
- Viewers who leave are removed from the member list right away.
- Faster, more reliable stream and subtitle loading when joining a room that is already playing.
- Third-party ad networks are blocked inside the app, and subscription promo tiles/popups on the home screen are hidden.

## What's new in v2.4

- Full native-style player controls: lock, ±10s skip, brightness & volume sliders, fullscreen layout, playback speed, episodes grid, and clarity panel.
- English subtitles are listed and selected by default when available, with subtitle size, position, colour and background settings.
- Subtitles retry automatically if a track fails to load.
- Playback recovers automatically on slow or broken connections.
- New in-app update prompt with a visible download progress bar.

## Screenshots

![Watch Together lobby](screenshots/lobby.png)
![Watch Together room](screenshots/room.png)

## Download

**Direct download (one tap):**
https://raw.githubusercontent.com/kopyolmao/loklok-mod-releases/main/loklok-watch-together-v2.8.apk

1. Tap the direct link above and download the APK.
2. Install it on your Android phone (allow "Install unknown apps" if asked).
3. Open Loklok and tap **Together** on the home screen or on any show/movie page.

New versions will be offered automatically inside the app when available.
