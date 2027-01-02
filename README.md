<div align="center">

![Toxic XD Studio: turns a stream into a YouTube video, Shorts, TikToks and Reels with local AI](images/banner.png)

# Toxic XD Studio

**A free Windows app that turns a long Twitch, Kick or YouTube stream into a YouTube video, vertical clips for Shorts, TikTok and Reels, thumbnails, and the text to post. The AI runs on your own PC.**

[![Download the latest version](images/badge-download.svg)](../../releases/latest)
![Windows 10 and 11](images/badge-windows.svg)
![Free](images/badge-free.svg)
![100% local AI](images/badge-local.svg)

[**Download**](../../releases/latest) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Getting started](docs/getting-started.md) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

## Why Toxic XD Studio

Editing a long stream by hand takes a whole evening. Toxic XD Studio does the first pass:

- it watches the VOD and reads the chat;
- it picks the moments a stranger would enjoy;
- it cuts them into a YouTube video and vertical clips;
- it writes titles and descriptions that people search for.

You check the result, change what you want, and press **Send**, or post the files yourself.

- **Free and private.** No subscription, no watermark, no cloud editing. Speech-to-text, the language model and the image models all run on your own PC.
- **Checked against the stream.** Titles, headlines and descriptions are checked against what was said and shown in the video.
- **You stay in control.** Every pick, cut, title, caption and thumbnail can be changed, by hand or by asking the local AI.

![How it works: your VOD, local AI finds the moments, ready to post](images/how-it-works.png)

## Features

### Two kinds of video

| Kind | What you get |
|---|---|
| **Highlights** | The best moments, cut tight, about 10 minutes, plus clips |
| **Montage** | Your music and your videos, cut to the beat |

### Vertical clips
- **9:16 clips** for YouTube Shorts, TikTok, Instagram Reels and Facebook Reels, about 20-60 seconds each.
- **An opening hook:** the peak moment first, then the build-up.
- **Captions** that stay clear of the like, comment and share buttons.
- **Sound effects** made on your PC, or your own effects and music.

### Tell the AI what to change

Type what you want in your own words, such as "cut the first 5 seconds and zoom in on the knockout". The AI on your PC suggests the changes, you tick what you like.

### The Editor
- A timeline over your VOD: trim to the frame, split, reorder, or add any part.
- Zoom in on something, change the colours, fix captions, and add memes: pictures, GIFs, videos, sounds or big words.
- Only what you changed is rendered again.

### Thumbnails and text
- **Three YouTube thumbnails** to compare, and a cover for every clip, made from the real game frames.
- **Re-make any of them with a prompt**, such as "darker, lightning behind". **Back to previous** undoes it. Or use your own picture.
- **Titles, descriptions, chapters, tags and hashtags**, and a caption per platform.

### Toxic XD's look
- Toxic XD's **intro and outro** are on the edits from the start. Change or remove them any time.
- **Editing style:** Off, Subtle or Punchy, from a light colour grade to punch-ins, whip pans and slow-motion replays.

### Posting and Analytics
- **Send** to YouTube, TikTok (drafts), Instagram Reels and Facebook Reels (drafts). A step-by-step guide connects each account.
- **Check your clips one by one** *(new in 0.13.0)*: each clip plays large, and you press Keep or Skip.
- **Posting plan** *(new in 0.13.0)*: a day and time for every video and clip on every platform. Nothing goes out before you confirm the list.
- **Comments** *(new in 0.13.0)* from YouTube, Instagram and Facebook in one list, with reply ideas from the local AI. You press Send.
- **Manage your edits** *(new in 0.13.0)*: search, rename, delete and restore.
- **Analytics** for all four side by side: views per day, top posts, a posting calendar, your best posting times, and how far you are from each platform's monetization.
- **Free up footage** removes the files an edit no longer needs after you post it.
- **Updates itself:** the app tells you when a new version is out and installs it when you say so.

## Screenshots

The edit was made with this app from 20 minutes of a Tekken 8 stream; the players' names are blurred. The accounts, comments and numbers are made-up samples.

**Clip covers from a stream**

![Clip covers made from the real game frames](screenshots/covers.jpg)

