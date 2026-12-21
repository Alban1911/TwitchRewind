<p align="center">
  <img src="icons/icon128.png" alt="Twitch Rewind logo" width="96" height="96">
</p>

<h1 align="center">Twitch Rewind</h1>

<p align="center">
  A browser extension for Chrome, other Chromium browsers and Firefox.<br>
  It lets you rewind live Twitch streams and watch subscriber-only VODs without a subscription.
</p>

<p align="center">
  <img src="docs/screenshot-rewind.jpg" width="700" alt="A live stream being rewound: hovering the seekbar shows a preview of that moment, and the LIVE button returns to the live stream">
</p>

## Features

- **Rewind live streams.** A seekbar in Twitch's own player lets you go back to any moment since the stream started. It looks and works like Twitch's own rewind, which is reserved for Turbo users and some subscribers.
- **Previews.** Hover the seekbar to see the frame at that moment, usually one every 2 seconds. Click to play from that frame.
- **Chat replay.** While you rewind, the chat shows the messages from that moment, with their time, badges, name colors and emotes.
- **Subscriber-only VODs.** They play like any other VOD, both on their own page and when you rewind a live stream.

## Installation

The extension is not in any store yet, so it has to be installed by hand. Download [TwitchRewind.zip](https://github.com/Alban1911/TwitchRewind/releases/latest/download/TwitchRewind.zip) from the [latest release](https://github.com/Alban1911/TwitchRewind/releases/latest) and unzip it into a `TwitchRewind` folder.

### Chrome and Chromium browsers

Requires version 111 or later.

1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `TwitchRewind` folder.

Keep the folder: the browser loads the extension from it.

### Firefox

Requires version 128 or later. The extension is not signed, so Firefox only accepts it as a temporary add-on:

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and select `manifest.json` in the `TwitchRewind` folder.

Firefox removes temporary add-ons when it closes, so repeat these steps after a restart.

Firefox Developer Edition, Nightly and ESR can keep it installed. In `about:config`, set `xpinstall.signatures.required` to `false`, then rename `TwitchRewind.zip` to `TwitchRewind.xpi` and open it in Firefox.

### Updating

The extension does not update itself. Download the latest release, replace the contents of the folder, reload the extension from the extensions page, then refresh your Twitch tabs.

## Usage

1. Open a live channel. The seekbar and a **LIVE** badge appear in the player controls.
2. Hover the seekbar to preview a moment, then click or drag to go there.
3. Click **LIVE**, or the red dot at the end of the seekbar, to return to the live stream and its chat.

Twitch's own play, volume and quality controls work on the rewind too.

### Keyboard shortcuts

These work while you rewind:

| Key | Action |
|---|---|
| `Space` or `K` | Play or pause |
| `Left` / `Right` | Go back or forward 10 seconds |
| `,` / `.` | Slow down or speed up (0.25x to 2x) |
| `M` | Mute or unmute |

### Turning it off

Click the extension's icon and switch off **Enable rewind**. Subscriber-only VODs stay unlocked. To turn everything off, disable the extension in your browser.

## Which channels work

Twitch has to be recording the stream, which it does for most channels.

| Channel | Rewind | Chat replay |
|---|---|---|
| Lists its VODs | Yes | Yes |
| Has subscriber-only VODs | Yes | Yes |
| Does not list its VODs, but Twitch records the stream | Yes | No, the chat stays live |
| Is not recorded by Twitch | No | No |

Twitch has its own rewind on Affiliate and Partner channels, for Turbo users and for some subscribers. When it gives you that one, the extension leaves Twitch's seekbar in place and does not add its own.

## Limitations

- You can rewind to about 15 seconds behind live at the closest, because Twitch takes a moment to publish the recording.
- The seekbar only appears on a channel's main page (`twitch.tv/channel`), not in embedded or pop-out players.
- You cannot start a rewind while an ad is playing. The seekbar comes back when the ad ends.
- Leaving the channel ends the rewind, including when a raid takes you to another one.
- When a stream's source is in HEVC (1440p streams, for example), the rewind plays the best H.264 version instead, usually 1080p.
- Messages you send while rewinding go to the live chat.
- In Firefox, previews need version 130 or later. Before that, the seekbar only shows the time.

## Privacy

- There is no tracking and there are no analytics.
- The extension only contacts Twitch and the servers Twitch streams from. Your Twitch login is only ever sent to Twitch.
- 7TV, BTTV and FFZ emotes appear in the chat replay only if you use those extensions. They are loaded from the servers those extensions already use.
- Opening a channel downloads no video from the recording. That starts when you hover the seekbar or rewind. Each preview is a single frame, from tens to a few hundred KB.
- The extension asks for access to `twitch.tv`, where it runs, and to browser storage, where it remembers whether rewind is on.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how the extension works and how to set it up for development. To report a bug or suggest a feature, [open an issue](https://github.com/Alban1911/TwitchRewind/issues).

## Credits

- The subscriber-only VOD unlock is inspired by [TwitchNoSub](https://github.com/besuper/TwitchNoSub) by [@besuper](https://github.com/besuper).
- Video playback uses [hls.js](https://github.com/video-dev/hls.js), under the Apache 2.0 license.

This project is not affiliated with Twitch.

## License

[MIT](LICENSE)
