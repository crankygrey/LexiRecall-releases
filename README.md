# LexiRecall Releases

Public downloads for the LexiRecall Android app. The source code lives in a
private repository; this repository contains only signed APKs and version
metadata.

## Download

- **Latest APK:** [LexiRecall.apk](https://github.com/crankygrey/LexiRecall-releases/releases/latest/download/LexiRecall.apk)
- **All releases:** [Releases](https://github.com/crankygrey/LexiRecall-releases/releases)

The `LexiRecall.apk` link always points to the newest release. Every release also
includes a version-named copy, such as `LexiRecall-v1.2.1.apk`, so older versions
remain available.

## Install on Android

1. Open the download link on your Android device.
2. If Android blocks the download, go to **Settings → Security → Install unknown
   apps** and allow the browser or file manager you used.
3. Open the downloaded file and choose **Install**.
4. Turn the unknown-app permission off again after installing.

To update, download the latest APK and install it over the existing app. Only
install APKs from this repository's Releases page: the app is signed with a
fixed key, and an APK from another source may fail to install or compromise your
data. If Android reports a signature conflict, contact the maintainer instead
of uninstalling, because uninstalling removes locally saved vocabulary and
practice progress.

## How in-app updates work

The app checks for a new version when it launches and when you return to it, at
most once every six hours. You can also use **Account → App updates → Check
again**. The check reads `version.json` from the latest release here and shows
the available version and a download link.

New dictionary lookups need an internet connection. Saved words, categories,
and flashcard practice work offline.

## Release files

Each release is tagged `vMAJOR.MINOR.PATCH` and contains:

| File | Purpose |
| --- | --- |
| `LexiRecall.apk` | The latest signed APK; used by the in-app download link |
| `LexiRecall-vX.Y.Z.apk` | A frozen copy of that specific version |
| `version.json` | Version, version code, tag, download URL, release URL, and publish time |

Example `version.json`:

```json
{
  "version": "1.2.1",
  "version_code": 10201,
  "tag": "v1.2.1",
  "download_url": "https://github.com/crankygrey/LexiRecall-releases/releases/latest/download/LexiRecall.apk",
  "release_url": "https://github.com/crankygrey/LexiRecall-releases/releases/tag/v1.2.1",
  "published_at": "2026-11-29T00:00:00Z"
}
```

The Android version code follows `MAJOR * 10000 + MINOR * 100 + PATCH`, so
`v1.2.1` becomes `10201`.

## Attribution

Dictionary content is sourced from the Free Dictionary API (Wiktionary,
CC BY-SA 3.0), FreeDictionaryAPI.com (Wiktionary, CC BY-SA 4.0), and Datamuse.
Full attribution is shown inside the app.
