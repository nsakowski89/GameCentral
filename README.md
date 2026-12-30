# GameCentral for Windows 11

Record a game, find the moment you want, and cut a clip without leaving the app. Recordings and editing drafts stay on your PC. Sharing is optional.

**[Download GameCentral for Windows x64](https://github.com/nsakowski89/GameCentral/releases/latest)** · [Release history](https://github.com/nsakowski89/GameCentral/releases)

**Already installed?** Open **Settings → Check for updates → Update and restart** after you finish recording or exporting. GameCentral verifies the download against GitHub’s release digest.

## From a session to a clip

| In GameCentral | What you can do |
| --- | --- |
| **Recorder** | Record a game window, save a highlight with a shortcut, and capture game, microphone and Discord audio on separate tracks. Check the selected inputs before playing. |
| **Library → Play** | Watch in the app, jump five seconds, switch listening sources, loop a moment or go full screen. |
| **Edit clip** | Drag the gold handles to trim. Choose **M** to leave a track out or drag across a waveform to silence only that section. Save a draft and come back later. |
| **Save clip** | Make a separate MP4 under **Library → Exports**. Included tracks are mixed together. The original keeps all its tracks. |
| **Share** | Prepare an MP4 for YouTube Studio, or connect your own Google desktop client to upload. Unlisted links can be reshared. Check visibility in Studio before sending a link. |

Record voices separately if you want to remove them later. A single computer mix already combines everything it captured.

## Game Booster and performance

Choose apps for each game, sort running processes by CPU or RAM, and review the selected apps before saving. GameCentral can minimize supported windows or request a graceful close and reopen eligible apps after play. Save work first. Reopening an app cannot restore every document or session. CPU and RAM figures describe current use. Actual performance depends on your PC, game and settings.

Use **PC Health** to investigate load and **Recorder → Benchmark** to measure recording performance on your system.

## First installation

1. Open the [latest release](https://github.com/nsakowski89/GameCentral/releases/latest). Under **Assets**, choose the **-x64.msi** installer and compare its SHA-256 with **SHA256SUMS.txt**. The installer is unsigned and Windows may display **Unknown publisher**.
2. For a manual upgrade, finish recording or exporting and select **Exit and restore** in the tray first. Run the installer, then open **GameCentral** from Start.
3. Under **Settings → Media tools**, install or reuse the verified FFmpeg tools. Recording requires an NVIDIA GPU with AV1 hardware encoding. Run **Test encoder** before your first session. Get permission before recording other people.

For direct YouTube uploads, see **Library → Shared links → YouTube setup**. YouTube may restrict direct uploads to Private. Export for Studio is available without connecting an account to GameCentral.

Remove GameCentral under **Windows Settings → Apps → Installed apps**. This repository hosts installers and documentation. The automatic source archives contain only the public documentation.

