<div align="center">

<img src="downloader.ico" width="112" alt="mr man's downloader icon">

# Mr Man's Downloader

**THE SOURCE.ZIP WILL NOT BE UPDATED, YOU MUST DOWNLOAD THE EXE AND PUT IT IN IT'S OWN SEPARATE FOLDER FOR THE DOWNLOADER TO WORK**

**ANY BUGS/SUGGESTIONS SHOULD BE POSTED INSIDE OF THE DISCORD: https://discord.gg/x6PMJamHfY**


**Paste a link, get the file.** A desktop downloader for SoundCloud, YouTube, TikTok and Instagram,
with a converter, tag editor, cover-art extractor, duplicate finder and deleted-track finder built in.

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-ff3fd0?style=for-the-badge&labelColor=0c1224)](#download)
[![Python](https://img.shields.io/badge/python-3.10%2B-b6f000?style=for-the-badge&labelColor=0c1224)](#download)
[![Qt](https://img.shields.io/badge/UI-PySide6%20%2F%20Qt%206-7dd3fc?style=for-the-badge&labelColor=0c1224)](https://doc.qt.io/qtforpython-6/)
[![Version](https://img.shields.io/badge/version-1.1.1-ff3fd0?style=for-the-badge&labelColor=0c1224)](../../releases)

[Download](#download) &nbsp;&middot;&nbsp; [Features](#features) &nbsp;&middot;&nbsp; [Themes](#themes) &nbsp;&middot;&nbsp; [FAQ](#faq) &nbsp;&middot;&nbsp; [Disclaimer](#disclaimer)

<br>

<img src="docs/screenshots/hero.png" alt="The Downloader tab in the dark and light themes" width="100%">

<sub>Dark theme (left) and light theme (right)</sub>

</div>

<br>

> [!IMPORTANT]
> **Instagram stories/posts not downloading?** That's gallery-dl not being updated by its devs, not a bug in this app. Please wait for the gallery-dl devs to fix it.

<br>

## Download

1. Grab **`mr mans downloader.exe`** from the [latest release](../../releases/latest).
2. Put it in its own folder (it keeps its settings and helper tools next to itself) and run it.
3. On first launch it checks for **yt-dlp**, **ffmpeg** and **gallery-dl** and offers to install
   anything missing, straight from each project's official download.

That's it. No installer, no Python needed.

> [!NOTE]
> The exe is not code-signed, so Windows SmartScreen may say *"Windows protected your PC"* the first time.
> Click **More info** and then **Run anyway**.

<br>

## Features

<table>
<tr>
<td width="50%" valign="top">

### Downloader
- Paste one link **or several at once**; they run as a queue, one after another.
- **SoundCloud** artist pages grab every track. **YouTube** music channels can be detected and saved as MP3.
- **Instagram and TikTok** go through gallery-dl, so whole carousels (photos and videos) come down in one go.
- Video presets (best MP4 / MKV / any, 1080p, 720p, 480p), **audio only** in mp3, m4a, opus or flac at the quality you pick, subtitles, full playlists.
- Files are sorted into `MrManDownloads / SoundCloud | Instagram | YouTube | Other`, one folder per downloaded item.
- Optional archive skips anything a playlist or channel already gave you.
- Live speed, ETA and a "tracks left" counter.
- Recent Downloads list with open, show in folder and remove.
- Sound and a Windows notification when a long download finishes while you're in another window.

### Tag Editor
- Browse a folder, pick a song, edit title, artist, album, album artist, track number, year and genre.
- Saves MP3, FLAC and OGG tags directly (needs `mutagen`).

### Converter
- Batch-convert audio to **mp3, flac, wav, m4a, ogg, opus** with your bitrate.
- Batch-convert video to **mp4, mkv, webm, mov, avi** with resolution and quality (CRF).

</td>
<td width="50%" valign="top">

### Image Extractor
- Pulls the **embedded cover art** (and any other pictures) out of audio files.
- Live preview, steps through every image in a file, saves next to the song or to one folder.

### Details
- Reads everything it can from an audio file: format, bitrate, sample rate, tags and more.
- Copy one value, copy everything, or export it as a text file.

### Duplicate Finder
- Scans a folder for duplicate songs and groups them.
- One click deletes the extra copies and keeps the first in each group.

### Deleted Finder
- Paste an artist's SoundCloud page and a list of your songs (titles, file names, links, a folder or a `.txt`).
- Shows which ones are **Missing** from their page, **Close matches** to check by hand, and **Found**.
- Copy the missing ones or save a full report.

### Tool Launcher
- Shows where your external music tools are and launches them, with a "Get It" link for each.

</td>
</tr>
</table>

### Also in the box

| | |
|---|---|
| **Themes** | A whole list of dark and light themes to pick from in Settings (candy-sticker cards, a halftone dot background, glossy buttons, a magenta-to-lime progress bar). Text colors are adjusted to stay readable on any theme. |
| **Look & performance** | Animation level (Full, Reduced, Off) that starts out matching Windows' own *Animation effects* setting, animation speed, switches for each effect, dot strength, corner roundness and text size, plus one-click *Best look*, *Balanced* and *Best performance* presets. Changes preview live; Cancel puts everything back. |
| **Ten languages** | English, Español, Français, Deutsch, Português, Italiano, Русский, 日本語, 中文 (简体), 한국어. |
| **Cookies** | Use the cookies from your browser (pick it from a searchable list, optional profile) or a `cookies.txt` file, for sites that need you to be logged in. |
| **Updates** | The app automatically grabs the newest version of the downloader from the GitHub repo, and also keeps yt-dlp and gallery-dl up to date. The Settings > Update tab shows every tool's status with its own Install / Update button, and you can turn the startup checks off there. |
| **Keyboard friendly** | Enter in the link box starts the download, Tab moves through everything with a visible magenta focus glow, Delete removes items from the Recent list, Esc closes Settings without saving. |

<br>

## Themes

<table>
<tr>
<th width="50%">Dark</th>
<th width="50%">Light</th>
</tr>
<tr>
<td><img src="docs/screenshots/dark_downloader.png" alt="Downloader, dark theme"></td>
<td><img src="docs/screenshots/light_downloader.png" alt="Downloader, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_recent.png" alt="Recent Downloads, dark theme"></td>
<td><img src="docs/screenshots/light_recent.png" alt="Recent Downloads, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_tag_editor.png" alt="Tag Editor, dark theme"></td>
<td><img src="docs/screenshots/light_tag_editor.png" alt="Tag Editor, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_converter.png" alt="Converter, dark theme"></td>
<td><img src="docs/screenshots/light_converter.png" alt="Converter, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_image_extractor.png" alt="Image Extractor, dark theme"></td>
<td><img src="docs/screenshots/light_image_extractor.png" alt="Image Extractor, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_details.png" alt="Details, dark theme"></td>
<td><img src="docs/screenshots/light_details.png" alt="Details, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_duplicate_finder.png" alt="Duplicate Finder, dark theme"></td>
<td><img src="docs/screenshots/light_duplicate_finder.png" alt="Duplicate Finder, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_deleted_finder.png" alt="Deleted Finder, dark theme"></td>
<td><img src="docs/screenshots/light_deleted_finder.png" alt="Deleted Finder, light theme"></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark_tool_launcher.png" alt="Tool Launcher, dark theme"></td>
<td><img src="docs/screenshots/light_tool_launcher.png" alt="Tool Launcher, light theme"></td>
</tr>
</table>

<details>
<summary><b>Settings window (all six tabs)</b></summary>
<br>

<table>
<tr>
<td><img src="docs/screenshots/dark_settings_general.png" alt="Settings, General"></td>
<td><img src="docs/screenshots/light_settings_downloads.png" alt="Settings, Downloads"></td>
<td><img src="docs/screenshots/dark_settings_cookies.png" alt="Settings, Cookies"></td>
</tr>
<tr>
<td align="center"><sub>General</sub></td>
<td align="center"><sub>Downloads</sub></td>
<td align="center"><sub>Cookies</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/light_settings_update.png" alt="Settings, Update"></td>
<td><img src="docs/screenshots/dark_settings_notes.png" alt="Settings, Notes"></td>
<td><img src="docs/screenshots/dark_settings_look.png" alt="Settings, Look and performance"></td>
</tr>
<tr>
<td align="center"><sub>Update</sub></td>
<td align="center"><sub>Notes</sub></td>
<td align="center"><sub>Look & performance</sub></td>
</tr>
</table>

</details>

<br>

## Where things are kept

| What | Where |
|---|---|
| Settings | `ytdlp_gui_settings.json` next to the app, or `%APPDATA%\mr mans downloader\` if that folder is read-only |
| Recent Downloads list | `ytdlp_gui_recent.json`, in the same folder as the settings |
| Helper tools (yt-dlp, ffmpeg, gallery-dl) | the `tools` folder next to the app |
| Your downloads | `<Save to folder>\MrManDownloads\<Site>\<Artist>` |

<br>

## FAQ

<details>
<summary><b>Instagram stories or posts won't download</b></summary>
<br>
Instagram downloads go through gallery-dl. When they break, it's because gallery-dl hasn't been updated for
Instagram's latest changes, not because of this app. Check Settings > Update to make sure you have the newest
gallery-dl, and if it still fails, please wait for the gallery-dl devs to fix it.
</details>

<details>
<summary><b>Why did an Instagram story, post or highlight fail to download?</b></summary>
<br>
Most of the time the content belongs to a <b>private account</b>, or Instagram wants you logged in to see it
(stories and highlights almost always do). To download it you need to be <b>following that account and logged
in to Instagram in your browser</b>. Then open <b>Settings &gt; Cookies</b> and pick that browser (and its
profile if you use more than one), so the app can use your login. After that, stories and highlights from
accounts you follow can be downloaded. If it still fails with a public account, see the gallery-dl note at
the top of this page.
</details>

<details>
<summary><b>Why can't it download DRM-protected music?</b></summary>
<br>
Some services (for example Spotify, Apple Music, Amazon Music and Tidal, and some protected or paid-only
tracks on other sites) stream their music encrypted with DRM. The app only saves files the site hands over
as normal, unencrypted streams. DRM-protected audio can't be saved this way, and the app doesn't try to
break that protection. If a track fails or comes down empty, it's most likely protected. Buy it or use the
service's own offline download instead.
</details>

<details>
<summary><b>A download says HTTP 403 or 429, or it stopped on its own</b></summary>
<br>
The site is rate-limiting or blocking you. After three blocks in a row the app stops the run instead of
hammering the site. Wait a while, make sure yt-dlp is up to date (Settings > Update), and for YouTube,
Instagram, TikTok or SoundCloud try giving it your browser's cookies in Settings > Cookies.
</details>

<details>
<summary><b>Installing the tools fails with a certificate error</b></summary>
<br>
Something on the PC or network is intercepting HTTPS: antivirus "HTTPS scanning" or "web shield", a work or
school proxy, or a wrong system date and time. Fix the clock or pause HTTPS scanning, then restart the app.
You can also download yt-dlp, ffmpeg and gallery-dl yourself and drop them in the <code>tools</code> folder.
</details>

<details>
<summary><b>The app feels slow over Remote Desktop or on an older PC</b></summary>
<br>
Open Settings > Look & performance and click <b>Best performance</b>. That turns off animations, the dot
background, shadows, gloss and glows. Nothing animates while the window is minimized either way.
</details>

<details>
<summary><b>Where did my download go?</b></summary>
<br>
Into <code>MrManDownloads</code> inside the "Save to" folder, sorted by site and artist. The Recent Downloads
tab under the log has a <b>Show in Folder</b> button for every file.
</details>

<br>

## Credits

Huge shoutout to **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**, the only reason this downloader works.

Also built on the shoulders of [gallery-dl](https://github.com/mikf/gallery-dl), [FFmpeg](https://ffmpeg.org),
[mutagen](https://github.com/quodlibet/mutagen), [Qt for Python](https://doc.qt.io/qtforpython-6/) and
[PyInstaller](https://pyinstaller.org). The app downloads those tools from their official sources; each
keeps its own license.

<br>

## Disclaimer

This software is provided "as is", without warranty of any kind. I am not responsible for how anyone uses this downloader.

You are solely responsible for what you download and what you do with it. Make sure you have the right to download and keep any content, and follow the copyright laws where you live and the terms of service of each site you use. This tool is meant for personal use with content you own, content in the public domain, or content you have permission to download.

This project is not affiliated with, endorsed by, or sponsored by YouTube, Google, SoundCloud, TikTok, Instagram, Meta, or any other service it can work with. All trademarks belong to their owners.

By using this software, you accept that the author is not liable for any damages, losses, account actions, or legal issues that come from using it.

<br>

<div align="center">
<sub>Only download what you have the right to download, and respect each site's terms.</sub>
</div>
