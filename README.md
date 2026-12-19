# RungeBot clip

An animated page that plays one random clip of a Twitch channel inside a [RungeBot](https://rungebot.app) frame, with an optional message. Its background is transparent, to embed it in a stream overlay. It fits any size, centered (its shape is 4:3).

`https://nicolas-meilan.github.io/clip/?canal=twitch&vol=0.2&dur=40&texto=Thanks for the raid!`

| Parameter | What it is | Default |
|---|---|---|
| `canal` | The channel's login. Without it there is no clip | none |
| `texto` | The message, up to 140 characters | none |
| `vol` | The volume, from 0 to 1 | `0.2` |
| `dur` | Seconds the overlay shows the page: it leaves just before | `40` |

The logo and the message come first, and the frame opens when the clip is ready. It also leaves when the clip ends; without a clip, the logo and the message stay for 10 seconds. Clips come from the public API of [twitch.so](https://twitch.so), a third-party service.
