# Dawnloader

A free, ad-free audio and video downloader for Android, built on [yt-dlp](https://github.com/yt-dlp/yt-dlp).

Paste a link, pick a quality, done. No account, no subscription, and nothing to install alongside it.

## Download

**[Get the latest version](https://github.com/dawnloader-app/Dawnloader/releases/latest)** and tap the `.apk` under Assets on that page.

- One file, about 68 MB. Everything it needs (yt-dlp, Python, FFmpeg, aria2) is inside it.
- arm64 phones (any phone from the last several years), Android 7.0 or newer.
- To install: open the downloaded file, allow "install from this source" when Android asks, then open the app.

## First run

Open **Settings -> Folders -> Access all files** and allow it once. Android 11 and newer need that for the app to move finished files into your Downloads folder.

## How to use it

1. Copy a video link from any site, or share it to Dawnloader from another app.
2. Choose the quality or format you want, or use quick download to start straight away.
3. The file lands in `Download/Dawnloader/Video` or `Download/Dawnloader/Audio` and appears in your gallery and file manager.

It downloads from the 1,000+ sites yt-dlp supports, not only YouTube. Playlists, audio-only, subtitles, chapters and SponsorBlock are all there when you need them.

## Updating

New builds appear on the [releases page](https://github.com/dawnloader-app/Dawnloader/releases). Install the new APK over the old one; settings and history are kept. The app can also check for updates itself.

## About this project

Dawnloader is a fork of [YTDLnis](https://github.com/deniscerri/ytdlnis) by Denis Cerri, used under the GPL-3.0 licence. All credit for the original app goes to its author and contributors. The upstream source lives at [github.com/deniscerri/ytdlnis](https://github.com/deniscerri/ytdlnis).

Licence: [GNU General Public License v3.0](LICENSE).
