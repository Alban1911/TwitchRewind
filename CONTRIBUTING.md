# Contributing to Twitch Rewind

Contributions are welcome. To report a bug or suggest a feature, [open an issue](https://github.com/Alban1911/TwitchRewind/issues). For bugs, include the console log (`F12` on the Twitch tab, lines starting with `[TwitchRewind]`).

## Setup

The extension is plain JavaScript, with no build step and no framework.

1. Fork and clone the repository.
2. Load the folder in your browser, as described in the [README](README.md#installation).
3. After a change, reload the extension from the extensions page, then refresh the Twitch tab.

## Project structure

```
manifest.json        Manifest V3, shared by Chrome and Firefox
src/
  inject.js          Rewind, seekbar, previews and chat replay
  vod-unlock.js      Subscriber-only VOD unlock
  content.js         Loads inject.js and passes it the on/off setting
  popup.html, .js    On/off switch
  styles.css         Seekbar, LIVE badge and chat replay styles
lib/hls.min.js       hls.js, plays the recordings
```

Most changes happen in `src/inject.js`.

## How it works

The comments in the code cover the details. In short:

1. **Finding the recording.** `fetchCurrentVod()` asks Twitch for the VOD being recorded. If the channel lists none, `findUnlistedVod()` looks for the recording on Twitch's servers.
2. **Playing it.** hls.js plays the recording in a second video, on top of Twitch's player, which is muted. When Twitch refuses access (subscriber-only) or lists no VOD, `directVodUrl()` builds the playlist from the files on Twitch's servers.
3. **Controls.** The seekbar and LIVE badge go inside Twitch's control bar. Twitch often redraws that bar, so a watchdog puts them back.
4. **Previews.** Twitch has no thumbnails for a live stream, so the extension downloads the keyframe nearest to the pointer and decodes it with WebCodecs.
5. **Chat replay.** A panel covers the live chat and shows the VOD's messages, following the video's time.
6. **Subscriber-only VOD pages.** `vod-unlock.js` patches Twitch's player worker. When Twitch refuses a VOD, it returns a playlist built from the files on Twitch's servers.

## Guidelines

- Keep the code identical for Chrome and Firefox, and test in both.
- Test a normal channel, a subscriber-only one and one that lists no VODs.
- Test switching channels without reloading the page.
- After returning to live, Twitch's player must be as it was: volume, quality and playback.
- Do not add listeners inside `injectControls()`, because it runs repeatedly. Use the document-level handlers.
- Do not probe Twitch's video servers with `HEAD`. Their answers have no CORS headers, so the request fails.
- If Twitch shows its own rewind (`nativeRewind()`), the extension must not add a second seekbar.
- Do not contact any new third-party server. Emotes come only from the servers the viewer's own chat extensions use.
