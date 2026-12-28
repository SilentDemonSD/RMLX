<div align="center">

<img src="assets/rmlx.png" alt="RMLX: Mirror. Leech. Anywhere.">

### The WZML-X you know, rebuilt from zero in Rust

[![Status](https://img.shields.io/badge/Status-Coming_Soon-F4511E?style=for-the-badge&labelColor=140A06)](#status) [![Rust](https://img.shields.io/badge/Built_with-Rust-F4511E?style=for-the-badge&logo=rust&logoColor=white&labelColor=140A06)](https://www.rust-lang.org) [![Telegram](https://img.shields.io/badge/Telegram-Community-F4511E?style=for-the-badge&logo=telegram&logoColor=white&labelColor=140A06)](https://t.me/WZML_X)

</div>

RMLX is a Telegram bot that downloads from almost anywhere, processes your files, and sends them to Telegram or your cloud. It's the next step for [WZML-X](https://github.com/SilentDemonSD/WZML-X): lighter, quicker to start, and a single program to run.

## Performance

<img src="assets/rmlx-vs-wzmlx.png" alt="RMLX against WZML-X. Idle memory: 28 MB against 134 MB. Start time: 0.13 s against 1.1 s. Size on disk: 96 MB against 460 MB.">

<details>
<summary>How this was measured</summary>
<br>

Both ran on the same Linux server in December 2026, with no bot token set.

- **RMLX:** the whole pre-release bot, idle, with web, plugins and MEGA built in.
- **WZML-X:** only Python and the libraries it uses, before any of the bot's own code.

External tools such as FFmpeg aren't counted for either. Download and upload speeds haven't been compared yet.

</details>

## How it's different

| | WZML-X | RMLX |
|:--|:--|:--|
| **Runs as** | Python with its libraries | One program |
| **Setup** | Docker | Docker, or just unzip and run |
| **Windows** | Through Docker | Runs directly |
| **Web** | File selection and streaming | A full control panel, plus file selection and streaming |
| **Torrents** | aria2 or qBittorrent | Built in, both still supported |
| **Plugins** | Full access to the bot | Sandboxed, only the access you approve |
| **Updates** | Straight from Git | Signed releases, with one-step rollback |

## Features

### New in RMLX

- **Run it from your browser:** start and cancel tasks, watch live progress, and manage settings, users, RSS feeds and plugins.
- **Built-in torrent engine:** magnets and `.torrent` files work with nothing else installed.
- **Safer plugins:** each one runs in a sandbox and shows what it wants to access before you approve it.
- **API for your own tools:** create a token with only the permissions you choose.
- **Encrypted secrets:** lock the secret settings kept in MongoDB with your own key.
- **Easy Windows setup:** double-click, answer four questions, and start the bot.

### What you already know

| | Included |
|:--|:--|
| **Download** | Direct links, torrents, yt-dlp sites, Google Drive, MEGA (on Linux), rclone, Telegram, JDownloader, SABnzbd, Seedr |
| **Process** | Zip, extract, split, rename, thumbnails, screenshots, metadata, FFmpeg |
| **Upload** | Telegram, Google Drive, rclone clouds, YouTube |
| **Control** | Queues, limits, per-user settings, RSS, search, familiar commands |

### Planned after launch

- **AI assistant:** ask in plain words. It asks you before changing anything.
- **More platforms:** ready-made builds for macOS and ARM servers.

## Status

> [!IMPORTANT]
> RMLX isn't released yet. **Star** ⭐ this repo to follow along, or choose **Watch → Custom → Releases** to hear the moment it's out.
