# GameCentral for Windows 11

Record a game, find the moment you want, and cut a clip without leaving the app. Recordings and editing drafts stay on your PC. Sharing is optional.

**[Download GameCentral for Windows x64](https://github.com/nsakowski89/GameCentral/releases/latest)** · [Release history](https://github.com/nsakowski89/GameCentral/releases)

**Already installed?** Open **Settings → Check for updates → Update and restart**. GameCentral verifies the download against GitHub’s release digest. Versions through 2.7.1 may require you to finish gaming for this upgrade. Starting with 3.1.1, choose to update while the game stays open or wait until after play. Updating immediately finishes your current recording and restarts GameCentral. Save any replay you want to keep first. Windows Installer can take focus. Resume recording with the shortcut after restart.

## While playing

- **Ctrl+Alt+R** starts or stops recording. **Alt+Shift+F8** saves a highlight by default. Finished sessions and saved clips appear in Library while you play. Open a clip and press Play to watch it. During gaming the player opens paused and muted.
- **Recorder → Games & alerts** lets you choose a shortcut, overlay notifications and optional game discovery. Exclusive fullscreen can hide notifications. Automatic capture of newly detected games is a separate choice. Only strong matches can start automatically. Mic, Discord and computer mix stay off for these games. Game audio can include voice chat.
- For a missed game, choose **Add game**. Listed games use your recording rules and audio choices. A manual stop pauses automatic capture until that game exits.
- **Recorder → Replay & more** lets you keep full sessions or a rolling replay of 30, 60 or 120 seconds. Save highlights before stopping replay. Clips can start at a nearby keyframe. Temporary replay files use disk space. Use **Recover MKV** to try to make a playable copy of an interrupted recording. Empty files have no frames to recover.

## From a session to a clip

| In GameCentral | What you can do |
| --- | --- |
| **Recorder** | Record a game window, save a highlight with a shortcut, and capture game, microphone and Discord audio on separate tracks. Check the selected inputs before playing. |
| **Library → Play** | Watch in the app, jump five seconds, switch listening sources, loop a moment or go full screen. |
| **Studio → Montage** | Cut out sections, join up to 24 parts, choose sound, add captions and fades or make a vertical video. Added clips start muted. The player monitors source trims. Review effects in the saved montage. |
| **Edit clip** | Drag the gold handles to trim. Choose **M** to leave a track out or drag across a waveform to silence only that section. Save a draft and come back later. |
| **Save clip** | Make a separate MP4 under **Library → Exports**. Included tracks are mixed together. The original keeps all its tracks. |
| **Share** | Prepare an MP4 for YouTube Studio, or connect your own Google desktop client to upload. Unlisted links can be reshared. Check visibility in Studio before sending a link. |

Record voices separately if you want to remove them later. A single computer mix already combines everything it captured.

## Game Booster and performance

Choose a game and run **Smart scan**. Review repeated CPU and memory use and add suggestions to a draft. Use **Preview and save** to approve your own plan. Enable automatic detection for future launches or choose **Boost now** for an open game. Protected apps stay view-only. GameCentral can minimize supported windows or request a graceful close and reopen eligible apps after play. Save work first. Reopening an app cannot restore every document or session. CPU and RAM figures describe current use. Actual performance depends on your PC, game and settings.

Use **Performance → Sessions** to review optional local reports. Enable reports in **Recorder → Replay & more**. Game FPS needs supported frame timing data. For a more controlled recording comparison use **Recorder → Benchmark**.

## First installation

1. Open the [latest release](https://github.com/nsakowski89/GameCentral/releases/latest). Under **Assets**, choose the **-x64.msi** installer and compare its SHA-256 with **SHA256SUMS.txt**. The installer is unsigned and Windows may display **Unknown publisher**.
2. For a manual upgrade, finish recording or exporting and select **Exit and restore** in the tray first. Run the installer, then open **GameCentral** from Start.
3. Under **Settings → Media tools**, install or reuse the verified FFmpeg tools. Recording requires an NVIDIA GPU with AV1 hardware encoding. Run **Test encoder** before your first session. Get permission before recording other people.

For direct YouTube uploads, see **Library → Shared links → YouTube setup**. YouTube may restrict direct uploads to Private. Export for Studio is available without connecting an account to GameCentral.

Remove GameCentral under **Windows Settings → Apps → Installed apps**. This repository hosts installers and documentation. The automatic source archives contain only the public documentation.

