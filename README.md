# Downloader
![downloader preview](downloader.jpg)

<p align="center">
  <strong>Cinema Edition – Advanced Multi-Platform Downloader Framework</strong><br>
  <em>"Every byte delivered. Every track tagged. Every moment captured." – Mr.X</em>
</p>

## Introduction
Downloader is an all-in-one multi-platform downloader framework built for downloading **video, audio, and direct files** with a sleek neon cyberpunk interface. Powered by **yt-dlp**, **ffmpeg**, and **mutagen**, it supports YouTube, SoundCloud, and hundreds of other sites, plus a built-in **media converter** (video/audio/image). Includes smart neon progress rendering, ID3 auto-tagging with cover art, a parallel download queue, and a full settings manager. Runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ termux-setup-storage
$ git clone https://github.com/Whomrx666/Downloader.git
$ cd Downloader
$ python3 install.py
```

> **Note:** On first run, press `y` to accept the legal disclaimer. Dependencies (yt-dlp, requests, mutagen) are auto-installed if missing.

## Run manually
```bash
$ python3 downloader.py
```

> **Note:** The Music Mode feature requires **ffmpeg** for audio extraction and ID3 tagging.

## Features
- **Video Downloader** – Best quality or choose resolution (4K/1440p/1080p/720p/480p/360p).
- **Audio Extractor** – MP3, M4A, FLAC, WAV, OPUS with customizable bitrate.
- **Direct File Downloader** – Multi-threaded parallel chunk download for img/pdf/apk/zip.
- **Music Mode** – YouTube to MP3 with automatic ID3 tags (artist/album/genre/year) + embedded cover art.
- **Playlist / Channel Support** – Batch download entire playlists into local albums.
- **Media Converter** – Convert video/audio/image via ffmpeg (mp4, mkv, webm, gif, mp3, wav, etc).
- **Quick Image Convert** – JPG/PNG/WEBP/ICO/BMP/TIFF via Pillow with ffmpeg fallback.
- **Quick Video to GIF** – Palette-based high-quality GIF generation.
- **YouTube Search** – Search and download directly from inside the tool.
- **Parallel Queue Manager** – Multi-URL download queue with configurable workers.
- **Neon Progress Renderer** – Gradient bar, braille spinner, live speed / ETA / size.
- **Themed Finishing Animation** – MERGING / ENCODING / TAGGING / PACKAGING / FINALIZING.
- **Termux Optimized** – Full `/sdcard` folder picker and termux-notification support.
- **Download History** – Persistent JSON history of the last 1000 downloads.
- **Fully Configurable** – Folders, workers, threads, format, bitrate, proxy, cookies, and more.

## Modules Overview
| #  | Module | Description |
|----|--------|-------------|
| 01 | Video – Best Quality | Download video in best available quality |
| 02 | Video – Choose Resolution | Pick resolution (2160/1440/1080/720/480/360) |
| 03 | Audio Only | Extract audio (MP3/M4A/FLAC/WAV/OPUS) |
| 04 | Direct File | Multi-threaded download for img/pdf/apk/zip |
| 05 | Auto-Detect | Auto-detect URL type (video/audio/file) |
| 06 | Playlist / Channel | Download entire playlist or channel |
| 07 | Batch from File | Batch download from URL list file |
| 08 | Search YouTube | Search YouTube directly from the tool |
| 09 | Extract Info Only | View media metadata without downloading |
| 10 | Queue Manager | Parallel multi-URL download queue |
| 11 | History | View last 25 downloads with status |
| 12 | Settings | Folders, workers, threads, format, proxy |
| 13 | Open Download Folder | List content of download folders |
| 14 | Clear Cache | Remove yt-dlp cache directory |
| 15 | Music Mode | YouTube to MP3 with ID3 tag + cover art |
| 16 | Music Batch | Playlist to album (auto-tagged) |
| 17 | Media Converter | Video/Audio/Image conversion menu |
| 18 | Quick Image Convert | JPG/PNG/WEBP/ICO/BMP conversion |
| 19 | Quick Video to GIF | Create animated GIF from video |
| 20 | About | About Downloader Ultra |
| 00 | Exit | Exit the application safely |

## Instructions
1. **Install** dependencies using the commands above.
2. **Run** `python3 downloader.py` and press `y` on the disclaimer.
3. **Pick a module** – type a menu number (1–20) and press ENTER.
4. **Enter the URL** – mandatory fields cannot be empty; pressing ENTER on empty returns to main menu.
5. **Choose a folder** – the folder picker panel appears; press ENTER for default, `1-5` for preset, or type a full path.
6. **Watch the live progress** – neon gradient bar with speed, ETA, and size.
7. **View results** – check History (menu 11) or browse the folder with menu 13.

## Shortcuts
- `help` — show module descriptions.
- `guide` — show the full usage guide.
- `Ctrl+C` — safe interrupt with farewell screen.
- `0` — clean exit.

## Settings Menu
| #  | Setting | Description |
|----|---------|-------------|
| 1  | Video Folder | Default folder for video downloads |
| 2  | Music Folder | Default folder for music downloads |
| 3  | Max Workers | Parallel jobs in queue (1-16) |
| 4  | Threads/DL | Threads per direct download (1-32) |
| 5  | Video Quality | Default best / 2160 / 1440 / 1080 ... |
| 6  | Audio Format | mp3 / m4a / flac / wav / opus / aac |
| 7  | Bitrate | 128 / 192 / 256 / 320 kbps |
| 8  | Thumbnail | Embed thumbnail (toggle) |
| 9  | Metadata | Write metadata (toggle) |
| 10 | Subtitle | Auto download subtitle (toggle) |
| 11 | Cookie File | Path to cookies.txt for age-restricted videos |
| 12 | Proxy | HTTP/SOCKS proxy URL |
| 13 | Notification | Termux notification (toggle) |

## Observation
This tool is intended for **personal and authorized use only**. Downloading copyrighted material without permission may violate the Terms of Service of the source platform and local laws. The author assumes no responsibility for misuse or damage caused by this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Downloader-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>