# GameCentral for Windows 11

Record a game, find the moment you want, and cut a clip without leaving the app. Recordings and editing drafts stay on your PC. Sharing is optional.

**[Download GameCentral for Windows x64](https://github.com/nsakowski89/GameCentral/releases/latest)** · [Release history](https://github.com/nsakowski89/GameCentral/releases)

**Already installed?** Open **Settings → Check for updates → Update and restart**. GameCentral verifies the download against GitHub’s release digest. Versions through 2.7.1 may require you to finish gaming for this upgrade. Starting with 3.1.1, choose to update while the game stays open or wait until after play. Updating immediately finishes your current recording and restarts GameCentral. Save any replay you want to keep first. Windows Installer can take focus. Resume recording with the shortcut after restart.

## New in 3.4.0

### Turn a session into a highlight reel

1. Open a saved session in Watch or Editor and select **Find highlights**.
2. Choose **30 seconds**, **1 minute** or **3 minutes**. The session must be at least that long. GameCentral picks the moments from the full session, times cuts and fades to music and saves a separate 1080p60 MP4. Your original, trim and montage stay intact.
3. Play the finished reel under **Library → Exports**. It stays local unless you share it.

GameCentral chooses from six original instrumentals at three tempos. A 30-second reel uses one track, a minute uses two and three minutes uses all six. The local scan looks for visual changes and audio peaks. It samples up to four minutes of video across a long session and can miss moments. For more control, choose **Review suggestions** to pick and rearrange scenes from the current trim.

The export has one soundtrack with music and enabled, clearly labeled game audio when available. Separate microphone, Discord and computer mix tracks stay out. **Use recorded microphone peaks to time cuts** is optional and uses volume only. Game sound can include voice chat. Always check the result before sharing.

### Set recording audio once and make exceptions

- Open **Recorder → Audio rules**. Check your default tracks, turn on **Use my default audio for newly detected games** and choose **Save rules**. This applies to future shortcut and automatic recordings. It does not enable game detection or auto-recording.
- The switch starts off. With it off, unlisted games record just game audio, or silence when the default Game track is off.
- For a different mix, add or select a game in Recorder and open **Audio rules**. Check **Override defaults for this game**, pick its tracks and save. Leave all four tracks off for a silent recording. Uncheck the override to use defaults again.

## While playing

- **Ctrl+Alt+R** starts or stops recording. **Alt+Shift+F8** saves a highlight by default. Finished sessions and saved clips appear in Library while you play. Open a clip and press Play to watch it. During gaming the player opens paused and muted.
- **Recorder → Games & alerts** lets you choose a shortcut, overlay notifications and optional game discovery. Exclusive fullscreen can hide notifications. Automatic capture of newly detected games is a separate choice. Only strong matches can start automatically. Check **Audio rules** before enabling additional tracks. Game audio can include voice chat.
- For a missed game, choose **Add game**. Listed games use your recording rules and audio choices. A manual stop pauses automatic capture until that game exits.
- **Recorder → Replay & more** lets you keep full sessions or a rolling replay of 30, 60 or 120 seconds. Save highlights before stopping replay. Clips can start at a nearby keyframe. Temporary replay files use disk space. Use **Recover** to try to save a playable copy of an interrupted recording or failed replay. Empty files have no frames to recover.

## From a session to a clip

| In GameCentral | What you can do |
| --- | --- |
| **Recorder** | Record a game window, save a highlight with a shortcut, and capture game, microphone and Discord audio on separate tracks. Check the selected inputs before playing. |
| **Library → Play** | Watch in the app, jump five seconds, switch listening sources, loop a moment or go full screen. |
| **Find highlights** | Pick a length for an automatic reel or choose **Review suggestions** to build your own montage. |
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

1. Select a finished clip and choose **Share**. Check audio before you proceed. Game only uses a labeled game track. For a finished reel, use **Mix all audio** to include its single soundtrack. On other videos this option can include private conversations.
2. Choose **Prepare & open YouTube**. GameCentral saves a copy in **Videos → GameCentral Shares**. Sign in to YouTube in your browser. Drag the **Drag MP4** button onto the upload page, or paste the copied file path into its file picker.
3. Set the audience and visibility in Studio. For link sharing, choose **Unlisted** there. Finish the upload, check visibility and paste your watch link into GameCentral to remember it. Anyone with the link can reshare it.
4. To use your own Google desktop client for direct uploads instead, see **Library → Shared links → YouTube setup**.

Remove GameCentral under **Windows Settings → Apps → Installed apps**. This repository hosts installers and documentation. The automatic source archives contain only the public documentation.