| | |
|---|---|
| **Home: what is waiting for you** | **Check your clips one by one** |
| ![Home with the newest edit and what to do next](screenshots/home.png) | ![A clip playing large between Skip and Keep](screenshots/check-clips.png) |
| **A finished edit with its clips** | **The YouTube video and its text** |
| ![A finished edit with its five vertical clips](screenshots/clips.png) | ![The YouTube edit with its thumbnail and tools](screenshots/youtube-edit.png) |
| **The Editor** | **The posting plan** |
| ![The Editor: preview, timeline and tools](screenshots/editor.png) | ![The posting plan with a day and time for every video and clip](screenshots/posting-plan.png) |
| **Comments from every platform** | **Manage your edits** |
| ![Sample comments with reply ideas](screenshots/comments.png) | ![The Edits page with rename, open folder, free up and delete](screenshots/edits.png) |
| **Analytics: all platforms side by side** | **How far from getting paid** |
| ![The Analytics overview with sample numbers](screenshots/analytics.png) | ![The Monetization tab with sample numbers](screenshots/monetization.png) |
| **The posting calendar** | **Connect your accounts** |
| ![The posting calendar with sample posts](screenshots/calendar.png) | ![The Accounts page with sample accounts](screenshots/accounts.png) |
| **Start an edit** |  |
| ![The New edit page with the kinds of video](screenshots/new-edit.png) |  |

**Toxic XD's intro and outro, and the editing style**

<img src="screenshots/intro-outro-style.png" alt="The Intro and style page with Toxic XD's intro and outro set" width="640">

## Install

1. Download **`Toxic-XD-Studio-Setup-<version>.exe`** from [Releases](../../releases/latest).
2. Double-click it. The app itself needs no administrator rights.

   Windows may say "unknown publisher", because the installer is not code-signed. Choose **More info**, then **Run anyway**.
3. A window shows the setup. It detects your graphics card, downloads the tools and AI models from their official sources, checks them, and then tests itself.

   This is a big download: keep about 30 GB free and leave the window open.
4. Open **Toxic XD Studio** from the desktop. Finished videos go to `Videos\Toxic XD Studio`.

Then follow [Getting started](docs/getting-started.md) for your first edit.

### What the PC needs

| | Minimum | Recommended |
|---|---|---|
| Windows | 10, 64-bit | 11, 64-bit |
| Graphics card | Any. Without a suitable one the app uses the processor and smaller models, and is much slower | NVIDIA with 8 GB of memory or more; 16 GB runs the larger models |
| Disk | 30 GB free for the app and models | Plus room for your VODs and edits |
| Internet | For the setup, VOD downloads and updates | |

Keep your graphics drivers up to date. AMD and Intel cards work too, with speech-to-text on the processor. The setup tells you if the Microsoft Visual C++ Redistributable is missing; almost every PC already has it.

### Updates

The app checks this page once a day. When a new version is out, a button appears in the left panel. It keeps your settings, accounts, models and videos.

## FAQ

**Is it really free?**<br>
Yes. There is no subscription, no paid service behind it and no watermark.

**Does it upload my videos anywhere?**<br>
Only when you press **Send**, and only to an account you connected yourself. See [PRIVACY.md](PRIVACY.md).

**How long does an edit take?**<br>
It depends on the stream and the graphics card. Expect about an hour for a 4-hour stream on a 16 GB NVIDIA card, and longer on smaller ones.

**Which games does it work with?**<br>
Any game. It is tuned most for fighting games such as Tekken 8.

**Does it change my original video?**<br>
No. Your VOD is only read.

**Something went wrong. Where do I report it?**<br>
[Open an issue](../../issues/new/choose) with the text of the **Log** tab, or a screenshot of the setup window. Never include account keys.

## Components and licences

The setup downloads these from their official sources, each at a pinned version:

| Component | Used for | Licence |
|---|---|---|
| FFmpeg | Video and audio | GPL-3.0 |
| llama.cpp | Running the language and vision models | MIT |
| Qwen3 and Qwen3-VL | Choosing moments, writing text, reading the picture | Apache-2.0 |
| faster-whisper and Whisper | Speech-to-text | MIT |
| Kokoro-82M and kokoro-onnx | The AI voice | Apache-2.0 and MIT |
| eSpeak NG data | Pronunciation for the voice | GPL-3.0 |
| stable-diffusion.cpp and SDXL-Lightning | AI details in covers | MIT and CreativeML Open RAIL++-M |
| BiRefNet | Finding the players in a frame | MIT |
| TwitchDownloader and yt-dlp | VOD and chat downloads | MIT and Unlicense |
| Anton font | Headlines | SIL Open Font License 1.1 |

The README installed with the app has the full list.

## Licence

Toxic XD Studio is free to download and use. Its code is not open source: see [LICENSE](LICENSE). Each component above keeps its own licence.
