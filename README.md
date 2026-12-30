# GameCentral for Windows 11

Record a game, find the moment you want, and cut a clip without leaving the app. Recordings and editing drafts stay on your PC. Sharing is optional.

**[Download GameCentral for Windows x64](https://github.com/nsakowski89/GameCentral/releases/latest)** · [Release history](https://github.com/nsakowski89/GameCentral/releases)

**Already installed?** Open **Settings → Check for updates → Update and restart**. GameCentral verifies the download against GitHub’s release digest. Versions through 2.7.1 may require you to finish gaming for this upgrade. Starting with 3.1.1, choose to update while the game stays open or wait until after play. Updating immediately finishes your current recording and restarts GameCentral. Save any replay you want to keep first. Windows Installer can take focus. Resume recording with the shortcut after restart.

## New in 3.3.0

The 3.2 and 3.3 changes arrive together. Watch, edit and share in a single workspace with a mini player, rounded panels and tooltips. Windows file choosers, installer, your browser and optional game notifications still open separately.

- **Edit clip → Find highlights** suggests up to five cuts using visual changes and peaks in recorded game audio. Turn on **Use mic peaks** to include microphone volume for one scan. No audio is sent to a server for analysis. The scanner samples up to four minutes of video across longer selections, using available audio to locate the action. It can miss moments. Review and rearrange cuts before **Save montage**.
- **Compact HD** is an optional 1080p60 AV1 recording preset. Compare it with Balanced and Sharp on your own footage. **Fast** and **Compact** in the editor trade encoding effort or detail for speed or smaller files.
- **Games & alerts → Excluded games** shows games removed from discovery. Add a game again to set its own capture rule. Automatic retries are limited to the same instance of the game.
- **Update now** and **After game** make timing explicit for future updates. Close open panels before a queued restart.

## While playing

- **Ctrl+Alt+R** starts or stops recording. **Alt+Shift+F8** saves a highlight by default. Finished sessions and saved clips appear in Library while you play. Open a clip and press Play to watch it. During gaming the player opens paused and muted.
- **Recorder → Games & alerts** lets you choose a shortcut, overlay notifications and optional game discovery. Exclusive fullscreen can hide notifications. Automatic capture of newly detected games is a separate choice. Only strong matches can start automatically. Mic, Discord and computer mix stay off for these games. Game audio can include voice chat.
- For a missed game, choose **Add game**. Listed games use your recording rules and audio choices. A manual stop pauses automatic capture until that game exits.
- **Recorder → Replay & more** lets you keep full sessions or a rolling replay of 30, 60 or 120 seconds. Save highlights before stopping replay. Clips can start at a nearby keyframe. Temporary replay files use disk space. Use **Recover** to try to save a playable copy of an interrupted recording or failed replay. Empty files have no frames to recover.

## From a session to a clip

| In GameCentral | What you can do |
| --- | --- |
| **Recorder** | Record a game window, save a highlight with a shortcut, and capture game, microphone and Discord audio on separate tracks. Check the selected inputs before playing. |
| **Library → Play** | Watch in the app, jump five seconds, switch listening sources, loop a moment or go full screen. |
| **Studio → Montage** | Cut out sections, join up to 24 parts, choose sound, add captions and fades or make a vertical video. Added clips start muted. The player monitors source trims. Review effects in the saved montage. |
| **Edit clip** | Drag the gold handles to trim. Right-drag or Shift-drag the filmstrip to slide the video beneath the handles. Choose **M** to leave a track out or drag across a waveform to silence only that section. Save a draft and come back later. |
| **Save clip** | Make a separate MP4 under **Library → Exports**. Included tracks are mixed together. The original keeps all its tracks. |
| **Share** | Choose **Prepare & open YouTube** to use your browser account. Direct uploads require an optional desktop client. Unlisted links can be reshared. Check visibility in Studio before sending a link. |

Record voices separately if you want to remove them later. A single computer mix already combines everything it captured.

## Game Booster and performance

Choose a game and run **Smart scan**. Review measured CPU and memory use. Balanced prioritizes recurring load. Performance includes lighter loads under pressure. Custom lets you select your own rules. Use **Preview and save** to approve your own plan. Enable automatic detection for future launches or choose **Boost now** for an open game. Protected apps stay view-only. GameCentral can minimize supported windows or request a graceful close and reopen eligible apps after play. Save work first. Reopening an app cannot restore every document or session. CPU and RAM figures describe current use. Actual performance depends on your PC, game and settings.

Use **Performance → Sessions** to review optional local reports. Enable reports in **Recorder → Replay & more**. Game FPS needs supported frame timing data. For a more controlled recording comparison use **Recorder → Benchmark**.

## First installation

1. Open the [latest release](https://github.com/nsakowski89/GameCentral/releases/latest). Under **Assets**, choose the **-x64.msi** installer and compare its SHA-256 with **SHA256SUMS.txt**. The installer is unsigned and Windows may display **Unknown publisher**.
2. For a manual upgrade, finish recording or exporting and select **Exit and restore** in the tray first. Run the installer, then open **GameCentral** from Start.
3. Under **Settings → Media tools**, install or reuse the verified FFmpeg tools. Recording requires an NVIDIA GPU with AV1 hardware encoding. Run **Test encoder** before your first session. Get permission before recording other people.

## Share with your own YouTube account

1. Select a finished clip and choose **Share**. Check audio before you proceed. Game only uses a labeled game track. Mix all can include private conversations.
2. Choose **Prepare & open YouTube**. GameCentral saves a copy in **Videos → GameCentral Shares**. Sign in to YouTube in your browser. Drag the **Drag MP4** button onto the upload page, or paste the copied file path into its file picker.
3. Set the audience and visibility in Studio. For link sharing, choose **Unlisted** there. Finish the upload, check visibility and paste your watch link into GameCentral to remember it. Anyone with the link can reshare it.
4. To use your own Google desktop client for direct uploads instead, see **Library → Shared links → YouTube setup**.

Remove GameCentral under **Windows Settings → Apps → Installed apps**. This repository hosts installers and documentation. The automatic source archives contain only the public documentation.

