# CHANGELOG

## 0.3.1

- **`file()` is named with the asset's extension** (`…/contents/<hash>.mp4`, a link to the content, not a copy). A path
  without one couldn't be played or shown: AVFoundation refused a video as "Cannot Open: This media format is not
  supported" (OSStatus -12847), and web views judge a page by its name. The links go with their content when it's
  removed, and they aren't counted as kept content.

## 0.3.0

- **Listings per server:** a kept listing is named after the app's server and project as well as the user (winche_core
  1.2.0's `storageKeyFor`; signed out too), so one on another server, project or the emulator is never read as this
  one's. One kept before, named after the user alone, is taken over the first time.
- Needs winche_core 1.2.0.

## 0.2.0

- **Download progress:** `file()` and `bytes()` take `onProgress: (received, total)`, the bytes downloaded so far and the
  file's size. Everyone waiting on the same download hears it; a file already on the device reports all of it at once.

## 0.1.1

- Needs winche_core 1.1.1: its error messages never carry a signed link's signature, a token or a password.

## 0.1.0

* **`WincheAssets`**: an app's versioned content from Winche Assets (`/assets/v1`). `sync()` takes the release a
  channel points at (a 304 when it hasn't changed) and downloads the `prefetch` paths; `bytes`, `text`, `json` and
  `file` read from the device, downloading on first use. Everything is kept for offline use (contents once by hash,
  listings per user), within `maxCacheBytes`.
* Downloads come through the server's signed links without the user's token, and are checked against their hash.
