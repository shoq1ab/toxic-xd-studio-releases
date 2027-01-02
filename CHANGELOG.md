# Changelog

Every version of Toxic XD Studio, newest first. The app shows these notes in its **What's new** window after an update.

## [0.14.0] - 2027-01-01

### Added
- **Tell the AI what to change.** Type what you want in your own words, such as "cut the first 5 seconds and zoom in on the knockout". The box is above your clips, above the long video and in the Editor, for one clip, every clip or the long video.
- **You decide what is used.** The AI on your PC answers with a list of changes in plain words, with their times. Untick what you don't want. Nothing changes before you press Make these changes, and one Undo in the Editor takes back the timeline changes.
- **It tells you what it can't do.** Music, speed, and things that are only seen and not said are not possible. The box says so instead of guessing.

## [0.13.2] - 2027-01-01

### Added
- **Edit a clip with one click.** Every clip card has an Edit button that opens that clip in the Editor. Done brings you back to your clips.

## [0.13.1] - 2027-01-01

### Fixed
- **Free up footage really deletes your videos.** Videos you uploaded yourself, instead of sending them from the app, can now be deleted too: tick Other finished videos. Videos waiting in the posting plan stay.
- **An open video no longer stops Free up footage.** A video loaded in the app's own player could keep everything from being deleted. If another program still has a file open, the app now names it and deletes the rest.
- **See what is still on your PC.** After freeing up, the app says what is left and how big it is. The downloaded VOD is usually the largest part and is only deleted when you tick it.
- **No Send button without a video.** A clip whose file was freed no longer offers Send.

## [0.13.0] - 2027-01-01

### Added
- **A new window.** Everything is now a page in the menu on the left: Home, Edits, Posting plan, Comments, Analytics, Intro and style, Accounts and Settings. Home shows your newest edit and what is waiting for you. "Intro, outro & style" is now called Intro and style. While the app starts you see its logo.
- **Check your clips one by one.** Each clip plays large and you press Keep or Skip (or the K and S keys). A skipped clip is not deleted: it only stays out of the posting plan, and you can change your mind.
- **Manage your edits.** Search, filter and sort your edits, and rename or delete them with the … button. Deleted edits wait in a list at the bottom of the Edits page, where you can restore them or delete them for good.
- **Posting plan (new, please try it).** Press Add to posting plan in an edit, and the app suggests a day and time for every video and clip. You change what you like and confirm the list; nothing goes out before that. YouTube and Facebook get the file at once and publish it at its time. For Instagram the app must be open at that time. TikTok gets a draft that you post in its app.
- **Comments (new, please try it).** The comments on your YouTube videos, Instagram Reels and Facebook Page in one list, with reply ideas written on your PC. Nothing is sent until you press Send. Turn it on for each platform under Accounts; it needs one more permission there.
- **Label videos as made or changed with AI.** A switch next to each video and clip sets the platform's AI label when you post. It is off unless you turn it on.

### Fixed
- **Why a video has no intro.** A video without your intro did not say why. Now it does, next to the video: no intro chosen, its file is gone, or switched off for this video. Add it now puts your intro in.
- **An error when opening the Editor again.** Leaving the Editor before it had loaded and coming back could show an error and an empty panel. That no longer happens.

The posting plan, comments and the AI label were tested with stand-ins, not yet with real accounts. Tell us with **Feedback** how they work for you.

## [0.12.0] - 2026-12-31

### Changed
- **Highlights and Montage only.** This app now makes two kinds of video: Highlights and Montage. Playthrough, Full playthrough, Tournament, How-to and Topic video are gone for new edits. Edits you already made with them still open, and can be rendered again and posted.

### Added
- **Connect Twitch (new, please try it).** Twitch shows VODs in more than 1080p, and subscriber-only VODs, only to viewers who are signed in. Under Accounts, press Connect Twitch and sign in on Twitch's own page; the app then downloads those VODs from their link. It is optional and not yet proven on a 1440p VOD, so tell us with Feedback if it works for you. Test shows whether the sign-in works, and Disconnect deletes it from your PC.
- **Every step to connect your accounts.** The guides for YouTube, TikTok, and Facebook & Instagram now go step by step from the very beginning. Names, addresses and permissions are there to copy, and the app makes the icon file that TikTok and Meta ask for.

### Fixed
- **Facebook and Instagram posts only you could see.** The old guide said to keep your Meta app in Development mode. Meta shows posts from such an app only to you. Connected already? Open the guide under Accounts and do its last step, Publish the app.

## [0.11.2] - 2026-12-31

### Added
- **VODs in their full quality.** The app now downloads a VOD at its own resolution, 1440p and 4K too, and makes the long video in it. YouTube links get their full quality instead of 360p or nothing. Bigger VODs need more disk space and take longer to edit.

### Fixed
- **VODs that came without a picture.** Twitch shows more than 1080p only to signed-in viewers, so for some VODs the app got just the sound and stopped with "has no video stream". It now says why, and how to use the file you download yourself. Trying again no longer reuses the sound-only file.
- **Long videos without a highlight.** A playthrough or tournament in which the app found no highlight stopped with an error after the video was made. It now gets its thumbnails, titles and description too.
- **The window could open empty.** Now and then the middle of the window stayed empty after the start. That no longer happens.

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

[0.14.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.14.0
[0.13.2]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.13.2
[0.13.1]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.13.1
[0.13.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.13.0
[0.12.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.12.0
[0.11.2]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.11.2
[0.11.1]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.11.1
[0.11.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.11.0
[0.10.0]: https://github.com/shoq1ab/toxic-xd-studio-releases/releases/tag/v0.10.0
