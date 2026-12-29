# Changelog

Every version of Toxic XD Studio, newest first. The app shows these notes in its **What's new** window after an update.

## [0.11.1] - 2026-12-29

### Fixed
- **A missing VOD is downloaded again.** If the VOD the app downloaded for an edit is no longer on your PC, starting the edit again from its link now downloads it once more and carries on. Before, the edit stopped with a long ffmpeg error. If the VOD is gone from the site too, the app says so plainly.
- **Playthroughs of VODs without chat.** A playthrough of a video without a chat replay always stopped with an error. It now works.

## [0.11.0] - 2026-12-28

### Added
- **Feedback inside the app.** Press Feedback at the bottom of the left panel to write what went wrong or what should be better, with a screenshot (Ctrl+V). Without a reporting code, save it as a file and send it yourself.
- **Automatic problem reports, only if you turn them on.** Got a reporting code from the developer? Enter it in Feedback. When an edit stops, an upload or setup fails or the app has an error, the error, its logs and your PC's parts are sent on their own. Keys, sign-ins, account names and your Windows user name are taken out first. Turn it off at any time.
- **Answers from the developer.** With reports turned on, answers to your feedback show in the same window, with the version that fixes the problem.

### Fixed
- **Setup keeps its messages.** What the setup window shows is now also saved in work\logs, so the reason of a problem is still there after the window closes. A Python step that fails is tried a second time.
- **Errors are no longer silent.** Some unexpected errors in the Studio showed nothing at all. They now show a message.

## [0.10.0] - 2026-12-27

The first version of Toxic XD Studio.

- **Edits from a stream.** Paste a Twitch, Kick or YouTube link, or choose a video. You get a YouTube video, vertical clips, thumbnails and the text to post.
- **Seven kinds of video.** Highlights, Playthrough, Full playthrough, Tournament, How-to, Topic video and Montage.
- **The Editor.** Change any cut, caption, zoom or colour, and add memes.
- **Toxic XD's intro and outro.** Set from the start; change or remove them under **Intro, outro & style**.
- **Accounts and Analytics.** Send to your own YouTube, TikTok, Instagram and Facebook accounts, and see how the posts do.
- **Updates.** The app offers each new version and installs it for you.

[0.11.1]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.11.1
[0.11.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.11.0
[0.10.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.10.0
